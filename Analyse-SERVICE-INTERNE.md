# Besoins techniques

L'entreprise WoodyToys voudrait que ses postes puissent bénéficier d’un accès aux services internes et externes (résolution DNS, services web).
Pour ce faire nous aurons besoins : 

* Serveur DNS (SOA INTERNE, RÉSOLVEUR).
* Serveur WEB (Interne,  ERP).
* Serveur de base de données (interne)

# Identification des solutions. 
* Pour [le serveur DNS](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Analyse-DNS) nous partons sur un serveur utilisant le logiciel **BIND9**
* Pour [le serveur Web](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Analyse-WEB) nous partons sur un serveur utilisant le logiciel  **Apache 2**

* Pour le serveur de base de données 

Nous ne ferons pas de comparaison pour le Service Web et DNS interne puisqu'ils vont utiliser les mêmes logiciels que les serveurs correspondant externe.

## Descriptif des solutions 

* **PostgreSQL** : le système de gestion de base de données relationnelle (SGBDR) open source le plus avancé au monde, mettant l'accent sur l'extensibilité et la conformité SQL. 

* **MariaDB** : MariaDB est un système de gestion de base de données facile à déployer. Il s'agit d'un fork communautaire de MySQL. C'est aujourd'hui, avec PostgreSQL, une référence dans le monde du logiciel libre. Facile à utiliser, très puissant. Gère les requêtes imbriquées, multi-threads, multi-utilisateurs. 

* **MongoDB** : Flexible et scalable, MongoDB est le système de gestion bases de données NoSQL le plus utilisé dans le monde.Une base de données NoSQL open-source qui offre des performances élevées. 

* **MySQL** : Base de donnée la plus utilisée sur internet pendant des années et très populaire, propriétaire, gratuit, performant, très populaire, multi-threadé, multi-utilisateurs… 

## Comparatif
<table>
<thead>
<tr>
<td><b>Solution </b></td>
<td><b>Structure de Données</b></td>
<td><b>Relationnelle </b></td>
<td><b> scalables  </b></td>
<td><b> Plateforme </b></td>
<td><b> licence  </b></td>
</tr>
</thead>

<tbody>

<tr>
<td>A.PostgreSQL </td>
<td> SQL</td>
<td> V </td>
<td> Verticale  </td>
<td> Multiplateforme </td>
<td> Open-Source </td>

</tr>
<tr>
<td>B.MariaDB</td>
<td> SQL </td>
<td> V  </td>
<td> Verticale </td>
<td> Multiplateforme   </td>
<td> GNU GENERALLY PUBLIC LICENSE </td>

</tr>
<tr>
<td>C.MongoDB</td>
<td> NO SQL </td>
<td> V </td>
<td> Horizontale </td>
<td> Multiplateforme    </td>
<td> 	Server Side Public License </td>

</tr>
<tr>
<td>D.MySQL</td>
<td> SQL 	</td>
<td> V </td>
<td> Verticale Complexe</td>
<td> Multiplateforme     </td>
<td>  	Licence publique générale GNU version 2 et licence propriétaire </td>


</tbody>
</table>

[Une petite comparaison des tendances Google](https://miro.medium.com/max/695/1*klaWsE_C3mZYEc_2Dz8tpQ.png)

# Choix, descriptif précis et justification de la solution

Suite au différents analyses nécessaires à la mise en place de notre réseau interne : 

* Nous utiliserons pour notre serveur DNS : BIND9 qui réponds parfaitement à notre besoin de résolution DNS.
* Nous utiliserons pour notre serveur Web : Apache qui permet la création d'une configuration LAMP.
* Nous utiliserons pour notre serveur de base de données : Mysql ⇒

- Notre équipe à une bonne base de connaissance face à ce logiciel et ses fonctionnalités.
- Peut parfaitement être couplé avec Apache comme LAMP (Linux, Apache, MySQL, PHP) sont omniprésentes parmi les offres d’hébergement.
- un système de gestion de bases de données relationnelles puissantes fonctionnant sous Linux (et gratuit)

## Éléments de configuration

* Création de conteneur Docker, un conteneur par services. 
* DNS (image avec Bind9), Web (image avec Apache) et Base de donnée (image avec Mysql).
* Configurations Résolutions de Noms.
* Configuration d'un serveur Web.
*Configuration serveur Base de donnée pour un accès externe pour le site de vente .









