# Documentation MAIL

### Organisation  des configurations

Les configurations du serveur Mail se trouve dans le répertoire /etc/postfix

* [main.cf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/Mail/Postfix/main.cf) : Le fichier de configuration principale de Postfix , il renseigne un petit sous-ensemble des paramètres qui contrôlent les opérations du système de messagerie Postfix. Les paramètres non explicitement renseignés sont initialisés avec leur valeur par défaut.

## Maintenance des services
 
Procédure pour mettre à jour le(s) logiciel(s) serveur
## Mise à jour du ou des services
### Maj de Postfix

* Pour mettre a jour Postfix,vous devez arrêter le service Postfix: **service postfix stop**
* Ensuite, vous devez vérifier s’il existe une nouvelle version de 
postfix : **apt-get update postfix** .(compare les versions et télécharge si nouvelle)
* Pour activer les mises à jour, il faut utiliser : **apt-get  upgrade** .
* Puis redémarrer le service : **service postfix start** .

### Modification du service

Lors d'une modification dans les fichiers de configurations du service vous devez redémarrer le service pour qu'il puisse prendre les changements

⚠️ À la fin de chaque modification d'un fichier de configuration , vous devez redémarrer le service pour qu'il puisse prendre les changements en compte : **/etc/init.d/postfix reload**

**Procédure de modification de configuration**

* Aller à l'endroit ou se trouve nos fichiers de configurations postfix: cd /etc/postfix vous avez 1 fichier de configuration

``` main.cf : Le fichier de configuration main.cf de Postfix renseigne un petit sous-ensemble des paramètres qui contrôlent les opérations du système de messagerie Postfix. Les paramètres non explicitement renseignés sont initialisés avec leur valeur par défaut.```

* Lors de chaque modification le serveur dois la prendre en compte  : **systemctl restart postfix ou /etc/init.d/postfix reload .**

**Procédure en cas d'ajout d'un nouvel utilisateur**

1. ajouter un nouveau compte sur le système : **adduser Nom d'utilisateur**
2. Vous devez l'ajouter à votre domaine :  **utilisateur @ domaine**

Pour vérifier que le nouvel utilisateur est bien la , vous devez disposer du paquet mailx.

 * **aptitude install mailx**

On envoie le mail :

* **echo "Le contenu du mail" | mail -s "ceci est le sujet" utilisateur @ domaine**

Le mail sera automatiquement déposé dans le répertoire Maildir situé dans le home de user. S'il n'existe pas, le répertoire Maildir sera automatiquement créé.

* **ls /home/user**
Maildir

**Procédure en cas de suppression utilisateur**

1.Pour supprimer tous les fichiers utilisateur du système

* deluser --remove-home tecmint

Pour vérifier que l'utilisateur est bien supprimé allez voir  dans le fichier /home si l'utilisateur n'y est plus.


## Troubleshooting

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

`Logs : Fichier /var/log/postfix.log, mais vous pouvez les contrôler avec le fichier master.cf`

`Logs de conteneur docker : lorsque mon conteneur MAIL à un problème (erreur de création ou ne veut pas démarrer),je tape la commande docker logs MAIL.`

Commande :
* Pour voir "en direct" les logs (tail -f) tail -f /var/log/nom_fichier_log
* Rechercher un paquet en particulier grep -R "nom_du_paquet" /var/log/*
* Avoir les 20 dernières lignes d'un fichier log tail -n 20 /var/log/messages |less `

Procédure de test  : 
- A la fin de la création du service vous pouvez vous s’il est lancer avec la commande : **postfix status**
- Si vous trouve cotre configuration fonctionnelle vous devez utiliser la commande :  mail -s “Local Outbound SMTP Test” chris@chrisbinnie.tld < /dev/null qui permet d'envoyer un e-mail de test

### Erreur fréquente : 

