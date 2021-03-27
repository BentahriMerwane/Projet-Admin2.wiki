# Besoins techniques

L'entreprise WoodyToys voudrait que ses postes puissent bénéficier d’un accès aux services internes et externes (résolution DNS, services web).
Pour ce faire nous aurons besoins : 

* Serveur DNS (SOA INTERNE, RÉSOLVEUR).
* Serveur WEB (Interne,  ERP).
* Serveur de base de données (interne)

# Identification des solutions. 
* Pour [le serveur DNS](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Analyse-DNS) nous partons sur un serveur utilisant le logiciel **BIND9**
* Pour [le serveur Web](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Analyse-WEB) nous partons sur un serveur utilisant le logiciel  **Apache 2**

Nous ne ferons pas de comparaison pour le Service Web et DNS interne puisque il utilisent les même technologie que les services correspondant externe.

* Pour le serveur de base de données 

## Descriptif des solutions 

* **eSKUel** : Il est décrit de la façon suivante sur le site  : "eskuel est une administration de base de données MySQL écrite en PHP. Elle permet de gérer entièrement et simplement une ou plusieurs bases sans connaissances particulières en SQL." En bref, il s'agit d'un concurrent, de phpMyAdmin. 

* **MariaDB** : MariaDB est un système de gestion de base de données facile à déployer. Il s'agit d'un fork communautaire de MySQL. C'est aujourd'hui,avec PostgreSQL, une réference dans le monde du logiciel libre. Facile à utiliser, très puissant. Gère les requêtes imbriquées, multi-threads, multi-utilisateurs. 

* **MongoDB** : Flexible et scalable, MongoDB est le système de gestion bases de données NoSQL le plus utilisé dans le monde.Une base de données NoSQL open-source qui offre des performances élevées. 

* **MySQL** : Base de donnée la plus utilisée sur internet pendant des années et très populaire, propriétaire, gratuit, performant, très populaire, multi-threadé, multi-utilisateurs… 



# Choix, descriptif précis et justification de la solution

Suite au différents analyses nécessaires à la mise en place de notre réseau interne : 

* Nous utiliserons pour notre serveur DNS : BIND9 qui réponds parfaitement à notre besoin de résolution DNS.
* Nous utiliserons pour notre serveur Web : Apache9 qui permet Lagestion des contacts clients, des commandes, des stocks et l’organisation dela production est gérée par un outil ERP Web uniquement accessible surle réseau interne comme demander. 





