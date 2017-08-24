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
-Fc [bdd] > /tmp/cigale.dump

# Export serveur
scp /tmp/cigale.dump [user]@[host]:/tmp/

# Restauration
pg_restore -U [user] -d [bdd] /tmp/cigale.dump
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

# Création du mapfile de mapserver
L'application utilise Mapserver pour la visualisation des couches géographiques. Créer un fichier "serv.map" à la racine du dossier et y insérer le code suivant en remplaçant les paramètres entre crochets
```bash
# Mapfile
# 
# WFS: 
# Ne définir le wfs_srs que dans la partie MAP > WEB > METADATA
# Il faut que la couche PostGIS soit en EPSG:4326
# Il faut créer les tables avec un OID
# 
# WMS:
# If faut absolument le param PROJECTION dans map

MAP

    # CONFIGURATION GENERALE
    # ##############################################################################################
    
    CONFIG "MS_ERRORFILE" "/tmp/ms_error.log"
    DEBUG 3

    # Paramètres généraux
    NAME "CIGALE"
    PROJECTION
        "init=epsg:2154"
    END
    IMAGETYPE png
    EXTENT 795500.0 6232500.0 801500.0 6238500.0
    SIZE 600 600
    

    WEB
        METADATA
            
            # WMS
            "wms_title"  "Consultation d’Inventaires Géolocalisés de qualité de l’Air et de L’Energie - WMS"
            "wms_abstract"  "Contact: Air PACA"
            "wms_encoding"  "utf-8"
            "wms_enable_request"  "*"
            "wms_include_items"      "all"
            "queryable"    "true"
            "wms_feature_info_mime_type" "text/html"
            "wms_srs"  "EPSG:4326 EPSG:2154 EPSG:3857 EPSG:3395"
            "wms_format" "image/png"
            "wms_keywordlist" "1487070000.0"
            
            # WFS
            "wfs_title"          "Consultation d’Inventaires Géolocalisés de qualité de l’Air et de L’Energie - WFS"
            "wfs_abstract"       "Contact: Air PACA"            
            "wfs_srs"            "EPSG:2154 EPSG:4326 EPSG:3857"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
            "gml_include_items" "all"
            "gml_featureid"     "ID"         

        END
    END

    # Formats de sortie autorisés pour le WFS
    OUTPUTFORMAT
        NAME "geojson"
        DRIVER "OGR/GEOJSON"
        MIMETYPE "application/json"
        FORMATOPTION "STORAGE=memory" # "STORAGE=stream"
        FORMATOPTION "FORM=SIMPLE"
    END 

    # COUCHES DES EPCI AVEC ET SANS POLLUANTS
    # ##############################################################################################
    
    # WMS EPCI
    LAYER 
        CONNECTIONTYPE postgis 
        NAME "epci" 
        TEMPLATE "fake.html"                       
        METADATA
          "wms_title" "epci"
          "wms_include_items" "siren_epci"
        END        
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from cigale.epci_2154" 
        STATUS ON
        TYPE POLYGON 
        CLASS
            STYLE 
                OUTLINECOLOR 10 10 10
                WIDTH 2
                COLOR "#e4e4e4"
            END
        END
        DUMP TRUE        
    END      
 
    # WFS EPCI conso
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_conso"
        METADATA
            "wfs_title"         "epci_wfs_nox"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'conso') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END 

    # WFS EPCI SO2
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_so2"
        METADATA
            "wfs_title"         "epci_wfs_nox"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'so2') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END    
    
    # WFS EPCI NOx
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_nox"
        METADATA
            "wfs_title"         "epci_wfs_nox"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'nox') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END 

    # WFS EPCI PM10
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_pm10"
        METADATA
            "wfs_title"         "epci_wfs_nox"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'pm10') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END 

    # WFS EPCI PM2.5
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_pm2.5"
        METADATA
            "wfs_title"         "epci_wfs_nox"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'pm2.5') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END 

    # WFS EPCI COVNM
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_covnm"
        METADATA
            "wfs_title"         "epci_wfs_covnm"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'covnm') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END 

    # WFS EPCI NH3
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_nh3"
        METADATA
            "wfs_title"         "epci_wfs_nh3"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'nh3') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END 

    # WFS EPCI co2 (directes donc sans l'élec)
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_co2"
        METADATA
            "wfs_title"         "epci_wfs_co2"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'co2') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END     
    
    # WFS EPCI ch4.co2e (directes donc sans l'élec)
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_ch4.co2e"
        METADATA
            "wfs_title"         "epci_wfs_ch4.co2e"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'ch4.co2e') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END    
    
    # WFS EPCI n2o.co2e (directes donc sans l'élec)
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_n2o.co2e"
        METADATA
            "wfs_title"         "epci_wfs_n2o.co2e"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'n2o.co2e') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END    

    # WFS EPCI prg100.3ges (directes donc sans l'élec)
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_prg100.3ges"
        METADATA
            "wfs_title"         "epci_wfs_prg100.3ges"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'prg100.3ges') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END
    
    # COUCHES DES COMMUNES AVEC POLLUANTS
    # ##############################################################################################    
    
    # WFS COMMUNES NOx
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_nox"
        METADATA
            "wfs_title"         "comm_wfs_nox"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'nox' and siren_epci::text like '%siren_epci%') as a using unique gid"      
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END       
    
    # WFS COMMUNES conso
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_conso"
        METADATA
            "wfs_title"         "comm_wfs_conso"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'conso' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END     
    
    # WFS COMMUNES so2
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_so2"
        METADATA
            "wfs_title"         "comm_wfs_so2"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'so2' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END     
    
    # WFS COMMUNES pm10
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_pm10"
        METADATA
            "wfs_title"         "comm_wfs_pm10"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'pm10' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END      
    
    # WFS COMMUNES pm2.5
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_pm2.5"
        METADATA
            "wfs_title"         "comm_wfs_pm2.5"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'pm2.5' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END        
    
    # WFS COMMUNES covnm
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_covnm"
        METADATA
            "wfs_title"         "comm_wfs_covnm"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'covnm' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END    
    
    # WFS COMMUNES nh3
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_nh3"
        METADATA
            "wfs_title"         "comm_wfs_nh3"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'nh3' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END     
    
    # WFS COMMUNES co2
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_co2"
        METADATA
            "wfs_title"         "comm_wfs_co2"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'co2' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END      
    
    # WFS COMMUNES ch4.co2e
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_ch4.co2e"
        METADATA
            "wfs_title"         "comm_wfs_ch4.co2e"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'ch4.co2e' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END    
    
    # WFS COMMUNES n2o.co2e
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_n2o.co2e"
        METADATA
            "wfs_title"         "comm_wfs_n2o.co2e"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'n2o.co2e' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END    
    
    # WFS COMMUNES prg100.3ges
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_wfs_prg100.3ges"
        METADATA
            "wfs_title"         "comm_wfs_prg100.3ges"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=*** dbname=*** host=*** password=***"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        VALIDATION 'siren_epci' "[A-Z0-9._%+-|'\(\)]" END
        DATA "geom from (SELECT * FROM cigale.comm_poll WHERE nom_abrege_polluant = 'prg100.3ges' and siren_epci::text like '%siren_epci%') as a using unique gid"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END     
 
END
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