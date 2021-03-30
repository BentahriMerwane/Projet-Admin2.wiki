# Schéma de l'entreprise
![Schéma Entreprise](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/image-test/Sch%C3%A9ma%20r%C3%A9seaux%20de%20l'entreprise%20(%20DNS%20).png)

Cette section affiche le schéma WoodyToys global et présente les éléments globaux du schéma. Les détails de chaque service seront repris dans les sections des services concernés 

[Schéma entreprise](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/image-test/Sch%C3%A9ma%20r%C3%A9seaux%20de%20l'entreprise%20(%20DNS%20).png)

## DMZ
La DMZ (Zone Démilitarisée) est une zone dans laquelle se trouvent les services qui doivent être accessible de l'extérieur comme de l'intérieur.<br>
Dans cette zone nous avons : 
* Pour les employés en déplacement ou à domicile : Mail et VOIP.
* Pour les clients et les revendeurs : SOA et Web externe.

## Réseau interne
Le réseau interne est la zone la plus sécurisée du réseau. C'est donc là que se trouvent les postes clients qui devront pouvoir accéder aux services internes.<br>
Dans le réseau interne : 
* Résolveur
* SOA interne
* serveur Web
* Base de données -> accessible par la DMZ via une autorisation spécifique.

## Adressage