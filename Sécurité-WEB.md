# Sécurisation

## identification des risques

L'entreprise WoodyToys dispose de plusieurs sites web : 
* Un site de vente en ligne réservé aux revendeurs (b2b.woodytoys.be).
* Un portail Web public présentant ses produits (www.woodytoys.be) . 
* Un site uniquement sur le réseau interne de 'entreprise permettant de gérer la gestion des contacts clients, des commandes, des stocks et l’organisation de la production.

Deux  sites seront dans la DMZ et donc accessibles via internet et un sur le réseau interne de l'entreprise. Une base de données devras donc être accessible à partir du réseau interne vers le site de vente externe B2B.

### * **une attaque DDoS** : 
attaque DDoS consiste à envoyer de multiples requêtes à la ressource Web attaquée dans le but d'entraver la capacité du site Internet à gérer les requêtes et bloquer son fonctionnement. Ce qui est terrible pour un site d'entreprise ou un site de vente qui à son activité bloquée.

![Exemple attaque DDos](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.jeuxvideo-live.com%2Fnews-img%2F001-1424116822.jpg&f=1&nofb=1)

Solution : 

1. Pour notre part, nous avons une couverture [ANTI-DDos](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer.

2. Réduction de la surface d'attaque

> L'une des premières techniques d'atténuation des attaques DDoS est de minimiser la surface d'attaque pouvant être ciblée, limitant ainsi les options pour les attaquants et vous permettant de créer des protections dans un seul emplacement. Nous voulons nous assurer que nous n'exposons pas notre application ou nos ressources aux ports, protocoles ou applications où aucune communication n'est attendue. 

3. Déployer des pare-feux pour des attaques d'application sophistiquées

> Une bonne pratique est d’utiliser un pare-feu d'application web (WAF) contre des attaques telles qu'une injection SQL ou une falsification de requête inter site, qui tentent d’exploiter une vulnérabilité dans votre application même

4.Continuez à surveiller les niveaux de trafic

> Le meilleur moyen de détecter rapidement une attaque DDoS est de surveiller activement les niveaux de trafic et de rester à l’affût de toute augmentation inhabituelle du trafic.

### * **Défacement de site web** ;

 Remplacer le contenu initial d’une page web par un message relayant l’idéologie. Ce type d’attaque vise plus à rendre un contenu indisponible plutôt qu’à le remplacer.

Solution : 

1. Rechercher une chaîne de caractère :

> Cette solution est la plus simple à comprendre et mettre en œuvre. À chaque contrôle d’un site web, vous profitez de la connexion pour vérifier dans la réponse du serveur la présence d’une chaîne de caractères qui vous semble unique ou représentative de votre contenu.

2. Surveiller le poids de la page : 

> Il est question de vérifier l’évolution du poids de la page à surveiller dans le temps pour détecter une variation soudaine de ce poids.

3. Comparer des copies d’écran de la page :

> Elle consiste à prendre à intervalles réguliers une copie d’écran d’un site et de comparer la dernière prise avec la précédente.

### * **Vol d'informations** ;

un site permettant de sauver les données utilisateurs est fort convoité par des personnes mal attentionné.*

Solution :

> 1. Octroyer des droits d’accès différents
> 2. Durcir la protection des informations
> 3. Mettre en œuvre une gestion des droits d’information
> 4. Enregistrer toute modification
> 5. Identifier et classer les données sensibles
> 6.  Comprendre la diversité des menaces ciblant les données


### * **Intrusion sur le serveur web**: 
Une   intrusion   web   désigne un accès non  autorisé à un serveur web.Les objectifs d’une intrusion web peuvent être multiples.En général,il  s’agit d’y pérenniser un    accès    discret    à    des    fins malveillantes.    (e.g:    fuites    de données, utilisation   du   serveur comme    vecteur    d’attaque, demande de rançon, défaçage...).

SOLUTION :

> * Surveiller les systèmes de fichiers pour détecter de nouveaux fichiers suspects
> * Maîtrisez le réseau pour identifier adresses IP malveillantes qui serait responsable d'activités inhabituelles telles que des attaques par force brute ou, s'il est détecté qu'il y a trop de trafic à des moments non conventionnels
> * Surveillez les connexions, ainsi que les tentatives de connexion. N'oubliez pas que si nous remarquons de nombreuses tentatives de connexion à des moments où il ne devrait pas y avoir de nouvelles, il peut s'agir d'une tentative d'intrusion.
> *  Contrôlez quels fichiers sensibles ont subi un type de modification irrégulière.
> *  Vérifiez la présence de processus dans le système susceptible d'affecter les performances, la sécurité ou l'intégrité du serveur Web lui-même.


LES CONTRES-MESURES GÉNÉRALE :

- Mettre à jour le logiciel régulièrement
- Installez un pare-feu fort
- Utilisez des systèmes de détection d'intrusion pour identifier et même arrêter tout type d'activité illégale.
- Chaque site auras un certificat SSL pour l'établissement d'une liaison cryptée.



