# Configuration VOIP

## Installation pour notre serveur VOIP :
## Fichier de configuration :

La configuration de notre serveur VOIP est divisé en 6 fichiers:

1. [sip.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/sip.conf):

Ce fichier contiendra les options générales de votre configuration comme la langue,les informations réseaux (adresse, port, ..),les options pour gérer le NAT.

2. [users.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/users.conf):

Ce fichier contient la Configuration des utilisateurs,crée via un template ou non.

3. [extensions.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/extensions.conf)

Ce fichier que l’on appelle aussi le dialplan (plan d’appel) décrit l’action ou la suite d’actions qui se passent lorsque l’on essaie de joindre un numéro (une extension).

4. [voicemail.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/voicemail.conf)

Ce fichier contient les Configurations des messageries des utilisateurs.

5. [rtp.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/rtp.conf)

Ce fichier contrôle les ports RTP (Real-time Transport Protocol) qu'Asterisk utilise pour générer et recevoir le trafic RTP.
 
6. [features.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/VOIP/features.conf)

Ce fichier contient différentes fonctionnalités dans notre cas nous l'utilisons pour le transfert appels


## DIALPLAN

### Plan adressage

<table border="1">
<thead>
<tr>
<th>Département</th>
<th>Type de machine</th>
<th>Numéro SIP</th>
</tr>
</thead>
<tbody>

<tr>
<td>HANGAR ouvrier</td>
<td>FIXE</td>
<td>500</td>
</tr>
<tr>
<td>COMMERCIAUX</td>
<td>smartphone</td>
<td>400</td>
</tr>
<tr>
<td>Les Comptables</td>
<td>FIXE</td>
<td>300</td>
<tr>
<tr>
<td>COMPTABLE 2</td>
<td>FIXE</td>
<td>302</td>
<tr>
<td>COMPTABLE 1</td>
<td>FIXE</td>
<td>301</td>
</tr>

<tr>
<td>Directeur</td>
<td>FIXE</td>
<td>110</td>
</tr>
<tr>
<tr>
<td>Secrétaire</td>
<td>PC-SOFTFONE</td>
<td>120</td>
</tr>
<tr>
<td>Boîte-Vocale</td>
<td>-</td>
<td>centaine  + 99</td>
</tr>



</tbody>

</table>









