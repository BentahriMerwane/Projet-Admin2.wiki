# Documentation MAIL

## Organisation  des configurations

### SMTP(S)

Les configurations du serveur Mail SMTP(S) se trouve dans le répertoire **/etc/postfix** : 

* [main.cf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/Mail/Postfix/main.cf) : Le fichier de configuration principale de Postfix , il renseigne un petit sous-ensemble des paramètres qui contrôlent les opérations du système de messagerie Postfix. Les paramètres non explicitement renseignés sont initialisés avec leur valeur par défaut.

### POP3(s)/IMAP4(S)

Les configurations du serveur MAIL POP3(s)/IMAP4(S) se trouve dans le répertoire  **/etc/dovecot**

* dovecot.conf : le fichier de configuration principale de dovecot que dovecot va lire , il inclut de nombreux fichiers séparés dans /etc/dovecot/conf.d/*.conf.

* conf.d : le conf.d est un répertoire qui contient Les fichiers de configuration de Dovecot . Tous les fichiers qu'il contient seront chargés par Dovecot. C'est la ligne magique suivante dans le fichier dovecot.conf qui permet cela : **!include conf.d/*.conf** , des fichiers telle auth.conf pour l'authentification et mail.conf pour la localisation des mail nous seront utile.

## Maintenance des services
 
Procédure pour mettre à jour le(s) logiciel(s) serveur
## Mise à jour du ou des services

### Maj de Postfix

* Pour mettre a jour Postfix,vous devez arrêter le service Postfix: **service postfix stop**
* Ensuite, vous devez vérifier s’il existe une nouvelle version de 
postfix : **apt-get update postfix** .(compare les versions et télécharge si nouvelle)
* Pour activer les mises à jour, il faut utiliser : **apt-get  upgrade** .
* Puis redémarrer le service : **service postfix start** .

### Maj de Dovecot 

* Pour mettre a jour Dovecot ,vous devez arrêter le service dovecot: **service dovecot stop**
* Ensuite, vous devez vérifier s’il existe une nouvelle version de 
dovecot : **apt-get update dovecot-imapd dovecot-pop3d** .(compare les versions et télécharge si nouvelle)
* Pour activer les mises à jour, il faut utiliser : **apt-get  upgrade** .
* Puis redémarrer le service : **service dovecot start** .

### Modification du service

`Postfix`

Lors d'une modification dans les fichiers de configurations du service vous devez redémarrer le service pour qu'il puisse prendre les changements

⚠️ À la fin de chaque modification d'un fichier de configuration , vous devez redémarrer le service pour qu'il puisse prendre les changements en compte : **/etc/init.d/postfix reload**

`Dovecot`

Lors d'une modification dans les fichiers de configurations du service vous devez redémarrer le service pour qu'il puisse prendre les changements

⚠️ À la fin de chaque modification d'un fichier de configuration , vous devez redémarrer le service pour qu'il puisse prendre les changements en compte : **/etc/init.d/dovecot reload**

**Procédure de modification de configuration**

`Postfix`

* Aller à l'endroit ou se trouve nos fichiers de configurations postfix: cd /etc/postfix vous avez 1 fichier de configuration

``` main.cf : Le fichier de configuration main.cf de Postfix renseigne un petit sous-ensemble des paramètres qui contrôlent les opérations du système de messagerie Postfix. Les paramètres non explicitement renseignés sont initialisés avec leur valeur par défaut.```

* Lors de chaque modification le serveur dois la prendre en compte  : **systemctl restart postfix ou /etc/init.d/postfix reload .**

`Dovecot`

* Aller à l'endroit ou se trouve nos fichiers de configurations dovecot: cd /etc/dovecot/conf.d et éditer vos fichiers de configurations.

* Lors de chaque modification le serveur dois la prendre en compte  : **systemctl restart dovecot ou /etc/init.d/dovecot reload .**


`Postfix`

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

* deluser --remove-home <utilisateur>

