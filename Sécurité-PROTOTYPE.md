L'entreprise WoodyToys dispose de différents Services,les services tournes sur 3 VPS : 

* VPS Merwane : VOIP,DNS PUBLIC
* VPS Séverin : WEB PUBLIC
* VPS MICKAEL : MAIL

## identification des risques : 

### Une attaque DDoS :

Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.

![Une représentation de l'attaque DDoS](https://www.ovh.com/fr/files/IlluZombie.png)

**Solution :**

_1. Mise en place de  pare-feux pour des attaques d'application sophistiquée_ <br>
_2. Pour notre part, nous avons une couverture [ANTI-DDoS](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer._

### Une attaque (Brute Force) sur le mot de passe :

Les attaques par brute force consistent à trouver un mot de passe ou une clé en testant successivement toutes les combinaisons possibles.

L’attaque peut se faire par ordre alphabétique. Cependant, l’ordre du test peut être optimisé par la consultation d’un dictionnaire de mot de passe les plus souvent utilisée, par exemple.

Plus le mot de passe est long et complexe, plus il est difficile de casser le mot de passe. Cependant, des optimisations heuristiques une méthode de calcul qui fournit rapidement une solution réalisable peuvent donner des résultats dans des délais beaucoup plus courts.

**Solution :** 

_1. La meilleur des solutions est de ne plus utiliser de mot de passe, mais l'authentification par clé_ <br>
_2. Utilisation de mots de passe robustes_ <br>
_3. Utiliser la plus grande gamme de symboles et de caractères possibles_ <br>
_4. Éviter l’emploi de mots communs_ <br>
_5. Limitation temporelle des connexions_ 

### Attaque sur un port non-utiliser :

Durant la configuration de nos VPS nous utilisons différents services et certains nécessites des ports spécifiques pour leurs utilisations, mais d'autre port ne sont pas nécessaires et devrons être fermée afin d'éviter des attaque sur ces port utiliser

**Solution :**

_1. Vérifier quelle sont les ports ouverts de nos VPS (netstat -taupe |grep LISTEN)_ <br>
_2. N'utiliser que les ports nécessaires au services (exemple dans mon cas DNS et VOIP ce sont les ports 53 et 5060 qui sont ouvert)_

**Usurpation d'identité du serveur**

Le spoofing consiste à déguiser une communication provenant d’une source inconnue en communication provenant d’une source connue et fiable.
Ce faire passer pour moi et accéder au information du serveur.
C'est pour cela que nous utilisons toute connexion à notre VPS en SSH pour notre confidentialité,intégrité et authentification.

**Solution :**

_1. Connexion SSH au VPS (Obligatoire)_ <br>
_2. Désactiver l’authentification par mot de passe_ <br>
_3. Protéger votre clé privée par une passphrase._

## LES CONTRES-MESURES GÉNÉRALE :

* Désactivation de l'authentification par root
* connexion SSH!
* Utiliser un FailBan
* Consulter régulièrement les logs 
* Mises à jour des VPS




