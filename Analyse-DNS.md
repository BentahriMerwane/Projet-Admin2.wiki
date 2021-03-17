# Besoins techniques

L'entreprise WoodyToys voudrait que ses postes puissent accéder au site web internes et à leurs sites web en lignes. Pour ce faire nous allons devoir mettre en place un serveur DNS qui ai autorité sur le domaine l1-3.ephec-ti.be, ainsi qu'une base de données qui serviras à  l'hébergement des sites web.

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles

* BIND9 : Bind9 est un logiciel libre et Opensource. Possède comme options le DNSSEC, prend en charge IPV6 et permet de limiter le taux de réponse (RLL) et enfin.
* Unbound : Unbound est un logiciel de résolution DNS gratuit et Open Source, Possède comme option le DNS-over-TLS, multiplateforme fonctionne aussi bien sur Windows que Linux et  ne peut être utilisé que comme serveur de noms récursif.
* PowerDNS: PowerDNS est un logiciel gratuit et OpenSource, Prend en charge IPv4 et IPv6, UDP / TCP, Peut répondre à la fois aux besoins petits et grands client et Grâce à l'utilisation de techniques de programmation intelligentes, PowerDNS offre des performances de résolution de domaine très élevées.
* Dnsmasq : Dnsmasq est un logiciel qui permet de faire du DNS et DHCP sur les petits réseaux, fournit un support IPv6 complet, Il est conçu pour être léger et avoir un faible encombrement et posséde DNSSEC.

## Comparatif 

<table>
<thead>
<tr>
<td><b>Solution </b></td>
<td><b>Avantage</b></td>
<td><b>Inconvénient</b></td>
</tr>
</thead>
<tbody>
<tr>
<td>A. Bind9</td>
<td> 
* Le plus utilisé dans le monde
* Documentation riche
* multiplateforme 
* Peut vérifier la source des requêtes
* Extensions de sécurité DNS (DNSSEC)
* Prend en charge IPV6
* Fonction de limitation du taux de réponse (RRL) : Cela réduit considérablement les effets du déni de service distribué DNS (DDoS) sur les ordinateurs clients.


 </td>
<td> </td>

</tr>
</tbody>
</table>





# Choix, descriptif précis et justification de la solution

# Éléments de configuration