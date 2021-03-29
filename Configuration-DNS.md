# Configuration DNS :



### Installation pour notre serveur DNS : 


### Fichier de configuration : 

La configuration de notre serveur DNS est divisé en 4 fichiers : 

1. [named.conf](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/DNS-PUBLIC/SOA%E2%88%92EXTERNE/named.conf) : 

Le fichier principal pour une configuration à l'aide de BIND9. Je pourrais mettre toute ma configuration dans ce seul fichier, mais pour avoir une configuration propre, j'ai préféré juste inclure le fichier qui contient les options de ma configuration, la configuration locale du serveur DNS et notre zone. 

2.  [named.conf.options](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/DNS-PUBLIC/SOA%E2%88%92EXTERNE/named.conf.options) : 

Ce fichier contient l'ensemble des options de configuration du serveur DNS. C'est sur ce fichier ou nous définirons la sécurité, gérer les accès, contrôler les requêtes ... .

3. [named.conf.local](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/DNS-PUBLIC/SOA%E2%88%92EXTERNE/named.conf.local) : 

Ce fichier contient la configuration locale du serveur DNS, on y déclare les zones associées au domaine. Il permet aussi l'ajout ou les suppressions de zones pour l'instant, je n'ai que mon domaine "tl1-3.ephec-ti.be". `

4. [db.tl1-3.ephec-ti.be](https://github.com/BentahriMerwane/Projet-Admin2/blob/main/DNS-PUBLIC/SOA%E2%88%92EXTERNE/db.tl1-3.ephec-ti.be) : 

Mon fichier de zone contenant tous les enregistrements nécessaires pour le domaine "tl1-3.ephec-ti.be". .

## Organisation des fonctionnalités : 

Pour l'état de d'avancement veuillez vous diriger vers les [Éléments de configuration](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Analyse-DNS#%C3%89l%C3%A9ments-de-configuration) accomplie ou non .

La configuration de notre serveur DNS de la société WoodyToys permet bien de répondre aux requêtes a la zone : tl1-3.ephec-ti.be.

Pour l'instant ma configuration fonctionnent, mais les problèmes qui étais présent sont dans la [documentation](https://github.com/BentahriMerwane/Projet-Admin2/wiki/Documentation-DNS).





