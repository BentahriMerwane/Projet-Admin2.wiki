# Documentation VOIP
EN PHASE DE TESTS

## Organisation des configurations

Les fichiers de configuration du service VOIP se trouvent dans le répertoire /etc/asterisk .

Ils ont organisé de la manière suivante :


La configuration de notre serveur VOIP est divisé en 6 fichiers:

- [sip.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/sip.conf):

Ce fichier contiendra les options générales de votre configuration comme la langue,les informations réseaux (adresse, port, ..),les options pour gérer le NAT.

- [users.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/users.conf):

Ce fichier contient la Configuration des utilisateurs,crée via un template ou non.

- [extensions.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/extensions.conf)

Ce fichier que l’on appelle aussi le dialplan (plan d’appel) décrit l’action ou la suite d’actions qui se passent lorsque l’on essaie de joindre un numéro (une extension).

- [voicemail.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/voicemail.conf)

Ce fichier contient les Configurations des messageries des utilisateurs.

- [rtp.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/rtp.conf)

Ce fichier contrôle les ports RTP (Real-time Transport Protocol) qu'Asterisk utilise pour générer et recevoir le trafic RTP.
 
- [features.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/features.conf)

Ce fichier contient différentes fonctionnalités dans notre cas nous l'utilisons pour le transfert appels


    
## Maintenance
Procédure pour mettre à jour le(s) logiciel(s) serveur

### Maj asteriks.
- Pour mettre a jour asteriks,vous devez arrêter le service asteriks : **service asterisk stop**
- Ensuite, vous devez vérifier s’il existe une nouvelle version d'asterisk: **apt-get update asterisk** .(compare les versions et télécharge si nouvelle)
- Pour activer les mises à jour, il faut utiliser : **apt-get upgrade** .
- Puis redémarrer le service : **service asterisk start** .

### Procédure en cas d'ajout d'un nouvel utilisateur vous devez 

Pour ajouter un nouvel utilisateur, vous devez Modifier le fichier /etc/asterisk/users.conf .

Soit l'ajouter en y insérant tous les paramètres : 

`[6001]		;numéro SIP`<br>
`type=friend	;type d'objet SIP`<br>
`host=dynamic	;se connecter au compte à partir de n'importe quel appareil`<br>
`dtmfmode=rfc2833;type de rfc utilisée`<br>
`disallow=all	;Désactivation de tous les codecs`<br>
`allow=ulaw	;Activation du codec µlaw`<br>
`fullname = Ben-Tahri Merwane;nom et prénom`<br>
`username = BlackBuu;son surnom pour les connections sur clients`<br>
`secret=voipmerwane; mot de passe`<br>
`context = IT; contexte utiliser pour le Dialplan`

Ou la création d'utilisateur via template.
Vous devez créer un template avec tous les paramètres que vous voulez donner aux utilisateurs.

`#creation de template pour une création plus facile user`
`[template](!)`<br>
`type=friend`<br>
`host=dynamic`<br>
`dtmfmode=rfc2833`<br>
`disallow=all`<br>
`allow=ulaw`<br>
`context = work`<br>

Et utiliser ce template pour la création d'un nouvel utilisateur.

`[6003](template)`<br>
`fullname = John DOE`<br>
`username = jdoe`<br>
`secret=secret`

⚠️ Vous devez effectuer un redémarrage du service après chaque modification de ses fichiers de configurations.

Pour vérifier votre nouvel utilisateur , aller dans le CLI du serveur asterisk : **asterisk -rvvvv** <br>
et taper la commande : **sip show users ou sip show peers**,qui permet la visualisation des utilisateurs de ce serveur VOIP

![Visualisation des utilisateurs](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/documentation/Probl%C3%A8mes/VOIP/show_users.PNG)


### Procédure de modification de configuration

