# Besoins techniques

L'entreprise WoodyToys voudrait que ses postes puissent bénéficier d’un accès aux services internes et externes (résolution DNS, services web).
Pour ce faire nous aurons besoins : 

* Serveur DNS (SOA INTERNE, RÉSOLVEUR).
* Serveur WEB (Interne,  ERP).
* Serveur de base de données (interne)

# Identification et comparaison des solutions possibles

# Identification des solutions. 
* Pour [le serveur DNS](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Analyse-DNS) nous partons sur un serveur utilisant le logiciel **BIND9**
* Pour [le serveur Web](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Analyse-WEB) nous partons sur un serveur utilisant le logiciel  **Apache 2**
* Pour le serveur de base de données nous utiliseront Mysql .

# Choix, descriptif précis et justification de la solution

### Comme solution pour le serveur DNS interne nous avons choisis **BIND9**:

* Le logiciel BIND9 propose à la fois d’être un résolveur DNS OU un SOA .
* Reconnue comme étant stable avec des nombreuses fonctionnalités
* Notre équipe à une bonne base de connaissance face à ce logiciel et ses fonctionnalités.
* Le plus utilisé au monde avec une documentation très large

Ce qui nous à fait choisir Bind9 est sa polyvalence , la faite de pouvoir être utiliser comme un résolveur et un soa nous convient parfaitement comme besoin pour l'entreprise.

### Comme solution pour le serveur WEB nous avons choisis **Apache 2** : 

* L'un des web serveurs le plus ancien et le plus utilisés au monde possédant une documentation très large.
* Gratuit et très facile à installer sur nos VPS.
* Notre équipe à une bonne base de connaissance face à ce logiciel et ses fonctionnalités.
* Nous conviens si nous créons un serveur Web LAMP.

Ce qui nous à fait choisir Apache est la faite qu'il est grandement utilisée dans un monde et qu'il est utilisation pour créer un serveur LAMP .
Serveur Web - LAMP : LAMP est un acronyme pour Linux, Apache, MySQL, PHP comme tous les logiciels à notre disposition ce qui nous offre un accès avec une documentation précise sur ce type de serveur. 

### Comme solution pour le serveur de base de données nous avons choisis **MySQL** : 

* il est demandé dans le cahier des charges
* Nous est nécessaire au serveur LAMP pour le web.

# Éléments de configuration

- [] Création d'un réseau interne pour mettre le serveur DNS,Web,Base de données

**Pour le DNS interne :**

-[] Installation du logiciel BIND9

`Résolveur Interne`
- [] Configurer les fichiers nécessaires au résolveur interne
- [] Configuration du fichier named.conf.options pour le résolveur interne (Adapter les options générales du résolveur)
- []  Création du résolveur avec les dockerfile
-[] Configurer les postes utilisateurs

`Soa Interne`

- [] Configuration des fichiers nécessaire au SOA INTERNE
- [] Création et configuration des fichiers de bases (named.conf, named.conf.option, named.conf.local)
- [] Création du fichier de zone pour la zone interne 
- [] Création du fichier de zone reverse pour la zone interne
- [] La zone interne n'est pas accessible de l'extérieur
- []  Création du SOA interne avec les dockerfile

**Pour le serveur WEB**

- [] Installation du logiciel Apache .
- [] Configuration des fichiers nécessaire au Web Interne
- [] Création et configuration des fichiers de bases
- [] Configuration dans le répertoire /etc/httpd/conf/: Contient le fichier httpd.conf, qui est le fichier de config principal.
- [] /etc/httpd/conf.d/ : Contient les fichiers de config secondaires, permet une hiérarchisation de la configuration
- [] le site intranet est dynamique, fonctionne avec PHP/MySQL et permet l’ajout et l’affichage de données dans une base de données
- [] Le site intranet est accessible depuis l’intérieur du réseau
- [] Le site intranet est inaccessible depuis Internet


**Pour le serveur de base de données**

- [] installation du logiciel MySQL
- [] Configuration de la base de données 











 





























