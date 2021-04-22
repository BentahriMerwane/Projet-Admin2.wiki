# Schéma de l'entreprise

![SCHÉMA](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/Sch%C3%A9ma%20r%C3%A9seaux%20de%20l'entreprise%20final%20V2%20(%20DNS%20).png).png)
Cette section affiche le schéma WoodyToys global et présente les éléments globaux du schéma. Les détails de chaque service seront repris dans les sections des services concernés 



## DMZ
La DMZ (Zone Démilitarisée) est une zone dans laquelle se trouvent les services qui doivent être accessible de l'extérieur comme de l'intérieur.<br>
Dans cette zone nous avons : 
* Pour les employés en déplacement ou à domicile : Mail et VOIP.
* Pour les clients et les revendeurs : SOA et Web externe.

## Réseau interne
Le réseau interne est la zone la plus sécurisée du réseau. C'est donc là que se trouvent les postes clients qui devront pouvoir accéder aux services internes.<br>

Dans le réseau interne : 

`Un réseau dédiés aux postes utilisateurs : `

Chaque section de l'entreprise possèdent son propre sous-réseau, chacun de ses sous réseau possède un lien vers le réseau 192.168.0.0/16 . Le réseau 192.168.0.0/16 donne un accès vers l'internet via un pare-feu et donne un accès vers les serveurs internes de l'entreprise, ceux-ci également protéger via un pare-feu.

`Un réseau dédiés aux serveurs :` 

Ce réseau est spécialement dédié aux serveurs internes de l'entreprise permettant un accès exclusif aux postes utilisateurs de l'entreprise( Mise à part la base de données qui dois fournir les articles aux sites externe ) .

* Résolveur
* SOA interne
* serveur Web
* Base de données -> accessible par la DMZ via une autorisation spécifique.

