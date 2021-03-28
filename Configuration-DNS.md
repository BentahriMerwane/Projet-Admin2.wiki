# Configuration DNS :

La configuration de notre serveur DNS de la société WoodyToys permet bien de répondre aux requêtes a la zone : tl1-3.ephec-ti.be.

### Installation pour notre serveur DNS : 

### Fichier de configuration : 

La configuration de notre serveur DNS c'est effectuer grâce à 5 fichiers que nous avons configurés : 

1. [named.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/DNS%20PUBLIC/SOA%E2%88%92EXTERNE/named.conf) : Le fichier principal pour une configuration à l'aide de BIND9. Je pourrais mettre toute ma configuration dans ce seul fichier, mais pour avoir une configuration propre, j'ai préféré juste inclure le fichier qui contient les options de ma configuration, la configuration locale du serveur DNS et le fichier contenant les zones par défaut ainsi que notre zone. 

2.  [named.conf.options](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/DNS%20PUBLIC/SOA%E2%88%92EXTERNE/named.conf.options) : Ce fichier contient l'ensemble des options de configuration du serveur DNS. C'est sur ce fichier que je pourrais plus tard spécifier la sécurité, gérer les accès, contrôler les requêtes ... .

3. [named.conf.local](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/DNS%20PUBLIC/SOA%E2%88%92EXTERNE/named.conf.local) : Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine. Cette ici je rajout/retire mes zones pour l'instant, je n'en n'ai que pour mo domaine "tl1-3.ephec-ti.be".

4. [named.conf.default_zones](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/DNS%20PUBLIC/SOA%E2%88%92EXTERNE/named.conf.default_zones) : un fichier contenant les zones par défaut forward, reverse, et broadcast. 

5. [db.tl1-3.ephec-ti.be](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/DNS%20PUBLIC/SOA%E2%88%92EXTERNE/db.tl1-3.ephec-ti.be) : mon fichier de zone contenant tous les enregistrements nécessaires.


### Tests de ma configuration : 

Pour effectuer des tests sur ma configuration, j'ai utilisé La commande** dig** : Elle permet d'interroger directement le serveur DNS de son choix et d'obtenir de nombreuses informations, en plus de la résolution de noms et la résolution inverse.

![Image de la commande dig](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/image-test/Capture%20du%202021-03-20%2016-50-37.png)

Comme vous pouvez constater sur l'image ci-dessus ma commande dig @localhost www.tl1-3.ephec-ti.be. permet d'interroger mon serveur afin d'obtenir une réponse qui ici est bien renvoyé.


Si vous voulez toute les explications sur la configuration c'est [ICI](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/dns/installation-configuration-DNS.pdf) .


Source : https://wiki.debian.org/fr/Bind9






