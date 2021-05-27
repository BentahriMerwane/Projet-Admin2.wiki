
# Maintenance des services

## Organisation des configurations 

Les configurations du DNS se trouvent dans le répertoire ```/etc/bind/ ```
Dont voici la liste des fichiers :
* named.conf.options (ce fichier contient l'ensemble des options de configuration du serveur DNS.)
* named.conf (le fichier de configuration principal du serveur DNS, contient le pathname des autres fichiers.)
* named.conf.local (fichier de zone)
* db.tl1-3.ephec-ti.be. ( fichier contenant les machines site web et services autoriser sur le DNS)


## Modification du service

Une fois dans le fichier, il suffit d'aller supprimer, modifier ou ajouter votre site web ou votre nouveau mail dans les sections correspondant.

* Pour modifier la zone ou en rajouter, il suffit de se rendre dans le fichier : ```named.conf.local``` qui se trouvent dans ```/etc/bind/```.
* Pour rajouter, supprimer ou modifier un ressource record cela se passe dans ce fichier : ```db.tl1-3.ephec-ti.be.``` qui se trouvent dans ```/etc/bind/zones/```.

![Image du fichier de zone ](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/image-test/fichierdezone.PNG)

## Mise à jour du ou des services

### Maj de Bind.
* Pour mettre a jour bind, vous devez arrêter le service bind : `service named stop` .
* Ensuite, vous devez vérifier si il exister une nouvelle version de bind : `apt-get update bind9`  .(compare les versions et télécharge si nouvelle)
* Pour activer la mises à jour, il faut utiliser : `apt-get upgrade` .
* Puis redemarrer le services : `service named start` .

## Troubleshooting

### Tests de ma configuration : 

Pour interroger directement le serveur DNS de son choix et obtenir de nombreuses informations, en plus de la résolution de noms et la résolution inverse.
On utilise la commande ```dig```

![Image de la commande dig](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/image-test/Capture%20du%202021-03-20%2016-50-37.png)

Comme vous pouvez constater sur l'image ci-dessus la commande dig @localhost www.tl1-3.ephec-ti.be. permet d'interroger le serveur afin d'obtenir une réponse qui ici est bien renvoyé.


Si vous voulez toute les explications sur la configuration c'est [ICI](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/dns/installation-configuration-DNS.pdf) .


Source : https://wiki.debian.org/fr/Bind9





### LOGS

* Pour avoir un aperçu de tous les messages, hormis les connexions des utilisateurs. Aller consulter le fichier ```var/log/syslog```.
* Pour avoir un aperçu des échecs de connexion. Aller consulter le fichier ```var/log/faillog```
* Pour avoir un aperçu des informations de connexion récente de tous les utilisateurs. Aller consulter le fichier ```var/log/lastlog```. Vous devez 
  utiliser la commande ```lastlog``` pour afficher le contenu de ce fichier.
* Pour avoir un aperçu des erreurs lors de la création d'un conteneur : ```docker logs conteneur``` .

Commande : 
* Pour voir "en direct" les logs (tail -f) ```tail -f /var/log/nom_fichier_log```
* Rechercher un paquet en particulier ```grep -R "nom_du_paquet" /var/log/*```
* Avoir les 20 dernières lignes d'un fichier log ```tail -n 20 /var/log/messages |less```


## Erreurs fréquentes 
### Première erreur
* Le fichier de zone étais mal configuré : 
Solution : ```named-checkconf -z```

### Deuxième erreur
* Lors de la commande ```dig``` qui sert à tester le bon fonctionnement du service , nous recevions des error dans le status (refused , serverfail) : 

* Solution : REFUSED** -> j'avais mis les mauvaises adresse IP dans le allow-query et le listen-on.

* Solution : SERVERFAIL** -> j'avais oublié le  $ ORIGIN dans le fichier de zone qui définit un nom de base à partir duquel des substitutions de nom «non qualifiés» (ceux sans point de terminaison) sont effectuées lors du traitement du fichier de zone.

### Troisième erreur

* Lors de la création du conteneur docker, nous désirions mapper le port 53 pour bind. Malheureusement le port était déjà utiliser par un autre processus.

* Solution : On utilise la commande ```netstat -tnaulp | grep :53``` pour savoir quel processus bloque( En mode root). Ensuite on kill le processus en question.
