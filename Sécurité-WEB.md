# Sécurisation

L'entreprise WoodyToys dispose de plusieurs sites web : 
* Un site de vente en ligne réservé aux revendeurs B2B.
* Un portail Web public présentant ses produits WWW . 
* Un site uniquement sur le réseau interne de 'entreprise permettant de gérer la gestion des contacts clients, des commandes, des stocks et l’organisation de la production.

Deux  sites seront dans la DMZ et donc accessibles via internet et un sur le réseau interne de l'entreprise. Une base de données devras donc être accessible à partir du réseau interne vers le site de vente externe B2B.

## identification des risques
### * Une attaque DDoS : 

Une attaque DDoS consiste à envoyer de multiples requêtes à la ressource Web attaquée dans le but d'entraver la capacité du site Internet à gérer les requêtes et bloquer son fonctionnement. Cela serais catastrophique pour notre site de vente B2B qui bloquerais l'activité de ventes en ligne de l'entreprise.

Solution : 

> 1. Pour notre part, nous avons une couverture [anti-DDos](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer. 
> 2. Déployer des pare-feux pour des attaques d'application sophistiquées
***
Nous avons mis en place en pare-feu entre l'interne et la zone DMZ dans laquelle se trouve nos serveurs Web, Ce pare-feu auras une option spécifiquement pour protéger les applications Web. Un pare-feu applicatif Web (WAF) . Un WAF permettras de filtrer, surveiller et bloquer tous trafics HTTP/S  malveillant circulant vers l’application Web, et empêche toute donnée non autorisée de quitter l’application.

### * Vol et modification d'informations ;

Nous avons une base de données qui sauvegarde les articles à vendre , une personne pourrait venir et modifier les prix des articles.

Solution :

> 1. Octroyer des droits d’accès différents
> 2. Durcir la protection des informations
> 3. Mettre en œuvre une gestion des droits d’information
> 4. Enregistrer toute modification
> 5. Identifier et classer les données sensibles
> 6.  Comprendre la diversité des menaces ciblant les données

### * La communication entre le client et serveur ;

La consultation de pages sur nos sites web est un moment ou les informations échangée peuvent être espionnées (confidentialité) ou modifiées (intégrité).

Solution : 

* Pour les données échangées entre le navigateur de l’internaute et les sites web, nous utiliserons un certificat **SSL/TLS** . 

## LES CONTRES-MESURES GÉNÉRALE :

- Mettre à jour le logiciel régulièrement
- Effectuer des sauvegardes
- Chaque site auras un certificat SSL/TLS pour l'établissement d'une liaison cryptée.


# Mise en place de la sécurité sur le VPS

## Configuration serveur WEB


* Supprimer la bannière de version du serveur **/etc/apache2/conf-available/security.conf** .


Il est toujours préférable de donner le moins d’informations possibles sur son système à de potentiels attaquants. Or, par défaut, Apache renvoie des entêtes HTTP contenant le nom et la version du serveur web ainsi que le nom du système d’exploitation : autant d’informations qui peuvent intéresser une personne mal intentionnée 

Voici les lignes permettant de cacher le nom et la version du serveur web dans les requêtes HTTP.

> 1. ServerTokens Prod ->  les informations sur la version et le système d'exploitation sont caché .
> 2. ServerSignature Off -> supprimera les informations de version de la page générée par Apache .

* Éviter les Attaques de type "Déni de service" (Denial of Service - DoS)

De façon à limiter la portée des attaques de type Denial of Service, il est conseillé de limiter le nombre de connexions simultanées MaxClients et en particulier le nombre de connexions persistantes MaxKeepAliveRequests. Celles-ci sont apparues avec la norme HTTP 1.1. Elles permettent d'effectuer des requêtes successives lors de la même connexion, ce qui augmente les performances du serveur. L'utilisation d'un timeout empêche les connexions sans fin.

Dans **/etc/apache2/apache.conf** ajouter les lignes suivantes : 


> 1. MaxClients 150 -> limiter le nombre de connexions simultanées à 150 .
> 2. KeepAlive On ->  Apache autorisera les connexions persistantes. Cela signifie que plus d'une connexion sera autorisée par demande .
> 3. MaxKeepAliveRequests 100 -> nombre de connexions persistantes .
> 4. KeepAliveTimeout 5 -> le nombre de secondes à attendre une autre demande du même client utilisant la même connexion. La valeur par défaut est de «5» secondes .

## HTTPS

De façon à avoir une communication sécuriser entre le client et notre serveur , nous devons obligatoirement avoir une communication dite HTTPS,HTTPS (Hypertext Transfer Protocol Secure ou protocole de transfert hypertexte sécurisé) est un protocole de communication Internet qui protège l'intégrité ainsi que la confidentialité des données lors du transfert d'informations. Pour cela nous devons avoir un certificat de sécurité par des autorités supérieures , nous utiliserons Let’s Encrypt  qui est une autorité de certification libre, automatisée et ouverte qui fournit des certificats gratuits X.509 pour le protocole cryptographique SSL/TLS au moyen d’un processus automatisé (via l’outil certbot).

Et notre serveur WEB écouteras sur le port 443 au lieu du 80 pour répondre aux requêtes .

* Configuration de certbot

> Installation de certbot sur apache : **apt install certbot python-certbot-apache** .

* Demander un certificat à Let’s Encryt. : 

_Exemple demander un certificat pour le site www.l1-3.ephec-ti.be._

> **certbot certonly --webroot -w /usr/local/apache2/htdocs/ -d www.l1-3.ephec-ti.be -d l1-3.ephec-ti.be**

_Explication de la commande : _

> Obtenir un certificat en incluant certonly et --webroot <br>
> --webroot-path ou -w avec le répertoire de premier niveau («racine Web») contenant les fichiers servis par votre serveur Web. <br>
> -d est le domaine

1. La première question que vous posera le Bot, c'est votre mail. Cette information est nécessaire notamment si ce certificat arrivait à expiration.

2. Il vous sera demandé par la suite d’accepter les conditions d’utilisation.

3. Renseigner le nom de domaine : * l1-3.ephec-ti.be.

4. La proposition d'activer la redirection http vers https.

5. Confirmation d’installation du certificat.

6. Vérifier si le site web www ou b2b est munis d'un cadenas qui signifie que le HTTPS est mis en place. Ou 
Si vous souhaitez tester la bonne sécurisation de votre installation, des sites telle que [Qualys](https://www.ssllabs.com/ssltest/index.html) qui va vérifier point par point votre sécurisation ssl.

## Pourquoi mon HTTPS ne fonctionnent pas 

La demande de  certificat auprès d'une autorité de certification (CA) ne fonctionnent pas puisque la configuration apache n'est pas bonne la lien entre le site web et le ServerNAme n'est pas détecter . Lors de l'ajout de mon domaine il me disent que celui-ci n'est pa trouver sur le serveur web or il est renseigner.

![Erreur certbot](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/documentation/Probl%C3%A8mes/VOIP/erreur-certbot.JPG)

Solution : 

Le faite d'avoir utiliser une image docker toute faite pour la configuration du WEb n'est pas la meilleur. Nous aurions du faire un configuration apache de A-Z et de renseigner nos propres informations telle le serveur de noms .



## Injection SQL

La faille SQLi, abréviation de SQL Injection, soit injection SQL en français, est un groupe de méthodes d'exploitation de faille de sécurité d'une application interagissant avec une base de données. Elle permet d'injecter dans la requête SQL en cours un morceau de requête non prévu par le système et pouvant en compromettre la sécurité. 

* Pour éviter que des injections SQL ne s'effectue via notre formulaire avec du PHP  :  

1. Désinfecter les entrées de l'utilisateur, la fonction **mysql_real_escape_string()** permet de supprimer  tous les caractères spéciaux d'une chaîne afin qu'ils perdent leur signification lorsqu'ils sont utilisés par la base de données.


2. Utilisez des déclarations préparées, L'idée est qu'au lieu d'envoyer la requête brute à la base de données, nous indiquons d'abord à la base de données la structure de la requête que nous enverrons.
 C'est ce que nous entendons par «préparer» une déclaration. Une fois qu'une déclaration est préparée, nous transmettons les informations en tant qu'entrées paramétrées afin que la base de données puisse «combler les lacunes» en branchant les entrées dans la structure de requête que nous avons envoyée auparavant. 

La fonction **bind_param()** Associe une variable PHP à un paramètre d'une requête SQL .

## Base de données

Pour la sécurité de notre base de données , le serveur web disposeras d'un utilisateur avoir des droits limité qui pourras seulement lire (select) et ajouter (insert). Cette utilisateur dispose de ces droits car ce sont ceux nécessaire au site web B2B.


### Création d'un utilisateur

1. Accédez à la ligne de commande et entrez dans le serveur MySQL

> mysql

2. Le script renvoie ce résultat, qui vérifie que vous accédez à un serveur MySQL.

> mysql>

3. Ensuite, exécutez la commande suivante :

> CREATE USER 'user_b2b'@'172.16.0.7' IDENTIFIED BY 'mot_de_passe';

### Droits à user_b2b

**toujours dans le serveur mysql**

> mysql> GRANT SELECT,INSERT,UPDATE ON db_b2b.* TO 'user_b2b'@'172.16.0.7';
> mysql> FLUSH PRIVILEGES;

- SELECT – Permet aux utilisateurs de récupérer des données
- INSERT – Permet à  l'utilisateur d’ajouter de nouvelles entrées dans les tableaux
- ON db_b2b.* - pour la base d données db_b2b . toutes les tables dans cette base de données. 
- FLUSH PRIVILEGES -> Prendre en compte les changements

## liaison serveur WEB à la base de données

### Solution 1 :

La première des solutions pour se connecter au serveur et accéder à nos bases de données MySQL serait d'établir directement une connexion vers la base de données dans le fichier php liées au formulaires b2b.

Dans le fichier php insérer ces lignes.


> $hostname='172.16.0.7'; -> IP du serveur Mysql <br>
> $user = "user_b2b"; -> Utilisateur pour la connexion à la base de données<br>
> $password = "mot_de_passe"; -> mot de passe pour les connexions<br>
> $database = "db_b2b"; -> base de données<br>
> $table = "todo_list"; -> table de données

### Solution 2

Nous postons généralement les fichiers de configurations sur GITHUB qui peut être vue pas tous , alors nous utiliserons un fichier ini qui pourras être analyse par le script PHP via une la fonction dans le PHP **parse_ini_file — Analyse un fichier de configuration**. Et les fichier ini ne seras pas poster sur Github avec un gitignore qui contiendras l'extension .ini .

* parse_ini_file() charge le fichier filename et retourne les configurations qui s'y trouvent sous forme d'un tableau associatif. 

> $mysql_config = parse_ini_file('mysql.ini');

* les variables contantant la configuration

> $mysql_host = $mysql_config['host'];<br>
> $mysql_username = $mysql_config['username'];<br>
> $mysql_password = $mysql_config['password'];<br>
> $mysql_database = $mysql_config['database'];

## les permissions sur les fichiers de configurations WEB

Nous devons crée un utilisateur spécifique pour la configuration apache, nous allons utiliser un utilisateur nommée apache et qu'il soit propriétaire des fichiers de configurations.

* Créez un utilisateur et un groupe appelés apache

>  groupadd apache<br>
>  useradd –G apache apache

* Changer la propriété du répertoire d'installation Apache en un utilisateur non privilégié nouvellement créé

> chown –R apache:apache /chemin_vers_configuration/apache


* attribuer directive utilisateur et groupe dna sle fichiers httpd.conf 

> User apache <br>
> Group apache

### Protéger les autorisations de répertoire binaire et de configuration

Par défaut, l'autorisation pour le binaire et la configuration est 755, ce qui signifie que tout utilisateur d'un serveur peut afficher la configuration. Vous pouvez interdire à un autre utilisateur d'accéder au dossier conf et bin.

* Modifier l'autorisation du dossier bin et conf

>  chmod –R 750 bin conf

*le propriaitaire des fichiers à tous les droits (lecture, écriture et exécution)
*le groupe propriaitaire des fichiers (lecture et exécution)
*les autres (aucun droit)






