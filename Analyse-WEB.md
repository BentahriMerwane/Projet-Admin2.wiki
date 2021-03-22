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
<td><b>Avantage</b></td>
<td><b>Inconvénient</b></td>
</tr>
</thead>

<tbody>
<tr>
<td>A. Apache2</td>
<td> 
* L'un des plus ancien encore largement utilisé aujourd'hui.
* Documentation très importante. 
* Gratuit et libre. 
* Fonctionne très bien sous Unix.
* Prends en charge de nombreux modules.
* possibilités de configurations exceptionnelle grâce à une hiérarchie de fichiers pouvant être gérée indépendamment. 

<td>
* Sa prise en charge de nombreux module augmente grandement les risques de failles de sécurité ou les bugs.
</td>

</tr>
<tr>
<td>B. IIS</td>

<td>
* Permet d'héberger des sites web dynamiques développés en ASP/ASP.NET .
*Serveur très flexible et facile à manager  
</td>

<td> 
* Logiciel propriétaire de Windows 
* Fonctionne principalement sous Windows 
* programation en C ++
</td>

</tr>
<tr>
<td>C. NGINX</td>
<td>
* Gratuit et libre.
* Fonctionne très bien sous Unix.
* Documentation riche.
* Fonctionne ne asynchrone. 
* Très modulaire : un noyau minimal et de nombreux modules, venant compléter les fonctions de base.
</td>
<td>* Ne supporte pas les bibliothèques dynamiques partagées. </td>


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