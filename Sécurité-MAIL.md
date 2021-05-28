# Sécurisation

## Identification des risques

* Le Spam : Fait d'envoyer un grand nombre de mail en peu de temps pour bloquer
une boite mail. 

* le Phishing : Fait d'envoyer des emails avec le domaine de la société pour
tromper les clients et non clients en les dirigeants vers un formulaire dans
le but de leurs soutirer des informations.

 * Vol de mots de passes : Les personnes se connectant à une borne WiFi publique, ne sont pas protégé par une clé d’accès. Leurs données ne sont donc pas cryptées et celles-ci circulent en clair, y compris les mots de passe de comptes e-mail. Une personne disposant d’un logiciel de « reniflage » de trafic réseau peut donc récupèrer ces informations très facilement.

* SMTP non chiffré : Le protocole responsable de la transmission ou de l'envoi de courrier électronique est SMTP. Les serveurs et les clients SMTP communiquent normalement en clair sur Internet. Dans de nombreux cas, cette communication passe par un ou plusieurs routeurs qui ne sont pas contrôlés ou auxquels aucune des parties ne fait confiance. Un tel routeur non fiable peut permettre à un tiers de surveiller ou de modifier les communications entre le serveur et le client.

* Imap et Pop3 non chiffré : 
IMAP et POP3 utilisent un processus de connexion qui permet à l'utilisateur de se connecter par des voies non cryptées, ce qui fait que les informations d'identification sont envoyées en clair sur le réseau. C'est un défaut important car les mots de passe des utilisateurs sont transmis en clair par le serveur de messagerie, ce qui les rend facilement accessibles aux pirates et aux personnes mal intentionnées.

## Contre-mesures

* Pour contrer le spam : 
    * Ne pas répondre à un spam afin que l’expéditeur ne sache pas si l’adresse électronique utilisée est valide ou non.
    * Ne pas cliquer sur les liens intégrés dans le message et ne pas ouvrir les pièces jointes au spam, afin que l’expéditeur ne puisse pas récupérer 
      d’informations par le biais de cookies ou d'autres traceurs informatiques
    * Ne pas communiquer son adresse ne ligne 
    * Utilisation d'un proxy SMTP et d'un reverse DNS( filtrage des mails)
    * Utilisation de différents protocoles (SPF, DKIm, DMARC)


DKIM : Le DomainKeys Identified Mail, ou DKIM, est un protocole d'authentification permettant de faire le lien entre un nom de domaine et un message. Le protocole permet de signer votre email avec votre nom de domaine.

SPF : Le protocole Simple Mail Transfer Protocol (SMTP) utilisé pour le transfert du courrier électronique sur Internet ne prévoit pas de mécanisme de vérification de l'expéditeur, c'est-à-dire qu'il est facile d'envoyer un courrier avec une adresse d'expéditeur factice, voire usurpée. SPF vise à réduire les possibilités d'usurpation en publiant, dans le DNS, un enregistrement (de type TXT)3 indiquant quelles adresses IP sont autorisées ou interdites à envoyer du courrier pour le domaine considéré.

DMARC : DMARC standardise la façon dont les destinataires (au sens des MTA destinataires) réalisent l'authentification des courriels en utilisant les mécanismes de Sender Policy Framework et de DomainKeys Identified Mail. Cela signifie que l'expéditeur (au sens d'un MTA expéditeur) recevra les résultats de l'authentification de ses messages par tout destinataire qui implémente DMARC (AOL, Gmail, Outlook, Yahoo!, etc.).
Une politique DMARC autorise l'expéditeur à indiquer que ses courriels sont protégés par SPF et/ou DKIM et indique au destinataire ce qu'il doit faire si ces méthodes d'authentification échouent (ex. : rejeter tous les courriels sans DKIM et prévenir une adresse électronique). DMARC supprime les conjectures que le destinataire doit faire à propos de la façon de gérer ces messages en échec, limitant ou supprimant l'exposition de l'utilisateur aux messages potentiellement frauduleux ou dangereux. DMARC fournit également un moyen pour les destinataires de rendre compte à l'émetteur du message qu'il a réussi ou échoué l'évaluation DMARC.


* Pour contrer le phishing : 
    * Si un courriel vous semble douteux, ne cliquez pas sur les pièces jointes ou sur les liens qu’il contient ! Connectez-vous en saisissant l’adresse 
      officielle dans la barre d’adresses de votre navigateur.
    * Si vous réglez un achat en ligne et que vous devez donc fournir des informations relatives à votre carte bancaire, vérifiez que vous êtes sur un 
      site web sécurisé dont l’adresse commence par « https ».
    * Ne communiquez jamais d'informations confidentielles par mail. Aucun site web fiable ne vous le demandera !
    * Vérifiez que votre antivirus est à jour pour maximiser sa protection contre les programmes malveillants.
    * Utilisez le filtre contre le filoutage du navigateur internet : la plupart des navigateurs existants proposent une fonctionnalité d’avertissement 
      contre le filoutage. Leurs principes peuvent être différents (liste noire, liste blanche, mot clé, etc.) mais toutes ces fonctions aident à 
      maintenir votre vigilance.
    * Utilisez un logiciel de filtre anti-pourriel ou les fonctionnalités de classement automatique en tant que spam de votre boite de réception : même  
      si ces filtrages ne sont pas exhaustifs, ils permettent de réduire le nombre de ces courriels.

* Pour contrer le vol de mot de passe et le probleme de chiffrement d'Imap et Pop3 : 
    * Utiliser le protocole TLS
    * Utiliser le protocole SSL
SSL et TLS sont deux protocoles cryptographiques qui permettent l’authentification, et le chiffrement des données qui transitent entre des serveurs, des machines et des applications en réseau (notamment lorsqu’un client se connecte à un serveur Web). Le SSL est le prédécesseur du TLS.

* Pour chiffrer SMTP : 
On utilisera l’authentification SMTP, souvent abrégée en SMTP-Auth ou ASMTP. 
(C' est une extension de SMTP étendu (ESMTP), qui est une extension de protocole réseau SMTP. Il permet à un client SMTP (un expéditeur d’emails) de se connecter à un serveur SMTP (un fournisseur d’emails) en utilisant un mécanisme d’authentification. Ainsi, seuls les utilisateurs de confiance peuvent envoyer des emails sur le réseau et les transférer via le serveur. Les données du journal peuvent également être utilisées pour déterminer qui a utilisé le serveur comme relais de messagerie.) 

Une caractéristique essentielle de l’ASMTP est que les emails sont acceptés via le port 587/TCP (le SMTP-Auth-Port) au lieu du port traditionnel 25/TCP, qui est la base obligatoire pour ESMTP. Le protocole contient essentiellement une sélection de mécanismes d’authentification avec différents niveaux de sécurité qu’un serveur SMTP peut utiliser, en fonction de sa configuration, pour vérifier la fiabilité d’un client SMTP.


## Configurations des contre-mesures 