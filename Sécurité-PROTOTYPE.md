# Sécurisation

L'entreprise WoodyToys dispose de différents Services : 

4 de ses services tourne dans la DMZ sous 3 VPS Différents .

VPS Merwane : VOIP,DNS PUBLIC
VPS Séverin : WEB PUBLIC
VPS MICKAEL : MAIL,

1 de ses services tourne sur un réseau interne.

## identification des risques : 

Nos différents services tournes sur des VPS OVH en ligne.

**Une attaque DDoS :**

Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

![Une représentation de l'attaque DDoS](https://www.ovh.com/fr/files/IlluZombie.png)

Solution : 

1. Mise en place de  pare-feux pour des attaques d'application sophistiquée
2. Pour notre part, nous avons une couverture [ANTI-DDoS](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer.

**Une attaque (Brute Force) sur le mot de passe de notre VPS:**

Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles.

L’attaque peut se faire par ordre alphabétique. Cependant, l’ordre du test peut être optimisé par la consultation d’un dictionnaire de mot de passe les plus souvent utilisée, par exemple.

Plus le mot de passe est long et complexe, plus il est difficile de casser le mot de passe. Cependant, des optimisations heuristiques une méthode de calcul qui fournit rapidement une solution réalisable peuvent donner des résultats dans des délais beaucoup plus courts.

Solution : 

Renforcer le mot de passe ou la clé :

* Utilisation de mots de passe robustes
* Utiliser la plus grande gamme de symboles et de caractères possibles
* Éviter l’emploi de mots communs
* Générer un mot de passe de manière aléatoire
* Limitation temporelle des connexions

**Attaque sur un port non-utiliser : **

Sur nos VPS nous utilisons différents services, mais laissons des services non-utiliser ce qui laisse un port non-utiliser ouvert.

Solution : 

* Vérifier quelle sont les ports ouverts de nos VPS (netstat -taupe |grep LISTEN)
* N'utiliser que les ports nécessaires au services (exemple dans mon cas DNS et VOIP ce sont les ports 53 et 5060 qui sont ouvert)

**Usurpation d'identité du serveur**

Le spoofing consiste à déguiser une communication provenant d’une source inconnue en communication provenant d’une source connue et fiable.
Ce faire passer pour moi et accéder au information du serveur.
C'est pour cela que nous utilisons toute connexion à notre VPS en SSH pour notre confidentialité,intégrité et authentification.

Solution : 

* Connexion SSH au VPS (Obligatoire)
* Désactiver l’authentification par mot de passe
* Protéger votre clé privée par une passphrase. 

## LES CONTRES-MESURES GÉNÉRALE :

* Désactivation de l'authentification par root
* connexion SSH!
* Utiliser un FailBan
* Consulter régulièrement les logs 
* Mises à jour des VPS




