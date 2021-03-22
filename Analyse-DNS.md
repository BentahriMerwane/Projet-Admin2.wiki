# Besoins techniques

L'entreprise WoodyToys voudrait que ses postes puissent accéder au site web internes et à leurs sites web en lignes. Pour ce faire nous allons devoir mettre en place un serveur DNS qui ai autorité sur le domaine l1-3.ephec-ti.be.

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
<td> Extensions de sécurité DNS (DNSSEC) </td>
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
<td>* logiciel gratuit et OpenSource * Prend en charge IPv4 et IPv6, UDP / TCP *  Grâce à l'utilisation de techniques de programmation intelligentes, PowerDNS offre des performances de résolution de domaine très élevées. *  Sécurité : les fonctionnalités de la bibliothèque ont été utilisées pour atténuer les risques de dépassement de mémoire tampon </td>
<td> - </td>

</tr>
<tr>
<td>D.Dnsmasq </td>
<td>* fournit un support IPv6 complet * Il est conçu pour être léger et avoir un faible encombrement * Peut aussi faire du DHCP *  Parfait pour petit réseau  </td>
<td>Ne peut être utilisé que comme résolveur</td>
</tr>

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
* Création de conteneur Docker, un conteneur par services. Ici une image Bind qui prend le UDP et TCP au port 53.
* Installation de bind dans le conteneur via son image.
* Créations de zones. 
* une délégation de nos configurations à la zone parent. 