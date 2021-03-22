# Besoins techniques


# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles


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

<td>
* Structure lourde donc pas possible sur machine avec peu de ressources
</td>

</tr>
<tr>
<td>B.Unbound </td>

<td>* DNS-over-TLS qui permet aux clients de crypter leur communication. De plus, il prend en charge diverses normes modernes qui limitent la quantité de données échangées avec des serveurs faisant autorité. * Multiplateforme * un logiciel libre et open source *  la mise en cache et la résolution d'hôtes sur votre propre réseau local.  </td>

<td> * Moins de documentations </td>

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

Comme solution nous avons choisis <b> : </b>


# Éléments de configuration