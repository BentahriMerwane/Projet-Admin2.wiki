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
<td><b>Prix </b></td>
<td><b>Processeur</b></td>
<td><b>Mémoire</b></td>
<td><b>Stockage</b></td>
<td><b>Bande passante publique</b></td>
</tr>
</thead>
<tbody>
<tr>
<td>A. VPS</td>
<td> - </td>
<td>1 vCore </td>
<td>2 Go </td>
<td>20 Go SSD SATA</td>
<td>100 Mbit/s</td>
</tr>
</tbody>
</table>





# Choix, descriptif précis et justification de la solution

# Éléments de configuration