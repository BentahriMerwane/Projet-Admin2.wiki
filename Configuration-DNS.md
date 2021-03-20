# Configuration DNS :

La configuration de notre serveur DNS de la société WoodyToys permet bien de répondre aux requêtes a la zone : tl1-3.ephec-ti.be.

``## Procédure d'installation : ``

``Tout d'abord j'ai créé ma propre image docker via une dockerfile contenant les instructions nécessaires a la création de mon serveur DNS.``

``-> la création de mon dockerfile : ``

``#Notre image seras issus d'un image ubuntu``
``FROM ubuntu:bionic``

``# verification de MAJ,installation de MAj,installions bind9 sur notre image``
``RUN apt update && apt upgrade -y && apt install bind9 bind9utils -y``

``#Copie les fichiers de configuration pré-configurer``

``COPY named.conf /etc/bind/``
``COPY named.conf.options /etc/bind/``
``COPY named.conf.default_zones /etc/bind/``
``COPY named.conf.local /etc/bind/``

``COPY db.tl1-3.ephec-ti.be /etc/bind/zones/``

``#Ouvertuer du port 53 en UDP/TCP``
``EXPOSE 53/udp 53/tcp``

``#commande qui permet au serveur la lecture de la configuration BINd9``
``CMD named -g``


