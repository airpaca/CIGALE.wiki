# Prérequis serveur

- serveur web (apache ou nginx)
- php (5 ou 7)
- serveur cartographique MapServer.
- FastCGI

# Prérequis base de données 

- Un accès distant à la base de données ou une base en local sur le serveur.

- Dump chargé sur la base de données (utiliser le script suivant pour l'export sur serveur distant):
```sh
pg_dump -U [user] \
-t total.bilan_comm_v4_secten1 \
-t commun.tpk_commune_2015_2016 \
-t commun.tpk_depts \
-t commun.tpk_communes \
-t commun.tpk_polluants \
-t commun.unite_id_unite_seq \
-t commun.tpk_unite \
-t transversal.tpk_secten1 \
-t total.tpk_secten1_color \
-t transversal.tpk_energie \
-t total.tpk_cat_energie_color \
-t cigale.comm_poll \
-t cigale.epci \
-t cigale.epci_2154 \
-t cigale.epci_poll \
-t cigale.liste_entites_admin \
-Fc [bdd] > /tmp/cigale.dump

# Export serveur
scp /tmp/cigale.dump [user]@[host]:/tmp/

# Restauration
pg_restore --clean -U [user] -d [bdd] /tmp/cigale.dump

# Maintenance pour prod
# Après restauration lancer les requêtes suivantes sur la bdd prod
vacuum ANALYZE total.bilan_comm_v4_secten1;
vacuum FREEZE total.bilan_comm_v4_secten1;
ALTER TABLE total.bilan_comm_v4_secten1 CLUSTER ON "idx.bilan_comm_v4_secten1.id_polluant.an.ss.id_secten1.code_cat_energie";

vacuum analyze cigale.epci_poll;
vacuum freeze cigale.epci_poll;

vacuum analyse cigale.comm_poll;
vacuum freeze cigale.comm_poll;
ALTER TABLE cigale.epci_poll CLUSTER ON "idx.cigale.epci_poll.id_polluant";
```

# Téléchargement du code

Cloner ou télécharger le répertoire CIGALE sur le serveur.

# Création du fichier de configuration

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