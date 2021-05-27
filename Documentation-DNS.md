
# Maintenance des services

## Organisation des configurations 

Le fichier de configuration est `/usr/local/apache2/conf/httpd.conf`
Les fichier des sites se trouvent dans `/usr/local/apache2/htdocs/`


## Modification du service

Une fois dans le fichier, il suffit d'aller supprimer/ajouter/modifier le VirtualHost de votre site en bas du fichier. Et ajouter/modifier/supprimer des fichier de votre site dans le répertoire de votre site.


## Mise à jour d'Apache

Pour voir l'état d'apache : ```sudo systemctl status apache2``` <br>
Pour mettre à jour Apache : ```sudo apt-get update && sudo apt-get upgrade && sudo apt install apache2```

## Troubleshooting

### Tests de la configuration

Pour tester la syntax des fichiers de configurations : `# httpd -t`

Pour lancer/relancer/stopper le server : `httpd -k [start/restart/stop]`



### LOGS

* Pour tout types d'erreurs : ```/usr/local/apache2/error/error.log```.
* Pour avoir un aperçu des erreurs lors de la création d'un conteneur : ```docker logs [conteneur]``` .

Commande : 
* Pour voir "en direct" les logs (tail -f) ```tail -f /usr/local/apache2/error/error.log```


## Erreurs fréquentes 
### Première erreur
* Un fichier de configuration mal configurer.
* Solution : ```httpd -t```

### Deuxième erreur
* La page PHP n'affiche aucun contenu.
* Solution : Le PHP contient une erreur, aller voir error.log pour plus d'informations.

### Troisième erreur

* Erreur lors de la création d'un container docker, il se crée mais ne peut être allumer.

* Solution : Utiliser la commande `docker run -ti -p [container-port]:[host-machine-port] --name [container-name] [image-name]` permet de créer un container tout en voyant les potentiels erreurs s'afficher sur le terminal.
