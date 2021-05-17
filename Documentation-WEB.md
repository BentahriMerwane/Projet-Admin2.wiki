
# Maintenance des services

## Organisation des configurations 

La configuration du serveur se trouve dans le fichier ```/usr/local/apache2/conf/httpd.conf ```


## Modification du service / ajout de sites

Une fois dans le fichier, il suffit d'aller supprimer, modifier ou ajouter les paramètres voulu.

Pour ajouter un site il suffit, dans le même fichier qu'avant ajouter une section <VirtualHost> à la fin du fichier. Puis ajouter le site dans le répertoire ```/usr/local/apache2/htdocs``` de préférence mettre le site dans un fichier.


## Mise à jour du ou des services

## Troubleshooting

### Tests de ma configuration : 




Source : https://wiki.debian.org/fr/Bind9





### LOGS

* Pour avoir un aperçu des erreurs commises aller consulter le fichier ```var/log/syslog```.
* Pour avoir un aperçu des erreurs lors de la création d'un conteneur : ```docker logs conteneur``` .

## Erreurs fréquentes 
### Première erreur
* Mon fichier de zone étais mal configuré : 
Solution : ```named-checkconf -z```

### Deuxième erreur
* Lors de la commande ```dig``` qui sert à tester le bon fonctionnement du service , je recevais des error dans le status (refused , serverfail) : 

* Solution : REFUSED** -> j'avais mis les mauvaises adresse IP dans le allow-query et le listen-on.

* Solution : SERVERFAIL** -> j'avais oublié le  $ ORIGIN dans le fichier de zone qui définit un nom de base à partir duquel des substitutions de nom «non qualifiés» (ceux sans point de terminaison) sont effectuées lors du traitement du fichier de zone.

### Troisième erreur

