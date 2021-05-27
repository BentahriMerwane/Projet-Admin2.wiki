# Sécurisation 



## Identifications des risques 
### Site Web (ERP)

* Injection SQL : Fait d'injecter des instructions SQL dans le code de la base de données pour pouvoir soit falsifier des identités ou soit divulguer des informations confidentiel de la base de données.

* Le cross-site scripting (abrégé XSS) : c'est un type de faille de sécurité des sites web permettant d'injecter du contenu dans une page, provoquant ainsi des actions sur les navigateurs web visitant la page. Les possibilités des XSS sont très larges puisque l'attaquant peut utiliser tous les langages pris en charge par le navigateur (JavaScript, Java...) et de nouvelles possibilités sont régulièrement découvertes notamment avec l'arrivée de nouvelles technologies comme HTML5. Il est par exemple possible de rediriger vers un autre site pour de l'hameçonnage ou encore de voler la session en récupérant les cookies. 

* CyberSquattage : Le cybersquattage consiste à enregistrer, vendre ou utiliser un nom de domaine dans le but de profiter de la bonne volonté de la marque de quelqu'un d'autre. Il fait généralement référence à la pratique consistant à acheter des noms de domaine qui utilisent les noms d' entreprises existantes dans le but de vendre les noms dans un but lucratif à ces entreprises.

### DNS interne 

* DDos (Une attaque DDoS vise à rendre un serveur, un service ou une infrastructure indisponible. L'attaque peut prendre différentes formes : une saturation de la bande passante du serveur pour le rendre injoignable, un épuisement des ressources système de la machine, l'empêchant ainsi de répondre au trafic légitime.)

* cache poisoning : l’empoisonnement du cache DNS désigne le fait d’entrer de fausses informations dans le cache DNS afin que les requêtes DNS renvoient une réponse incorrecte et que les utilisateurs soient dirigés vers de mauvais sites web. L’empoisonnement du cache DNS est également appelé « usurpation de DNS » (DNS spoofing). Les adresses IP sont les « numéros de salles » d’Internet qui permettent au trafic web d’arriver au bon endroit. Les caches du résolveur DNS sont « l’annuaire du campus  » et, lorsqu’ils stockent des informations erronées, le trafic est envoyé au mauvais endroit jusqu’à ce que les informations mises en cache soient corrigées. (Il est important de noter que cela ne déconnecte pas les sites web réels de leurs adresses IP réelles.)


## Contre-mesures

* Mises en place d'un mot de passe sécuriser.

* Pour éviter les attaques DDOS, 2 éléments sont essentiels :
     * Afin d'empêcher un pirate d'obtenir des informations sur notre version de Bind et en connaître les failles, il est nécessaire de masquer celle-ci.

     * Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur 
       inconnu puisse lire nos fichiers de zones.

     * Mettre en place un serveur tampon, appelé « cleaning center » pour filtrer et nettoyer le trafic de manière à ce que les menaces n’affectent pas 
       le serveur.
(Le fait de bloquer les adresses IP ne permet pas d’arrêter l’attaque DDoS, même si elle la limite.)

* Pour contrer le cache poisoning : 

     * Utilisation de DNSSEC qui permet de sécuriser les données envoyées par le DNS. Contrairement à d'autres protocoles comme TLS, il ne sécurise pas 
       juste un canal de communication mais il protège les données, les enregistrements DNS, de bout en bout. Ainsi, il est efficace même lorsqu'un 
       serveur intermédiaire a été compromis.

* Pour contrer les injection SQL (stratégie préventives) : 

     * Utilisation d’instructions préparées, de requêtes paramétrées ou de procédures stockées visant à s’assurer que les éléments SQL des champs de 
      saisie utilisateur ne soient jamais traités comme des requêtes réelles.

     * Inscription en liste blanche de la validation des saisies afin d’éviter que des données indésirables ne soient envoyées à votre base de données.

     * Affichage de messages d’erreur uniquement génériques pour les utilisateurs. En effet, les pirates peuvent obtenir de nombreuses informations à 
       partir de messages d’erreur spécifiques liés à des requêtes ayant échoué.

     * Restriction des privilèges d’administrateur de base de données, en particulier pour les comptes des applications.

     * Stockage sécurisé des données sensibles (par exemple avec hachage des mots de passe) afin de limiter l’impact en cas de fuite de données.


## Configurations des contre-mesures

