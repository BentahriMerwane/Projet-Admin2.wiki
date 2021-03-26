# Sécurisation

## identification des risques

Les attaques à l'encontre des applications web sont toujours nuisibles, car elles donnent une mauvaise image de l'entreprise. Les conséquences d'une attaque réussie peuvent notamment être une des suivantes :

### * **une attaque DDoS** : 
attaque DDoS consiste à envoyer de multiples requêtes à la ressource Web attaquée dans le but d'entraver la capacité du site Internet à gérer les requêtes et bloquer son fonctionnement. Ce qui est terrible pour un site d'entreprise ou un site de vente qui à son activité bloquée.

![Exemple attaque DDos](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.jeuxvideo-live.com%2Fnews-img%2F001-1424116822.jpg&f=1&nofb=1)

**Solution : **Pour notre part nous avons une couverture [ANTI-DDos](https://www.ovh.com/fr/anti-ddos/gestion-attaque-ddos.xml) déjà préparer.

1. Le serveur est opérationnel : 
Les services sont accessibles depuis Internet. Le trafic transite par le backbone de notre réseau, arrive dans nos datacenters, puis est traité par le serveur qui renvoie les réponses vers le Web. 

2. Début de l'attaque DDoS
L'attaque est lancée depuis un ou plusieurs sites Internet et arrive dans notre backbone. Grâce à notre capacité excédentaire en bande passante, elle ne sature aucun lien. L'attaque atteint alors le serveur, qui commence à la traiter. En même temps, l'analyse du trafic détecte qu'un DDoS est en cours et déclenche la mitigation.

3. Mitigation de l'attaque grâce au VAC
La mitigation intervient en quelques secondes. Le trafic entrant sur le serveur est aspiré par notre solution VAC. Ces équipements ont une capacité totale de 4 Tbit/s. L’attaque est alors bloquée sans limite de taille ou de durée et quelle que soit sa nature. Le trafic légitime n’est pas bloqué et arrive sur le serveur. Ce processus est également appelé automitigation et est totalement géré par OVH.

4. Fin de l'attaque DDoS
Une attaque DDoS est onéreuse à lancer, surtout si elle se révèle inefficace. Au bout d’un certain temps, elle finit donc par s’interrompre. Notre solution anti-DDoS se désactive d’elle-même par la suite tout en restant prête à parer toute nouvelle attaque.

Et tous cela sans impact sur votre activité 


### * **Défacement de site web** ;
 Remplacer le contenu initial d’une page web par un message relayant l’idéologie. Ce type d’attaque vise plus à rendre un contenu indisponible plutôt qu’à le remplacer.

**Solution : **
1. Rechercher une chaîne de caractère,Cette solution est la plus simple à comprendre et mettre en œuvre. À chaque contrôle d’un site web, vous profitez de la connexion pour vérifier dans la réponse du serveur la présence d’une chaîne de caractères qui vous semble unique ou représentative de votre contenu.

2. Surveiller le poids de la page, Il est question de vérifier l’évolution du poids de la page à surveiller dans le temps pour détecter une variation soudaine de ce poids.

3. Comparer des copies d’écran de la page, Elle consiste à prendre à intervalles réguliers une copie d’écran d’un site et de comparer la dernière prise avec la précédente.

### * **Vol d'informations** ;

un site permettant de sauver les données utilisateurs est fort convoité par des personnes mal attentionné.*

**Solution : **

1. Octroyer des droits d’accès différents
2. Durcir la protection des informations
3. Mettre en œuvre une gestion des droits d’information
4. Enregistrer toute modification
5. Identifier et classer les données sensibles
6.  Comprendre la diversité des menaces ciblant les données


### * **Intrusion sur le serveur web**: 
Une   intrusion   web   désigne un accès non  autorisé à un serveur web.Les objectifs d’une intrusion web peuvent être multiples.En général,il  s’agit d’y pérenniser un    accès    discret    à    des    fins malveillantes.    (e.g:    fuites    de données, utilisation   du   serveur comme    vecteur    d’attaque, demande de rançon, défaçage...).

**SOLUTION :**

* Surveiller les systèmes de fichiers pour détecter de nouveaux fichiers suspects
* Maîtrisez le réseau pour identifier adresses IP malveillantes qui serait responsable d'activités inhabituelles telles que des attaques par force brute ou, s'il est détecté qu'il y a trop de trafic à des moments non conventionnels
* Surveillez les connexions, ainsi que les tentatives de connexion. N'oubliez pas que si nous remarquons de nombreuses tentatives de connexion à des moments où il ne devrait pas y avoir de nouvelles, il peut s'agir d'une tentative d'intrusion.
*  Contrôlez quels fichiers sensibles ont subi un type de modification irrégulière.
*  Vérifiez la présence de processus dans le système susceptible d'affecter les performances, la sécurité ou l'intégrité du serveur Web lui-même.


## Les contre-mesures

* Installation minimale et mot de passe sécurisé
* Installer les mises à jour critiques
*Protégez les attaques DDOS et durcissement
* Activer la journalisation  (Log)
*Sécurisation  avec des certificats SSL/TLS


