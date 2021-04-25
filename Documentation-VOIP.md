# Documentation VOIP
EN PHASE DE TESTS

## Organisation des configurations

Les fichiers de configuration du service VOIP se trouvent dans le répertoire /etc/asterisk .

Ils ont organisé de la manière suivante :

- sip.conf : Configuration globale d'Asterisk, les options telle la langue de du serveur,les fichiers audios (répondeur,boite à message ...),les informations réseaux (adresse, port, ..) ... .
- users.conf : Configuration des utilisateurs,ce fichier sert à la définition des utilisateurs.
  Je divise ce fichier en trois sections
    [general] : Dans cette section, on retrouve les options qui s’appliquent à tous les utilisateurs.
    [template] : créer un template pour  faciliter la maintenance et l’ajout de nouveau utilisateurs, car on y retrouve les options communes.
    [user] : Dans cette dernière section, je rattache chaque utilisateur à un template et lui ajoute ces caractéristiques propres 

- extensions.conf : Configuration du Dialplan,Ce fichier que l’on appelle aussi le dialplan (plan d’appel) décrit l’action ou la suite d’actions qui se passe lorsque l’on essaie de joindre un numéro (une extension).

- voicemail.conf : Configuration des messageries

- rtp.conf : ce fichier permet globalement de l’utiliser à l’intérieur   de votre réseau.

    
## Maintenance
Procédure pour mettre à jour le(s) logiciel(s) serveur

### Maj asteriks.
- Pour mettre a jour asteriks,vous devez arrêter le service asteriks : **service asterisk stop**
- Ensuite, vous devez vérifier s’il existe une nouvelle version de bind : **apt-get update asterisk** .(compare les versions et télécharge si nouvelle)
- Pour activer la mises à jour, il faut utiliser : **apt-get upgrade** .
- Puis redemarrer le services : **service asterisk start** .

### Procédure en cas d'ajout d'un nouvel utilisateur vous devez 

Pour ajouter un nouvel utilisateur, vous devez Modifier le fichier /etc/asterisk/users.conf .

Soit l'ajouter en y insérant tous les paramètres : 

`[6001]		;numéro SIP`<br>
`type=friend	;type d'objet SIP`<br>
`host=dynamic	;se connecter au compte à partir de n'importe quelle appareil`<br>
`dtmfmode=rfc2833;type de rfc utilisée`<br>
`disallow=all	;Désactivation de tous les codecs`<br>
`allow=ulaw	;Activation du codec µlaw`<br>
`fullname = Ben-Tahri Merwane;nom et prénom`<br>
`username = BlackBuu;son surnom pour les connections sur clients`<br>
`secret=voipmerwane; mot de passe`<br>
`context = IT; contexte utiliser pour le Dialplan`

Ou la création d'utilisateur via template.
Vous devez créer un template avec tous les paramètres que vous voulez donner au utilisateurs.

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

### Procédure de modification de configuration

* Chacun de nos serveurs est un conteneur docker donc nous devons accéder à son contenue via la commande: **docker exec -ti voip bash**.
* Aller à l'endroit ou se trouve nos fichiers de configurations asterisk : **cd /etc/asterisk**
vous avez 5 fichiers de configurations 

`sip.conf : Configuration globale d'Asterisk`
`rtp.conf : Configuration accès interne.`
`users.conf : Configuration des utilisateurs`
`extensions.conf : Configuration du Dialplan`
`voicemail.conf : Configuration des messageries`

* Lors de chaque modification le serveur dois la prendre en compte pour ce faire une redémarrage du service docker est nécessaire : **systemctl restart asterisk** .

## Troubleshooting
Procédures et collecte d'information

## Installation 

Durant l'installation d'asterisk plusieurs erreur ce sont produite : 

**A**. lors de l'installation via le dockerfile il me mit une erreur qui ne trouvais pas le wget or le wget est très important lors de l'installation d'asterisk puisqu'il permet de télécharger des fichiers à partir du Web.

![wget résolution](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/documentation/Probl%C3%A8mes/VOIP/resolution-wget.png)

Pour résoudre ce problème de j'ai dû installer la wget via son paquet à l'aide de la commande **apt-get install wget **.

**B.** Lors de l'installation de asterisk nous avons une étape dans le dockerfile qui permet de vérifier le processus de compilation et  mettre en place les fichier de configuration.

The command '/bin/sh -c ./configure' returned a non-zero code: 12
The command '/bin/sh -c make' returned a non-zero code: 2

Les erreurs se suivait puisque les étape se suivent dans mon dockerfile.

Pour résoudre ce problème, j'ai dû mettre sur la même étape du dockerfile , le problème étais le processus de compilation devait directement être suivis par la configuration de fichier.
![résolution ./configure et make erreur ](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/documentation/Probl%C3%A8mes/VOIP/r%C3%A9solution%20configure.JPG)

**C.** Lors de la création de mon conteneur pour le serveur VOIP une erreur de connectivitée s'affichait : 

[Problème de connectivitée](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/documentation/Probl%C3%A8mes/VOIP/proxy.JPG)

Le problème venait des port rtp, lors de sa configuration dans le rtp.conf j'avais une marge de 50 ports entre les début et la fin.<br>
Mais docker n'accepte pas un rangs de 50 ports directement mais des plages de 10.<br>
Pour ce faire j'ai écrit la commande :<br> ** docker run -ti -p 135.125.101.215:5060:5060/udp -p 135.125.101.215:5060:5                                                                                                                                                             060/tcp -p 19950-19960 -p 19960-19970 -p 19970-19980 -p 19980-19990 -p 19990-200                                                                                                                                                             00  --name VOIP --network reseau-DMZ --ip 172.16.1.8 voip**



En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

    Logs : Fichiers  /var/log/asterisk mais vous pouvez les contrôler avec un fichier loggin.conf
    
    Logs de conteneur docker : lorsque mon conteneur voip à un problème (erreur de création ou ne veut pas démarrer),je tape la commande docker log voip.

    Procédure de test  : Taper la commande "asterisk -rvvvv" pour vérifier le bon fonctionnement de votre serveur Asterisk  . 
![](https://i0.wp.com/blog.malandra.be/wp-content/uploads/2018/01/command-asterisk-rv.png?ssl=1)

Erreurs fréquentes

* lors de la création d'un conteneur l'oublie des ports 5060 pour le voip.
* un ; manquant ou devant une ligne de configuration .
* ne pas laisser d'espace entre le numéro de sip et sa configuration ou sinon l'utilisateur ne seras pas pris en compte


   
