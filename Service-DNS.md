# Analyse du service : 
<details>
<summary> Détail </summary>

## Besoins techniques

Le client a besoin que ses postes  puissent bénéficier d’un accès aux services internes et(résolveur DNS) et SOA externe. Des services qui seront gérés par notre équipe qualifiée pour la configuration du DNS, tout dois être sous contrôle de notre équipe. Le client souhaite de ne pas utiliser des services de résolution de noms ni du fournisseur d’accès, ni d’autres fournisseurs extérieurs. 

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
```
/
|
--etc
    |
    --bind
         |
         --named.conf
         --named.conf.local
         --named.conf.options
         --db.wtl1-3.ephec-ti.be
         --db.135.125.101
```

## Modification du service : 

Il suffit d'aller modifier les fichiers de configurations et y rajouter, supprimer et modifier les sites renseignés  

## Mise à jour du service : 

* Pour mettre a jour bind, vous devez arrêter le service bind : `service named stop`
* Ensuite, vous devez vérifier si il exister une nouvelle version de bind : `apt-get update bind9`  (compare les versions et télécharge si nouvelle)
* Pour activer la mises à jour, il faut utiliser : `apt-get upgrade` 
* Puis redemarrer le services : `service named start`

## Troubleshooting :
 
Les logs se situe ici : /var/log/messages

## Erreurs fréquentes et solutions : 

N'ayant pas accès au VPS pour le moment, nous n'avons pas eu droit à des erreurs lors de l'implémentation. (section à rédigée quand le VPS sera de nouveau up)

</details>

# Sécurisation :
<details>
<summary> Détail </summary>

## Problèmes de sécurités relevés et leur solution

* ### Les données envoyées ne sont pas cryptées

Les réponses aux requêtes ne sont pas cryptées et donc envoyées en claire sur le réseau. 
Pour résoudre ce problème il nous faut implémenter DNSSEC.

* ### Requêtes Clients ouvertes à tous

Ce qui veut dire que n'importe qui peut faire une requête à notre serveur. On va donc restreindre les requêtes aux utilisateurs connecté au réseau de l'entreprise. 

Pour éviter le problème on rajoute des restrictions sur les requêtes reçues grâce à la commande ci-dessous dans le fichier **named.conf.options**.
```
acl "interne" { 192.168.0.0/24; };
allow-query { interne; };
```
Ce qui permet de bloquer le requête émise par les IP venant d'un autre réseau que l'entreprise.


* ### Le transfert de zone

On ne dispose que d'un serveur DNS, il est donc important empêcher le transfert des fichiers de zones car seul notre serveur peut y avoir accès.

Pour régler ce problème il suffit de rajouter la commande `allow-transfer { none; };` dans le fichier **named.conf.options**. Cette commande n'authorise pas le transfert des fichiers de zone.


* ### La version de Bind visible

La version de Bind sur le serveur est visible ce qui peut être un problème entre la découverte d'une vulnérabilité et la mise à jour du serveur.

Pour régler ce problème on ajoute `version "Unknown";` dans le fichier **named.conf.options** ce qui camouflera la version de Bind installée sur le serveur.

</details>

