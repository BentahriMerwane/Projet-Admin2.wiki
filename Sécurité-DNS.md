# Sécurisation :

## Problèmes de sécurités relevés et leur solution

* ### Les données envoyées ne sont pas cryptées

Les réponses aux requêtes ne sont pas cryptées et donc envoyées en claire sur le réseau. 
Pour résoudre ce problème il nous faut implémenter DNSSEC.

* ### Requêtes Clients ouvertes à tous

Ce qui veut dire que n'importe qui peut faire une requête à notre serveur. On va donc restreindre les requêtes aux utilisateurs connecté au réseau de l'entreprise. 

Pour éviter le problème on rajoute des restrictions sur les requêtes reçues grâce à la commande ci-dessous dans le fichier **named.conf.options**.
```
acl "interne" { 192.168.0.0/24; };
allow-query { interne; };
```
Ce qui permet de bloquer le requête émise par les IP venant d'un autre réseau que l'entreprise.


* ### Le transfert de zone

On ne dispose que d'un serveur DNS, il est donc important empêcher le transfert des fichiers de zones car seul notre serveur peut y avoir accès.

Pour régler ce problème il suffit de rajouter la commande `allow-transfer { none; };` dans le fichier **named.conf.options**. Cette commande n'authorise pas le transfert des fichiers de zone.


* ### La version de Bind visible

La version de Bind sur le serveur est visible ce qui peut être un problème entre la découverte d'une vulnérabilité et la mise à jour du serveur.

Pour régler ce problème on ajoute `version "Unknown";` dans le fichier **named.conf.options** ce qui camouflera la version de Bind installée sur le serveur.