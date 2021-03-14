# Analyse du service : 
<details>
<summary> Détail </summary>

## Besoins techniques

Le client a besoin que ses postes  puissent bénéficier d’un accès aux services internes et externes (résolution DNS). Des services qui seront gérés par notre équipe qualifiée pour la configuration du DNS, tout dois être sous contrôle de notre équipe. Le client souhaite de ne pas utiliser des services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. 

## Identification et comparaison des solutions possibles

* Utilisation de nos propres serveurs(VPS) disposant d'un paquet BIND.
* Utilisation de serveurs DNS publics.

## Descriptif des solutions possibles

* A. Serveurs personnels (VPS) BIND : Ne pas dépendre d'un fournisseur comme demander, pouvoir maintenir ses serveurs ex : en cas de problèmes directement y accéder, Confidentialité/Protection données : l'historique des résolutions de noms nous appartient et ne peut être vue ou utiliser par quiconque de l'extérieur, La vitesse : ma cache est local donc je peux ajouter les sites les plus demander de l'entreprise. 
* B. Les serveurs publics sont gratuit, mais nous n'avons pas confiance dans l'utilisation de nos données et la sécurité.

## Comparatif (non finalisé)

<table>
<tr>
<td><b>Solution </b></td>
<td><b>Prix </b></td>
<td><b>Processeur</b></td>
<td><b>Mémoire</b></td>
<td><b>Stockage</b></td>
<td><b>Bande passante publique</b></td>
</tr>
<tr>
<td>A. VPS</td>
<td> - </td>
<td>1 vCore </td>
<td>2 Go </td>
<td>20 Go SSD SATA</td>
<td>100 Mbit/s</td>
</tr>
</table>

## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution de notre VPS parce que nous somme maître du VPS, toutes ces ressources nous appartiennent pour configurer le DNS de l'entreprise. Ensuite mon VPS ne m'est pas limité que pour le DNS, je pourrais aussi l'utiliser pour tous les autres besoins de l'entreprise et de manière bien séparé. Enfin si l'entreprise évolue et bien nous avons la possibilité de faire améliorer les ressource du VPS.
Un VPS n'a pas qu'un seul utiliser il est fort polyvalent et offre une place pour la majorité des services de l'entreprise. De plus nous utiliserons Bind qui est l'un des services le plus utiliser pour la création de serveurs de noms de domaines avec des années utilisations dans le monde il fait partis des doyens du DNS ce qui nous offres un large choix de documentations.   


## Éléments de configuration
*Installation de docker
*Installation des paquets BIND.
*Création d'un conteneur docker qui seras le serveur DNS et qui répondras à toutes les demandes sur le port 53.
*Création des zones et enregistrement répondants aux besoins de l'entreprise.
*Sécuriser le serveur

## Shéma de l'entreprise : 
[https://lucid.app/lucidchart/4962a5ac-5b30-4428-a0ee-08029f194d84/edit?shared=true&page=PBkiUup~0qcc#](https://lucid.app/lucidchart/4962a5ac-5b30-4428-a0ee-08029f194d84/edit?shared=true&page=PBkiUup~0qcc#)

</details>

# État des configurations :
<details>
<summary> Détail </summary>

</details>

# Documentation :
<details>
<summary> Détail </summary>

</details>

# Sécurisation :
<details>
<summary> Détail </summary>

</details>

