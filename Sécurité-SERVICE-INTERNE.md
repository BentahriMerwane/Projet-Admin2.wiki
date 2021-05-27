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

* Pour contrer le Cross-site scripting : 

     * Pour protéger vos applications Web d’attaques XSS, il vous faut considérer que tous les éléments Internet ne sont pas sécurisés. Il faut les 
       vérifier avant que le serveur Web ne puisse les recevoir. La méthode la plus sûre est de l’insérer sur une liste blanche (comme dans le module de 
       navigateur NoScript). Le fait de scanner les ressources arrivant sur votre site Internet et d’autoriser l’accès seulement aux contenus fiables 
       constitue un excellent moyen de protection contre le type de faille de sécurité cross-site scripting.

     * En plus de ces données entrantes, il faut penser à sécuriser les données sortantes. Il est pour cela nécessaire de remplacer les caractères 
       spéciaux HTML qui posent problème par leurs référents. Ainsi, ces éléments sont interprétés comme normaux et les scripts malveillants ne peuvent 
       démarrer.  La plupart des langages de programmation et de script tels que Perl, JavaScript ou PFP disposent de fonctions déjà prédéfinies pour 
       substituer ou masquer ces caractères que vous utilisez sans le savoir. Vous pouvez également vous défendre contre ces attaques XSS aussi en 
       utilisant des pare-feu.

* Pour contrer le CyberSquattage : 
     * Les recherches d'antériorité se font au minimum pour les marques enregistrées sur votre zone géographique. Pensez également à regarder ce qui se 
       fait à l’international afin de ne pas être lésé lors d’un projet de développement à l’international. Dans le domaine du dépôt des marques, c’est 
       au premier arrivé qui sera le premier servi ! Pensez surtout à procéder à vos recherches tant sur le nom, son orthographe, mais aussi aux visuels 
       qui sont attachés à votre identité.

     * La réservation de nom de domaine et la protection de votre marque par son dépôt auprès de l’administration compétente sont des procédures 
       courantes. Cependant, dans la rédaction des contrats qui vous lient à des partenaires sur l’usage de votre marque, ou encore pour vous assurer que 
       vous avez évalué tous les périmètres à risques pour votre image, le conseil d’un avocat spécialisé est indispensable.
* HTTPS : 

    L'HyperText Transfer Protocol Secure (HTTPS, littéralement « protocole de transfert hypertextuel sécurisé ») est la combinaison du HTTP avec une 
    couche de chiffrement comme SSL ou TLS.
    HTTPS permet au visiteur de vérifier l'identité du site web auquel il accède, grâce à un certificat d'authentification émis par une autorité tierce, 
    réputée fiable (et faisant généralement partie de la liste blanche des navigateurs internet). Il garantit théoriquement la confidentialité et 
    l'intégrité des données envoyées par l'utilisateur (notamment des informations entrées dans les formulaires) et reçues du serveur. Il peut permettre 
    de valider l'identité du visiteur, si celui-ci utilise également un certificat d'authentification client.

## Configurations des contre-mesures

* DNS interne

Pour éviter des grands risques, nous avons décidé de séparer la répartition des serveurs en deux zones. Une zone INTERNE contenant tous les 
services qui ne doivent être accessible que depuis "l'intérieur" et cela nous permet de paramétrer des restrictions/autorisations des requêtes. 
Ceci nous évitera d'avoir des requêtes de n'importe quel client venant de n'importe quel réseau.

La sécurisation de ce service passera aussi par l'utilisation de DNSSec, qui est une signature électronique qui authentifie la source des réponses.

Pour sécuriser notre DNS INTERNE, il est nécessaire d'utiliser la dernière version de BIND.

De plus et comme indiqué dans les Contre-mesures possibles, il est nécessaire de mettre en place DNSSec nous permettant ainsi de pouvoir gérer la 
protection des données et des enregistrements DNS. Il sera donc indispensable d'activer ```dnssec-validation``` qui permet de signer les paquets 
afin d'éviter l'usurpation d'identité.

Nous avons mis en place l'autorisation des requêtes venant d'une liste de réseaux/sous-réseaux afin de n'accepter que les requêtes propres à la 
zone interne. Nous avons modifié le fichier named.conf.options en ajoutant:
      ``` allow-querry { }; ```

Pour masquer la version de bind rajouter l'option ``` version "inconnu";``` dans le fichiers ```named.conf.option ```

Lorsque l'on possède un serveur DNS unique, il est également important de n'autoriser aucun transfert de zone de façon à ce qu'aucun autre serveur inconnu puisse lire nos fichiers de zones. On modifie également le fichier named.conf.options :  ```allow-transfer {none; };

Pour empecher le cache poisoning et protéger les données du DNS. On met en place deux options dans le fichiers ```named.conf``` : 
     * ``` dnssec-enable yes; ```
     * ``` dnssec-validation auto; ```

* Site web ERP
