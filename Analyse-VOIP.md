# Besoins techniques


# Identification et comparaison des solutions possibles
## Descriptif des solutions possibles
* Asterisk : C'est un autocommutateur téléphonique privé (**PABX**) libre et propriétaire (publié sous double licence GPLv2 ou commerciale6) pour systèmes GNU/Linux. Il permet la messagerie vocale, les files d'attente, les agents d'appels, les musiques d'attente et les mises en garde d'appels, la distribution des appels. Il est possible également d'ajouter l'utilisation des conférences par le biais de l'installation de modules supplémentaires.

* Elastix : C'est un logiciel d'autocommutateur téléphonique privé (PBX) ou IPBX, basé sur le logiciel libre Asterisk basé sur le logiciel 3CX (en).
Il propose une solution globale comprenant une distribution Debian, le logiciel IPBX 3CX et une interface web de gestion.

* Mumble : C'est un logiciel libre de voix sur IP (VoIP), dont le principal usage est la communication. Mumble fonctionne sur Windows, Mac OS X, GNU/Linux, iOS et Android. Le serveur mumble peut potentiellement fonctionner sur tout système précédemment cité.

## Comparatif

<table>
<thead>
<tr>
<td><b>Solution </b></td>
<td><b>License</b></td>
<td><b>Protocol</b></td>
<td><b> Chiffrement </b></td>
<td><b> Taille </b></td>
<td><b> Documentation </b></td>
<td><b> Système supporté </b></td>
</tr>
</thead>

<tbody>
<tr>
<td>A. Asterisk PBX</td>
<td> Libre et propriétaire sous GPLv2 </td>
<td> SIP, H.323, IAX, MGCP, XMPP, google talk </td>
<td> TLS, SRTP </td>
<td> La capacité dépend du design du serveur. (augmentable avec rajout de serveurs) </td>
<td> Documentation extrêmement riche  </td>
<td>Linux, BSD, macOs, Solaris</td>


</tr>
<tr>
<td>B. Elastix </td>
<td> GPL (libre jusqu'à 2016, payant aujourd'hui </td>
<td> Sip, IAX, H.323, XMPP </td>
<td> TLS, SRTP </td>
<td> La capacité dépend du design du serveur. (augmentable avec rajout de serveurs) </td>
<td> Moyenne </td>
<td>Linux</td>


</tr>
<tr>
<td>C. Mumble</td>
<td> Logiciel libre </td>
<td> CELT, Speex, Opus </td>
<td> TLS</td>
<td> De particulier à petites et moyennes entreprises. (25-5000 utilisateurs) </td>
<td> Documentation riche  </td>
<td>Windows, Linux, MacOS, BSD</td>


</tbody>
</table>

# Choix, descriptif précis et justification de la solution 

# Éléments de configuration