# Analyse du service : 
<details>
<summary> Détail </summary>

## Besoins techniques

Le client a besoin que ses postes  puissent bénéficier d’un accès aux services internes et externes (résolution DNS). Des services qui seront gérés par notre équipe qualifiée pour la configuration du DNS, tout dois être sous contrôle de notre équipe. Le client souhaite de ne pas utiliser des services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. 

## Identification et comparaison des solutions possibles

* Utilisation de nos propres serveurs(VPS) disposant d'un paquet BIND.
* Utilisation de serveurs DNS publics(Comme Google Public DNS : 8.8.8.8).

## Descriptif des solutions possibles

* A. Serveurs personnels (VPS) BIND : Ne pas dépendre d'un fournisseur comme demander, pouvoir maintenir ses serveurs ex : en cas de problèmes directement y accéder, Confidentialité/Protection données : l'historique des résolutions de noms nous appartient et ne peut être vue ou utiliser par quiconque de l'extérieur, La vitesse : ma cache est local donc je peux ajouter les sites les plus demander de l'entreprise. 
* B. Les serveurs publics sont gratuit, mais nous n'avons pas confiance dans l'utilisation de nos données et la sécurité.



## Choix, descriptif précis et justification de la solution

Suite à l'analyse, nous préconisons la solution de notre VPS parce que nous somme maître du VPS, toutes ces ressources nous appartiennent pour configurer le DNS de l'entreprise. Ensuite mon VPS ne m'est pas limité que pour le DNS, je pourrais aussi l'utiliser pour tous les autres besoins de l'entreprise et de manière bien séparé. Enfin si l'entreprise évolue et bien nous avons la possibilité de faire améliorer les ressource du VPS.
Un VPS n'a pas qu'un seul utiliser il est fort polyvalent et offre une place pour la majorité des services de l'entreprise. De plus nous utiliserons Bind qui est l'un des services le plus utiliser pour la création de serveurs de noms de domaines avec des années utilisations dans le monde il fait partis des doyens du DNS ce qui nous offres un large choix de documentations.   


## Éléments de configuration
* Installation de docker
* Installation des paquets BIND.
* Création d'un conteneur docker qui seras le serveur DNS et qui répondras à toutes les demandes sur le port 53.
* Création des zones et enregistrement répondants aux besoins de l'entreprise.
* Sécuriser le serveur

## Schéma de l'entreprise : 

<img src="https://github.com/BentahriMerwane/Projet-Admin2/blob/main/Sh%C3%A9ma%20r%C3%A9seaux%20de%20l'entreprise%20(%20DNS%20).png">

</details>

#  État des configurations :
<details>
<summary> Détail </summary>

</details>

# Maintenance du service:
<details>
<summary> Détail </summary>

## Organisation des configurations : 
Toute les configs sont situés dans : /etc/bind/

## Modification du service : 

Il suffit d'aller modifier les fichiers de configurations et y rajouter, supprimer et modifier les sites renseignés  

## Mise à jour du service : 

## Troubleshooting :
 
Les logs se situe ici : /var/log/messages

## Erreurs fréquentes et solutions : 

N'ayant pas accès au VPS pour le moment, nous n'avons pas eu droit à des erreurs lors de l'implémentation. (section à rédigée quand le VPS sera de nouveau up)

</details>

# Sécurisation :
<details>
<summary> Détail </summary>

</details>

