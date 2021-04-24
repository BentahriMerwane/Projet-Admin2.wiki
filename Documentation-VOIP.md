# Documentation VOIP
# EN PHASE DE TESTS

## Organisation des configurations

Les fichiers de configuration du service VOIP se trouvent dans le répertoire /etc/asterisk .

Ils ont organisé de la manière suivante :

- sip.conf : Configuration globale d'Asterisk
- users.conf : Configuration des utilisateurs
- extensions.conf : Configuration du Dialplan
- voicemail.conf : Configuration des messageries

    
## Maintenance
Procédure pour mettre à jour le(s) logiciel(s) serveur

### Maj asteriks.
- Pour mettre a jour asteriks,vous devez arrêter le service asteriks : **service asterisk stop**
- Ensuite, vous devez vérifier s’il existe une nouvelle version de bind :** apt-get update asterisk** .(compare les versions et télécharge si nouvelle)
- Pour activer la mises à jour, il faut utiliser : **apt-get upgrade** .
- Puis redemarrer le services : **service asterisk start** .

Procédure en cas d'ajout d'un nouvel utilisateur vous devez 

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
`[template](!)`
`type=friend`
`host=dynamic`
`dtmfmode=rfc2833`
`disallow=all`
`allow=ulaw`
`context = work`

Et utiliser ce template pour la création d'un nouvel utilisateur.

`[6003](template)`
`fullname = John DOE`
`username = jdoe`
`secret=secret`

⚠️ Vous devez effectuer un redémarrage du service après chaque modification de ses fichiers de configurations.

## Troubleshooting
Procédures et collecte d'information

## Installation 

Durant l'installation d'asterisk plusieurs erreur ce sont produite : 

A. lors de l'installation via le 


En cas de dysfonctionnement, voici les éléments à observer pour trouver des informations de debug :

    Logs : Fichiers /X/Y/logs.log
    Procédure de test 1 : Taper la commande "...." pour tester la joignabilité du service. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.
    Procédure de test 2 : Taper la commande "...." pour tester si le service répond XX à une requête YY. Si résultat XXX : Le problème vient de <...>, sinon, le problème ailleurs.

Erreurs fréquentes

    Oubli de la configuration des ports UDP => le service n'est pas joignable
    Permissions incorrectes sur le fichier XXX => La page demandée ne s'affiche pas
    ...
