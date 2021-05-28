# Maintenance du service
## Organisation des configurations

* DNS
La configuration du DNS interne se trouve dans le dossier "Interne" :

Le ```named.conf``` avec les directives du SOA interne et sa zone reverse.
Le ```resolv.conf``` indiquant l'adresse du nameserver.
Le ```intranetephec-ti.be``` contenant les RR de la zone.

*Apache2
La configuration de l'intranet se trouve dans le dossier ERP :

Le ```apache2.conf``` avec les directives du serveur web.
Le ```index.php``` étant la page web de l'intranet.
Le ```intranet.conf``` qui permet le virtual hosting et contient les adresses ip que l'on va accepter en zone interne.
Le ```resolv.conf``` indiquant l'adresse du nameserver.

* DB 
La configuration de la base de données se trouve dans le dossier DB : 

Le ```DB.sql``` qui contient les directives de création de la db 
Le ```dockerfile``` qui contient les commandes à lancer au démarage du conteneur.
  
## Modification du service

## Mises à jour

Mise à jour des logiciels
Apache 2 :
Veuillez introduire ses lignes de code dans l'invité de commande 

sudo add-apt-repository ppa:ondrej/apache2

sudo apt update

sudo apt install apache2

BIND9 :
apt update

apt-get install --only-upgrade bind9

Supprimer un utilisateur de la base de données :
DROP USER 'name_user'@'adresse_ip_user'
## Troubleshooting

## Erreurs fréquentes  