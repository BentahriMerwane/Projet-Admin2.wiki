# Besoins techniques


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
<td><b>Serveur autoritaire</b></td>
<td><b> Serveur Récursif</b></td>
<td><b> Sécurité </b></td>
<td><b> Supporte IPV6 </b></td>
<td><b> Plateforme </b></td>
<td><b> Documentation </b></td>
</tr>
</thead>

<tbody>
<tr>
<td>A. Bind9</td>
<td> V </td>
<td> V </td>
<td>  DNSSEC</td>
<td> V</td>
<td> multiplateforme </td>
<td> Documentation riche </td>


</tr>
<tr>
<td>B.Unbound </td>
<td> Partiel </td>
<td>V </td>
<td>Validation DNSSEC</td>
<td>V </td>
<td> multiplateforme </td>
<td> Moindre </td>


</tr>
<tr>
<td>C.PowerDNS</td>
<td> V </td>
<td> V </td>
<td> Extensions de sécurité DNS (DNSSEC) </td>
<td> V </td>
<td> LINUX</td>
<td> Documentation riche  </td>

</tr>
<tr>
<td>D.Dnsmasq </td>
<td>  	Partiel </td>
<td> V </td>
<td> DNSSEC depuis V2.69 </td>
<td> V </td>
<td> LINUX</td>
<td> documentation moindre </td>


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