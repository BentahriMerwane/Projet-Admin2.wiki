# Configuration DNS :

La configuration de notre serveur DNS de la société WoodyToys permet bien de répondre aux requêtes a la zone : tl1-3.ephec-ti.be.

``## Procédure d'installation : ``
#Notre image seras issu d'une image Ubuntu
FROM ubuntu:bionic -> L’instruction FROM définit l’image de conteneur

# vérification de MAJ, installation de MAj, installions bind9 sur notre image
RUN apt update && apt upgrade -y && apt install bind9 bind9utils -y -> L’instruction RUN spécifie les commandes à exécuter

#Copie les fichiers de configuration préconfigurer

COPY named.conf /etc/bind/ -> permet de copier les déjà configurer
COPY named.conf.options /etc/bind/
COPY named.conf.default_zones /etc/bind/
COPY named.conf.local /etc/bind/

COPY db.tl1-3.ephec-ti.be /etc/bind/zones/

#Ouverture du port 53 en UDP/TCP
EXPOSE 53/udp 53/tcp

#commande qui permet au serveur la lecture de la configuration BINd9
CMD named -g