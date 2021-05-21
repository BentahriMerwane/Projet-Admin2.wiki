# Sécurisation

L'entreprise WoodyToys dispose de plusieurs sites web : 
* Un site de vente en ligne réservé aux revendeurs B2B.
* Un portail Web public présentant ses produits WWW . 
* Un site uniquement sur le réseau interne de 'entreprise permettant de gérer la gestion des contacts clients, des commandes, des stocks et l’organisation de la production.

Deux  sites seront dans la DMZ et donc accessibles via internet et un sur le réseau interne de l'entreprise. Une base de données devras donc être accessible à partir du réseau interne vers le site de vente externe B2B.

## identification des risques



### * **Une attaque DDoS** : 

Une attaque DDoS consiste à envoyer de multiples requêtes à la ressource Web attaquée dans le but d'entraver la capacité du site Internet à gérer les requêtes et bloquer son fonctionnement. Cela serais catastrophique pour notre site de vente B2B qui bloquerais l'activité de ventes en ligne de l'entreprise.

Solution : 

1. Pour notre part, nous avons une couverture [anti-DDos](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer. 

2. Déployer des pare-feux pour des attaques d'application sophistiquées

Nous avons mis en place en pare-feu entre l'interne et la zone DMZ dans laquelle se trouve nos serveurs Web, Ce pare-feu auras une option spécifiquement pour protéger les applications Web. Un pare-feu applicatif Web (WAF) . Un WAF permettras de filtrer, surveiller et bloquer tout trafics HTTP/S  malveillant circulant vers l’application Web, et empêche toute donnée non autorisée de quitter l’application.

### * **Vol et modification d'informations** ;

Nous avons une base de données qui sauvegarde les articles à vendre , une personne pourrait venir et modifier les prix des articles.

Solution :

> 1. Octroyer des droits d’accès différents
> 2. Durcir la protection des informations
> 3. Mettre en œuvre une gestion des droits d’information
> 4. Enregistrer toute modification
> 5. Identifier et classer les données sensibles
> 6.  Comprendre la diversité des menaces ciblant les données

### * **La communication entre le client et serveur** ;

La consultation de pages sur nos sites web est un moment ou les informations échangée peuvent être espionnées (confidentialité) ou modifiées (intégrité).

Solution : 

* Pour les données échangées entre le navigateur de l’internaute et les sites web, nous utiliserons un certificat **SSL/TLS** . 

## LES CONTRES-MESURES GÉNÉRALE :

- Mettre à jour le logiciel régulièrement
- Effectuer des sauvegardes
- Chaque site auras un certificat SSL/TLS pour l'établissement d'une liaison cryptée.


# Mise en place de la sécurité sur le VPS

## Configuration serveur WEB

Il est toujours préférable de donner le moins d’informations possibles sur son système à de potentiels attaquants. Or, par défaut, Apache renvoie des entêtes HTTP contenant le nom et la version du serveur web ainsi que le nom du système d’exploitation : autant d’informations qui peuvent intéresser une personne mal intentionnée 

Pour éviter cela nous avons configuré des directives pour la protection d'informations dans le fichier** /etc/apache2/conf-available/security.conf**.
Voici les lignes permettant de cacher le nom et la version du serveur web dans les requêtes HTTP.

* **ServerTokens Prod**
* **ServerSignature Off**









