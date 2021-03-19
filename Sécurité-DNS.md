# Sécurisation :

## Identification des risques

* ### Le Spoofing
Le Spoofing, ou l'usurpation en français, consiste pour le pirate à récupérer le numéro d'identification d'une requête DNS soit en écoutant sur le réseau, soit par une faille au niveau du server ou de son OS qui permettrait la prédiction des id. Une fois ce numéro récupéré il suffit au pirate d'envoyer une réponse au client avant celle du DNS pour que le client utilise l'IP du pirate.

* ### Le cache poisoning
Le cache poisoning, ou empoisonnement du cache, consiste à modifier les DNS records d'un serveur pour rediriger le trafic vers le site voulu par le pirate.

* ### Denial of Service (DoS)
Le déni de service consiste à inonder un serveur DNS de requête pour le rendre inaccessible aux clients.

## Les contre-mesures
Restreindre les requêtes reçues aux clients venant de réseaux autorisé à en faire.

Désactiver le transfert de zone si on ne dispose que d'un serveur DNS pour éviter l'envoi des fichiers de zones à un autre serveur.

Cacher la version de Bind installée sur le serveur pour entraver la recherche de faille.

## Les configurations des contre-mesures

Tout d'abord, on rajoute des restrictions sur les requêtes reçues grâce à la commande ci-dessous dans le fichier **named.conf.options**.
```
acl "interne" { 192.168.0.0/24; };
allow-query { interne; };
```
Ensuite, on rajouter la commande `allow-transfer { none; };` dans le fichier **named.conf.options**. Cette commande n'authorise pas le transfert des fichiers de zone.

Enfin, on ajoute `version "Unknown";` dans le fichier **named.conf.options** ce qui camouflera la version de Bind installée sur le serveur.


Source principale : <a href="https://www.it-connect.fr/securiser-dns-bind9-serveur-unique%ef%bb%bf/">IT Connect</a>