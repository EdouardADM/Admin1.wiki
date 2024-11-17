Welcome to the Admin1 wiki!
## Identification du problème
Expliquez, du point de vue de l'utilisateur, ce qui ne marche pas dans l'infrastructure.  Utilisez pour cela les outils utilisateurs (ping, links, mutt, ...) et montrez les outputs obtenus.  


## Collecte des symptômes
Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 

* Nommez-le
* Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
* Donnez un screenshot de l'output obtenu 
* Indiquez ce que vous déduisez de cet output
Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 

## Description du problème 
* Où se trouve l'erreur?   
* Quel est le lien entre les symptômes et cette erreur? 

## Proposition de solution 
* Que faire pour régler le problème? 
* Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 

# Situation 1 
## Identification du problème
Après avoir allumé les services et vérifié qu'ils sont bien démarrés, aucune erreur ne s'est présentée. Depuis directeur j'ai fait un ifconfig afin de voir si il avait bien une ip, donc le service DHCP fonctionne.
Toujours depuis le poste j'ai effectué un ping vers 8.8.8.8 qui fonctionne (connectivité à internet OK), j'ai essayé ensuite www.google.com qui a échoué, il y a donc un problème avec le résolveur. 

### Configuration DHCP
![image](https://github.com/user-attachments/assets/1df92ba3-7b4e-4144-9ec5-03a17dde6a60)

### Ping vers internet
![image](https://github.com/user-attachments/assets/620edf2d-5221-4f2c-81c6-a1d0f76c641d)

### Résolution DNS externe
![image](https://github.com/user-attachments/assets/098cd28d-15f3-4d57-ac62-45bdc5ec8a73)


## Collecte des symptômes
J'ai démarré une capture wireshark sur le lien entre Directeur et le switch interne. A partir de là j'ai utiliser nslookup pour obtenir plus d'informations sur www.google.com et générer des enregistrements DNS sur wireshark.
### nslookup
![image](https://github.com/user-attachments/assets/57aa361b-6946-48df-ae3a-872554768fa1)

### Trace wireshark
![image](https://github.com/user-attachments/assets/bdcc775c-c7ef-44cf-8a36-dcba4f9193e9)
Je remarque que sur les deux screenshots on arrive bien a contacter le résolver (192.168.0.2) mais la résolution est refusée.

## Description du problème 

### Trace wireshark 
![image](https://github.com/user-attachments/assets/a3e90c91-49b0-46d1-9637-77e4f1014db6)
Ici je vois que le client fait une requête récursive mais que le résolveur ne les accepte pas.
### Fichier de configuration du résolveur named.conf
![image](https://github.com/user-attachments/assets/10ee70ef-6997-41ca-bde1-238eba5fb131)

Je constate que l'adresse réseau autorisée pour la récursion n'est pas la bonne (192.168.1.0/24 à la place de 192.168.0.0/24). 

## Proposition de solution 

Il suffit de modifier le fichier de configuration en corrigeant l'erreur mentionnée ci-dessus.

### Modification du fichier /etc/bind/named.conf
![image](https://github.com/user-attachments/assets/91fba2a8-3594-4ece-82e1-1338ec7eda14)

Après avoir modifié le fichier je redémarre le service.

### Ping www.google.com
![image](https://github.com/user-attachments/assets/d2f15a4e-208d-4d0c-98d0-df5c44d7eb46)

Ca marche! Trop cool 😎

# Situation 2 
## Identification du problème

Après avoir lancé les services, j'ai testé la connectivité à internet qui fonctionne mais il était impossible d'atteindre les machines du réseau via leur nom. Le problème se situe donc dans la résolution DNS interne.
![image](https://github.com/user-attachments/assets/e5722ec9-490a-45fd-b120-3cf466b11025)

## Collecte des symptômes

J'ai fait une capture wireshark entre le SOA et le switch en faisant un dig depuis Directeur sur la machine dhcp.woodytoys.lab et je remarque que le résolveur n'arrive pas à joindre le SOA (il ne reçoit aucune requête), ça pourrai venir du fait que le résolveur ne délègue pas la requête DNS au SOA. 
### Trace wireshark 
![image](https://github.com/user-attachments/assets/731f5619-f263-4d50-bee6-2b0085c0bcb7)

## Description du problème 

### Fichier named.conf du résolveur
![image](https://github.com/user-attachments/assets/218bed27-930e-4583-9806-840a441f9b8a)

En ouvrant le fichier named.conf du résolveur je remarque qu'il manque le forward only dans la zone woodytoys.lab. Cette option force le résolveur à envoyer la requête à l'adresse spécifiée sans essayer de la résoudre. 

## Proposition de solution 
![image](https://github.com/user-attachments/assets/360a4cb7-324b-4722-bfb6-82f4857e90b5)

Après avoir modifié le fichier je relance le service, je refait un dig depuis directeur sur une machine du réseau et fait une trace wireshark entre le SOA et le switch.

### Trace entre SOA et le switch
![image](https://github.com/user-attachments/assets/ab03c55a-b1bd-47f3-8129-9d969bd81188)

Je remarque que le résolveur transfère bien la requête au SOA mais que celui-ci est injoignable. Je vais donc aller voir dans le SOA si il a bien été configurer.

### Ficher named.conf
![image](https://github.com/user-attachments/assets/917096d3-fbc8-48f5-8f8a-fdb4770dfcb1)

En ouvrant le fichier named.conf du SOA je remarque que l'adresse sur laquelle il écoute n'est pas la bonne, je la change donc en mettant 192.168.0.3 ou any.

### Ficher named.conf corrigé
![image](https://github.com/user-attachments/assets/bd9f2998-3155-40c0-ab92-8009ca90b324)

Je relance le service et fait un nslookup depuis Atelier vers soa.woodytoys.lab et il me renvoie bien la bonne adresse (192.168.0.3)
![image](https://github.com/user-attachments/assets/33f564b4-7c00-4a5c-a589-8a9669999e4b)


# Situation 3 
## Identification du problème

Après avoir lancé tous les services et vérifié qu'ils tournait bien, j'ai effectué des ping depuis Directeur, la connectivité à internet est bonne le problème apparait lorsqu'on veut ping une machine du réseau. 

![image](https://github.com/user-attachments/assets/498d275d-499c-4615-b94a-827ef54c3e39)

Je pense qu'il y a un problème de configuration avec le SOA et le résolveur.

## Collecte des symptômes

J'ai fait une trace wireshark entre le soa et le switch en faisant un ping depuis le post Directeur et je constate encore une fois que la requête ne parvient pas au SOA. 
![image](https://github.com/user-attachments/assets/83054e2f-0b55-43f3-b1cb-72c94732b47a)

Je vais aller voir la configuration du résolveur pour voir pourquoi il ne délègue pas la requête.

## Description du problème 

J'ai été voir dans le fichier named.conf du résolveur et j'ai constaté qu'il manquait la gestion de délégation de deux zones, woodytoys.lab et la zone inverse.
![image](https://github.com/user-attachments/assets/53d4f73b-d88c-45a5-8c39-6603fd6a63cb)

## Proposition de solution

Je vais rajouter la configuration pour les deux zones.
![image](https://github.com/user-attachments/assets/d1e40ab3-5bc1-47da-a8af-8f88f9dc4efb)

Je sauvegarde et relance le service puis effectue un ping et un nslookup depuis le poste Directeur et tout marche 😎

![image](https://github.com/user-attachments/assets/f649aa87-3d6c-4c42-aca6-e4426a81108c)

