# Besoins techniques

L'entreprise WoodyToys voudrait un outil de gestion de stock, d'organisation de la production et de point de vente. Le service WEB contient un portail web public qui présente les articles (www.woodytoys.be) et un site web de vente en ligne réservé aux revendeurs (b2b.woodytoys.be). Le site en vitrine sera un site statique (HTML/CSS) et les deux autres points de ventes seront implémenté en dynamique (PHP/ MySQL). Basé de données nécessaires. L'entreprise aura besoin d'un web serveur, type Apache ou IIS pour héberger le site. Ainsi qu'une base de données pour stocker les données de l'entreprise et de leurs clients.

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles
* Apache2 : Apache est un logiciel libre crée et maintenu par la fondation Apache. Il est l'un des server web les plus utilisés au monde. Il fonctionne principalement sous Unix et Windows. Apache est conçu pour prendre en charge de nombreux modules lui donnant des fonctionnalités supplémentaires.
* IIS : Logiciel propriétaire de Windows. Fais aussi partit des serveurs les plus utilisés. Mauvaises réputation dans ces début en cause de nombreuses failles de sécurité. 
* NGINX : NGINX est un logiciel libre et Opensource de web server mais peut aussi servir de proxy inverse. Il fait aussi partit du top 3 des serveur web les plus utilisés et contrairement au à la plus part des autres services de ce type, il fonctionne en asynchrone.  

## Comparatif 

<table>
<thead>
<tr>
<td><b>Solution </b></td>
<td><b>Authentification d'accès de base</b></td>
<td><b>Authentification HTTP</b></td>
<td><b>    SSL/TLS </b></td>
<td><b> Supporte IPV6 </b></td>
<td><b> Virtual hosting </b></td>
<td><b> Documentation </b></td>
<td><b> Système supporté </b></td>
</tr>
</thead>

<tbody>
<tr>
<td>A. Apache 2</td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> Documentation extrêmement riche  </td>
<td>Tous</td>


</tr>
<tr>
<td>B. IIS </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> Moindre </td>
<td>Windows</td>


</tr>
<tr>
<td>C. NGINX</td>
<td> V </td>
<td> V (avec module) </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> Documentation riche  </td>
<td>Windows, Linux, MacOS</td>


</tbody>
</table>

# Choix, descriptif précis et justification de la solution

Comme solution nous avons choisis <b> Apache 2: </b>

* L'un des web serveurs le plus ancien et le plus utilisés au monde possédant un documentation très large.
* Gratuit et très facile à installer sur nos vps.
* Prends en charge de nombreux modules qui peuvent nous fournir tout ce dont on a besoin. 
* Facile à troubleshooter grâce à de nombreux scripts et logiciels libres qui peuvent analyser les logs.
* Excellente stabilité.

# Éléments de configuration

## Installer apache :

* Soit utiliser la commande  ```sudo apt install apache2```
* Ou alors récupérer une image docker ```FROM httpd:2.4```

## * Configuration d'apache : 

* apache2.conf : le fichier principal de configuration d'Apache2. Il contient des paramètres globaux d'Apache2.

* httpd.conf : historiquement le principal fichier de configuration d'Apache2, nommé d'après le démon httpd. Maintenant, le fichier n'existe plus. Dans 
  les anciennes versions d'Ubuntu, le fichier peut être présent mais vide, toutes les options de configurations ayant été déplacées dans les répertoires 
  référencés ci-dessous.

* conf-available : ce répertoire contient les fichiers de configuration disponibles. Tous les fichiers qui étaient auparavant dans /etc/apache2/conf.d 
  peuvent être déplacés dans /etc/apache2/conf-available.

* conf-enabled : conserve les liens symboliques dans /etc/apache2/conf-available. Quand un fichier de configuration est pointé, il sera activé au 
  prochain démarrage de apache2.

* envvars : fichier où les variables d'environnement d'Apache2 sont définies.

* mods-available : ce répertoire contient les fichiers de configuration qui permettent de charger les modules et de les paramétrer. Certains modules 
  peuvent ne pas avoir de fichier de configuration.

* mods-enabled : contient les liens symboliques (symlinks) vers les fichiers de /etc/apache2/mods-available. Lorsqu'un lien symbolique vers un module de 
  configuration est créé, il sera activé au prochain redémarrage d'Apache2.

* ports.conf : héberge les directives déterminant les ports TCP sur lesquels Apache2 est en écoute.

* sites-available : ce dossier contient des fichiers de configuration pour les serveurs virtuels d'Apache2. Les serveurs virtuels permettent de 
  configurer Apache2 pour plusieurs sites ayant différentes configurations.

* sites-enabled : comme mods-enabled, sites-enabled contient des liens symboliques vers le dossier /etc/apache2/sites-available. De la même manière que 
  lorsqu'un lien symbolique vers un fichier de configuration de sites-available est créé, le site ainsi configuré sera activé au prochain redémarrage 
  d'Apache2.

* magic : instructions pour déterminer le type MIME à partir des premiers octets d'un fichier.

Enfin, d'autres paramétrages peuvent être ajoutés en utilisant la directive Include et des caractères jokers peuvent être utilisés pour inclure de multiples fichiers de configuration. Ces directives peuvent être placées dans n'importe lequel de ces fichiers de configuration. Les changements effectués dans les fichiers de configuration principaux ne sont pris en compte qu'au (re-)démarrage d'Apache2.

## Etapes d'installation

 
## Commandes de lancement du serveur 👍 

* Redémarrage : ```sudo systemctl restart apache2``` 
* démarrage : ```sudo systemctl start apache2``` 
* Arrêt : ```sudo systemctl stop apache2``` 