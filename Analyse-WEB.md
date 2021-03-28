# Besoins techniques

L'entreprise WoodyToys voudrait un outil de gestion de stock, d'organisation de la production et de point de vente, géré par l'outil ERP Web. Le service WEB contient 3 sites web, un portail web public qui présente les articles (www.woodytoys.be), un site web de vente en ligne réservé aux revendeurs (b2b.woodytoys.be) et le site de l'ERP. Le site en vitrine sera un site statique (HTML/CSS) et les deux autres points de ventes seront implémenté en dynamique (PHP/ MySQL). Basé de données nécessaires. 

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

Pour commencer: * Installer apache " ```sudo apt install apache2```

