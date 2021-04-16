# Besoins techniques

L'entreprise WoodyToys voudrait avoir accès à une adresse mail pour chacun de ses employés(nom.prenom@woodytoys.be), une pour la secrétaire(contact@woodytoys.be) et une redirigée vers les commerciaux(b2b@woodytoys.be). Cette adresse mail sera accessible à l'intérieur comme à l'extérieur du réseau de l'entreprise.
# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles

* Postfix : est un logiciel libre facile à configurer et assez sécuriser. Il est utilisé par 25% des serveurs mail publiques. Il supporte l'IPv6 dans sa dernière version.
* Exim : est un logiciel libre. Il essaie d'être général et flexible. Il peut être configurer à un haut niveau.
* Apache James : est un logiciel libre. Pour IMAP il faut avoir une version de JAVA après 1.5. La configuration se fait donc en Java. Il peut gérer une base de données en interne.

## Comparatif 

<table>
<thead>
<tr>
<td><b>Solution </b></td>
<td><b> SMTP </b></td>
<td><b> POP </b></td>
<td><b> IMAP </b></td>
<td><b> Supporte IPV6 </b></td>
<td><b> Plateforme </b></td>
<td><b> Documentation </b></td>
</tr>
</thead>

<tbody>
<tr>
<td> Postfix</td>
<td> V </td>
<td> via Dovecot </td>
<td>  via Dovecot </td>
<td> V </td>
<td> Linux/Mac </td>
<td> Documentation riche </td>


</tr>
<tr>
<td> Exim </td>
<td> V </td>
<td> via Dovecot </td>
<td> via Dovecot </td>
<td> V </td>
<td> multiplateforme </td>
<td> Moindre </td>


</tr>
<tr>
<td> Apache James </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> multiplateforme </td>
<td> Documentation riche  </td>

</tr>

</tbody>
</table>


# Choix, descriptif précis et justification de la solution

Comme solution nous avons choisis <b>Postfix : </b>
* Une documentation plus accessible
* Combiné à Dovecot il permet de faire du POP/IMAP
* Reconnue comme étant stable avec de nombreuses fonctionnalités
* Une sécurisation plus facile à implémenter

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
- [] La délégation est configurée au niveau de la zone parent
- [x] Création du SOA externe avec les dockerfile