Ou via la commande **usermod** qui modifie les fichiers d'administration des comptes du système selon les modifications qui ont été indiquées sur la ligne de commande.

La procédure suivante est recommandée pour supprimer un utilisateur du serveur Linux. Tout d'abord, verrouillez le compte utilisateur, saisissez : OU définissez la date à laquelle le compte utilisateur sera désactivé (la syntaxe est ) : si l'utilisateur essaie de se connecter, il recevra le message suivant :

* passwd -l user -> verrouille l'utilisateur

* usermod --expiredate 1 user -> désactive l'utilisateur dans une journée


Pour vérifier que l'utilisateur est bien supprimé allez voir  dans le fichier /home si l'utilisateur n'y est plus.

`Dovecot` 

**Procédure en cas d'ajout d'un nouvel utilisateur**

Lorsque l'utilisateur est ajouté sur le serveur postfix (smtp), vous devez simplement modifier 
le fichier auth.conf dans conf.d pour ajouter le mécanisme d'authentification « LOGIN ».

* La ligne  auth_mechanisms = plain login.

**Procédure en cas de suppression d'un nouvel utilisateur**

1. doveadm director kick user@example.com -> permet de nettoyer sa boite-émail
2. doveadm obox user delete -u user@example.com -> permet de supprimer l'utilisateur et tout ce qui lui est liée,cela comprend tous les fichiers de messages en cours et toute l'indexation de Dovecot 
et la mise en cache des métadonnées 

ou 

> rm -rf `doveadm user -f home $username`
 
## Troubleshooting

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

`Postfix`

`Logs : Fichier /var/log/postfix.log, mais vous pouvez les contrôler avec le fichier master.cf`

`Dovecot`

`Logs : Fichier /var/log/dovecot.log`



Commande :
* Pour voir "en direct" les logs (tail -f) tail -f /var/log/nom_fichier_log
* Rechercher un paquet en particulier grep -R "nom_du_paquet" /var/log/*
* Avoir les 20 dernières lignes d'un fichier log tail -n 20 /var/log/messages |less `

Procédure de test  : 
- A la fin de la création du service vous pouvez vous s’il est lancer avec la commande : **postfix status**
- Si vous trouve cotre configuration fonctionnelle vous devez utiliser la commande :  mail -s “Local Outbound SMTP Test” user@domaine < /dev/null qui permet d'envoyer un e-mail de test

### Erreur fréquente : 

1. postfix/sendmail[30775] : fatal : ... : Message file too big

Cette erreur apparait lorsque le message reçu est trop gros par rapport à la limite de taille fixée dans la configuration ou par défaut. Cette erreur est visible dans les logs de postfix (/var/log/mail.log).

Solution : 

* Ouvrir le fichier de configuration pour l’éditer :

    **sudo nano /etc/postfix/main.cf**

* Et modifier la directive ou le cas échéant l’ajouter :

    **message_size_limit = 10240000**


* Il est ensuite nécessaire de redémarrer le serveur de mail :

    **sudo /etc/init.d/postfix restart**

2. je n'arrive pas à envoyer d'e-mail depuis un client mail

May 23 19:58:16 www postfix/smtpd[30983]: NOQUEUE: reject: RCPT from unknown[78.250.209.10]: 454 4.7.1 <web-u80e@mail-tester.com>: Relay access denied; from=<frenchtechnews@frenchtech-news.xxx> to=<web-u80e@mail-tester.com> proto=ESMTP helo=<SRVSTATION94>

Solution : Vous devez ajouter le réseau de ta machine ( ou son ip ) dans mynetwork, pour le moment seul ton serveur est autorisé à envoyer des mails dans main.cf

3.  Relay Access Denied 

Cette erreur peut intervenir quand le Fournisseur d’Accès Internet bloque le port 25 utilisé pour les emails « sortants » (serveur SMTP).

Solution : 
Dans ce cas essayez de changer vos paramètres de serveur sortant et d’utiliser le port 587 ou le port 465 avec SSL activé.





