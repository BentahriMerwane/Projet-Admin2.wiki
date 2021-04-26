# Besoins techniques

L'entreprise WoodyToys voudrait avoir accès à une adresse mail pour chacun de ses employés(nom.prenom@woodytoys.be), une pour la secrétaire(contact@woodytoys.be) et une redirigée vers les commerciaux(b2b@woodytoys.be). Cette adresse mail sera accessible à l'intérieur comme à l'extérieur du réseau de l'entreprise.<br>
Il faut donc : 
 * un server SMTP
 * du POP ou du IMAP
 * configurer le SOA externe pour l'envoi de mail

# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles

* Postfix : est un logiciel libre facile à configurer et assez sécuriser. Il est utilisé par 25% des serveurs mail publiques. Il supporte l'IPv6 dans sa dernière version.
* Exim : est un logiciel libre. Il essaie d'être général et flexible. Il peut être configurer à un haut niveau. Sa sécurité est moins importante que pour postfix.
* Apache James : est un logiciel libre. Pour IMAP il faut avoir une version de JAVA après 1.5. La configuration se fait donc en Java. Il peut gérer une base de données en interne.
* Dovecot : logiciel libre souvent utilisé en combinaison avec Postfix. Son but premier est de stocker les mail.
* Courier-IMAP : logiciel libre souvent utiliser avec Postfix ou Exim.
* Cyrus : logiciel libre qui a été créer dans un but de fiabilité. Il est tout fois assez peu utilisé et est difficile à appréhender car il a une structure pas standard. Il est plus couteux en ressources système que dovecot.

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
<td><b> Sécurité (SSL) </b></td>
</tr>
</thead>

<tbody>
<tr>
<td> Postfix</td>
<td> V </td>
<td> X </td>
<td> X </td>
<td> V </td>
<td> Linux/Mac </td>
<td> Documentation riche </td>
<td> V </td>
</tr>

<tr>
<td> Exim </td>
<td> V </td>
<td> X </td>
<td> X </td>
<td> V </td>
<td> multiplateforme </td>
<td> Moindre </td>
<td> V </td>
</tr>

<tr>
<td> Apache James </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> multiplateforme </td>
<td> Documentation riche  </td>
<td> V </td>
</tr>

<tr>
<td> Dovecot </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> Linux/Mac </td>
<td> Documentation riche  </td>
<td> V </td>
</tr>

<tr>
<td> Courier-IMAP </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> Linux/Mac </td>
<td> Documentation légère </td>
<td> V </td>
</tr>

<tr>
<td> Cyrus </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> V </td>
<td> Linux/Mac </td>
<td> Peu conseiller car ne respecte pas les standards </td>
<td> V </td>
</tr>

</tbody>
</table>


# Choix, descriptif précis et justification de la solution

Comme solution nous avons choisis <b>Postfix : </b>
* Une documentation plus accessible
* Combiné à Dovecot ou courier-imap il permet de faire du POP/IMAP
* Reconnue comme étant stable avec de nombreuses fonctionnalités
* Une sécurisation plus facile à implémenter

# Éléments de configuration

- [ ] Installer Postfix pour l'envoi de mail
- [ ] Installer Dovecot pour la réception des mails (POP / IMAP)
- [ ] Configurer le serveur
- [ ] Créer les mails pour chaque employés
- [ ] Créer le mail de contacte


