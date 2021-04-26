# Documentation MAIL

### Organisation  des configurations

Les configurations du serveur Mail se trouve dans le répertoire /etc/postfix

* main.cf : Le fichier de configuration main.cf de Postfix renseigne un petit sous-ensemble des paramètres qui contrôlent les opérations du système de messagerie Postfix. Les paramètres non explicitement renseignés sont initialisés avec leur valeur par défaut.

* aliases : Il sert à la création des aliases, par exemple jean.dudognon sera l'alias du compte système jddgn.

* master.cf : définit les démons à lancer, leur nombre et les “ transports ”


## Maintenance des services

Une fois dans le fichier, il suffit d'aller supprimer, modifier ou ajouter 

### Modification du service

Lors d'une modification dans les fichiers de configurations du service vous devez redémarrez le service pour qu'il puisse prendre les changements

⚠️ À la fin de chaque modification d'un fichier de configuration , vous devez redemarrez le service pour qu'il puisse prendre les changements en compte : **/etc/init.d/postfix reload**

**Procédure de modification de configuration**

* Chacun de nos serveurs est un conteneur docker donc nous devons accéder à son contenue via la commande : docker exec -ti MAIL bash.
* Aller à l'endroit ou se trouve nos fichiers de configurations postfix: cd /etc/postfix vous avez 3 fichiers de configurations

`* main.cf : Le fichier de configuration main.cf de Postfix renseigne un petit sous-ensemble des paramètres qui contrôlent les opérations du système de messagerie Postfix. Les paramètres non explicitement renseignés sont initialisés avec leur valeur par défaut.`<br>

`* aliases : Il sert à la création des aliases, par exemple jean.dudognon sera l'alias du compte système jddgn.`<br>

`* master.cf : définit les démons à lancer, leur nombre et les “ transports ”`

* Lors de chaque modification le serveur dois la prendre en compte pour ce faire un redémarrage du service docker est nécessaire : systemctl restart postfix.





 

## Mise à jour du ou des services

### Maj de Postfix

* Pour mettre a jour Postfix,vous devez arrêter le service Postfix: service postfix stop
* Ensuite, vous devez vérifier s’il existe une nouvelle version de 
postfix : apt-get update postfix .(compare les versions et télécharge si nouvelle)
* Pour activer les mises à jour, il faut utiliser : apt-get*  upgrade .
* Puis redémarrer le service : service postfix start .

## Troubleshooting