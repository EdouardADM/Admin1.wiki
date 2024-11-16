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
Après avoir allumé les services et vérifié qu'ils sont bien démarré, aucune erreur s'est présentée. Depuis directeur j'ai fait un ifconfig afin de voir si il avait bien une ip, donc le service DHCP fonctionne.
Toujours depuis le post j'ai effectué un ping vers 8.8.8.8 qui fonctionne (connectivité à internet OK), j'ai essayé ensuite www.google.com qui a échoué, il y a donc un problème avec le résolveur. 

### Configuration DHCP
![image](https://github.com/user-attachments/assets/1df92ba3-7b4e-4144-9ec5-03a17dde6a60)

### Ping vers internet
![image](https://github.com/user-attachments/assets/620edf2d-5221-4f2c-81c6-a1d0f76c641d)

### Résolution DNS externe
![image](https://github.com/user-attachments/assets/098cd28d-15f3-4d57-ac62-45bdc5ec8a73)


## Collecte des symptômes
## Description du problème 
## Proposition de solution 

# Situation 2 
## Identification du problème
## Collecte des symptômes
## Description du problème 
## Proposition de solution 

# Situation 3 
## Identification du problème
## Collecte des symptômes
## Description du problème 
## Proposition de solution