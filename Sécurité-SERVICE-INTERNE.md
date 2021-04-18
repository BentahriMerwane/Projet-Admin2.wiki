# Sécurisation 

* Serveur DNS : [ici](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Documentation-DNS)
* Serveur Web : [ici](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Documentation-WEB)

## Identifications des risques 
Au niveau de la base de données ( voir ci-dessus pour le DNS et le Web).

* Changement d’une donnée ou d’une table.
* Le vol ou la corruption de nos données.  
* DDos (Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.)

## Contre-mesures

* Mises en place d'un mot de passe sécuriser.

* Pour éviter les attaques DDOS, 2 éléments sont essentiels :
     * Avoir une architecture composée de plusieurs serveurs offrant le même service au client afin de répartir les points d’accès aux services et 
       offres. En cas d’attaque, les clients subissent un ralentissement, plus acceptable qu’un arrêt de service.
     * Mettre en place un serveur tampon, appelé « cleaning center » pour filtrer et nettoyer le trafic de manière à ce que les menaces n’affectent pas 
       le serveur.
(Le fait de bloquer les adresses IP ne permet pas d’arrêter l’attaque DDoS, même si elle la limite.)

## Configurations des contre-mesures