* Chacun de nos serveurs est un conteneur docker donc nous devons accéder à son contenue via la commande: **docker exec -ti voip bash**.
* Aller à l'endroit ou se trouve nos fichiers de configurations asterisk : **cd /etc/asterisk**
vous avez 5 fichiers de configurations 

`sip.conf : Configuration globale d'Asterisk`<br>
`rtp.conf : Configuration accès interne.`<br>
`users.conf : Configuration des utilisateurs`<br>
`extensions.conf : Configuration du Dialplan`<br>
`voicemail.conf : Configuration des messageries`<br>
`features.conf : Configuration des transferts`

* Lors de chaque modification le serveur dois la prendre en compte pour ce faire un redémarrage du service docker est nécessaire : **systemctl restart asterisk** . Ou redémarrer le conteneur **docker restart VOIP** . 

## Troubleshooting
Procédures et collecte d'information

## Installation 

Durant l'installation d'asterisk plusieurs erreurs ce sont produite : 

**A**. lors de l'installation via le dockerfile il me mit une erreur qui ne trouvais pas le wget or le wget est très important lors de l'installation d'asterisk puisqu'il permet de télécharger des fichiers à partir du Web.

![wget résolution](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/documentation/Probl%C3%A8mes/VOIP/resolution-wget.png)

Pour résoudre ce problème de j'ai dû installer la wget via son paquet à l'aide de la commande **apt-get install wget **.

**B.** Lors de l'installation de asterisk nous avons une étape dans le dockerfile qui permet de vérifier le processus de compilation et  mettre en place les fichiers de configuration.

The command '/bin/sh -c ./configure' returned a non-zero code: 12
The command '/bin/sh -c make' returned a non-zero code: 2

Les erreurs se suivait puisque les étape se suivent dans mon dockerfile.

Pour résoudre ce problème, j'ai dû mettre sur la même étape du dockerfile , le problème étais le processus de compilation devait directement être suivis par la configuration de fichier.
![résolution ./configure et make erreur ](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/documentation/Probl%C3%A8mes/VOIP/r%C3%A9solution%20configure.JPG)

**C.** Lors de la création de mon conteneur pour le serveur VOIP une erreur de connectivitée s'affichait : 

![](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/documentation/Probl%C3%A8mes/VOIP/proxy.JPG)


Le problème venait des ports rtp, lors de sa configuration dans le rtp.conf j'avais une marge de 50 ports entre le début et la fin.<br>
Mais docker n'accepte pas des rangs de 50 ports directement, mais des plages de 10.<br>
Pour ce faire j'ai écrit la commande :<br> **docker run -ti -p 135.125.101.215:5060:5060/udp -p 135.125.101.215:5060:5                                                                                                                                                             060/tcp -p 19990-20000   --name VOIP --network reseau-DMZ --ip 172.16.1.8 voip**

En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

    Logs : Fichiers  /var/log/asterisk mais vous pouvez les contrôler avec un fichier loggin.conf
    
    Logs de conteneur docker : lorsque mon conteneur voip à un problème (erreur de création ou ne veut pas démarrer),je tape la commande docker logs voip.

Commande :

    * Pour voir "en direct" les logs (tail -f) tail -f /var/log/nom_fichier_log
    * Rechercher un paquet en particulier grep -R "nom_du_paquet" /var/log/*
    * Avoir les 20 dernières lignes d'un fichier log tail -n 20 /var/log/messages |less


    Procédure de test  : Taper la commande "asterisk -rvvvv" pour vérifier le bon fonctionnement de votre serveur Asterisk  . 
![](https://i0.wp.com/blog.malandra.be/wp-content/uploads/2018/01/command-asterisk-rv.png?ssl=1)

Erreurs fréquentes

* lors de la création d'un conteneur l'oublie des ports 5060 pour le voip.
* un ; manquant ou devant une ligne de configuration .
* ne pas laisser d'espace entre le numéro de sip et sa configuration ou sinon l'utilisateur ne seras pas pris en compte


   
