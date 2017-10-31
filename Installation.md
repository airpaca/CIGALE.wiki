# Prérequis serveur

- serveur web (apache ou nginx)
- php (5 ou 7)
- serveur cartographique MapServer.
- FastCGI

# Prérequis base de données 

Utiliser le script [sql/prod2dev.sh](https://github.com/airpaca/CIGALE/blob/master/sql/prod2dev.sh) pour exporter les données depuis la base inventaire vers le serveur de bases de données hébergeant l'application.
Bien penser à configurer les variables.

ATTENTION: Ensuite, lancer le script split_tables.sql. Ce script devrait-être prochainement intégré dans le précédent.

# Téléchargement du code

Cloner ou télécharger le répertoire CIGALE sur le serveur.

# Création des fichiers de configuration

Il est nécessaire de créer un fichier de configuration "config.js" à la racine du dossier et d'y insérer le code suivant en remplaçant les valeurs entre crochets:
```javascript
// Configuration file for sensitive params only.
// All paths must contain the trailing "/".
// All params names must start with cfg_*

cfg_host = "http://[myhost]/"; // Host server used
cfg_root = "/[path to dir]/[containing]/[the app folder]/"; // Application root dir on host

cfg_pg_host = "[...]"; // PostgreSQL host
cfg_pg_bdd = "[...]"; // PostgreSQL database
cfg_pg_lgn = "[...]"; // PostgreSQL login
cfg_pg_pwd = "[...]"; // PostgreSQL password 
```

Toujours à la racine du dossier, créer un fichier "config.php" et y insérer le code suivant en remplaçant les valeurs entre crochets:
```javascript
<?php
$pg_host = "[...]";
$pg_bdd = "[...]";
$pg_lgn = "[...]"; 
$pg_pwd = "[...]";
?>
```

# Configuration des paramètres de connexion pour le mapfile de MapServer
Créer un fichier serv.conn à la racine du dossier et y insérer la ligne suivante en modifiant les paramètre entre crochets.
```bash
"user=[...] dbname=[...] host=[...] password=[...]"
```

# Configuration du serveur web

Configurer le site pour le rendre accessible.

Exemple avec le fichier conf de nginx:
```sh
        [...]
        # -- CIGALE
        location /cigale {
            alias  /home/airpaca/web/CIGALE;
            index  index.php;

            auth_basic "Login";
            auth_basic_user_file /opt/nginx/.htpasswd;  
            
            location ~ \.php$ {             
                fastcgi_pass   127.0.0.1:9000;
                fastcgi_index  index.php;
                fastcgi_param  SCRIPT_FILENAME $request_filename;  
                include        fastcgi_params;             
            }            
          
        }
        [...]  
```