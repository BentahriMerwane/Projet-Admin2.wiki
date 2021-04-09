# Besoins techniques

L'entreprise WoodyToys voudrait que ses postes puissent accéder au site web internes et à leurs sites web en lignes. Pour ce faire nous allons devoir mettre en place un serveur DNS externe (SOA) qui ai autorité sur  le sous-domaine de wtl1-3 du domaine ephec-ti.be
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

Comme solution nous avons choisis <b>BIND9 : </b>
* Le plus utilisé au monde avec une documentation très large
* Gratuit et fournis avec notre matériel
* Propose  à  la  fois  d’être  un résolveur DNS OU un SOA
* Reconnue comme étant stable avec des nombreuses fonctionnalités
* Notre équipe à une bonne base de connaissance face à ce logiciel et ses fonctionnalités.

# Éléments de configuration

- [x] Création d'un réseau externe pour le DNS Public.
- [x] Configuration des fichiers nécessaire au SOA EXTERNE : 
- [x] Création et configuration des fichiers de bases (named.conf, named.conf.option, named.conf.local)
- [X] Création du fichier de zone pour le domaine tl1-3.ephec-ti.be. .
- [X] les enregistrements sont tous présents.
- [x] NS joignable au port 53 (TCP/UDP).
- [X] NS répond aux requêtes DNS de la zone. 
- [X] NS ne réponds pas à d'autre zones.
- [X] Les RR fonctionnent.
- [X] La délégation est configurée au niveau de la zone parent
- [x] Création du SOA externe avec les dockerfile


