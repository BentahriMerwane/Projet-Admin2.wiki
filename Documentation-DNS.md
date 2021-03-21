Documentation DNS

# Maintenance des services

## Organisation des configurations 

Les configurations du DNS se trouvent dans le répertoire ```/etc/bind/ ```
Dont voici la liste des fichiers : * - named.conf.options (Ce fichier contient l'ensemble des options de configuration du serveur DNS.)
                                   * - named.conf (le fichier de configuration principal du serveur DNS, contient le pathname des autres fichiers.)
                                   * - named.conf.local (fichier de zone)
                                   * - named.conf.default_zone (un fichier contenant les zones par défaut forward, reverse, et broadcast.)