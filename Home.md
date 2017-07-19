# Librairies
Les librairies ne sont pas inclues dans le git, regarder les fichiers index pour les retrouver et les placer au bon endroit.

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

    CONFIG "MS_ERRORFILE" "/tmp/ms_error.log"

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

    # WMS EPCI
    LAYER 
        CONNECTIONTYPE postgis 
        NAME "epci" 
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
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
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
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
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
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
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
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
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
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
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'pm2.5') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END 

    # WFS EPCI COV
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_cov"
        METADATA
            "wfs_title"         "epci_wfs_cov"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'cov') as a using unique gid"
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
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'nh3') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END 

    # WFS EPCI co2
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
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'co2') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END     
    
    # WFS EPCI ch4.co2e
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
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'ch4.co2e') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END    
    
    # WFS EPCI n2o.co2e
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
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from (SELECT * FROM cigale.epci_poll WHERE nom_abrege_polluant = 'n2o.co2e') as a using unique gid"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END    
  
    # WFS EPCI PostGIS - Tous polluants
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs_poll"
        METADATA
            "wfs_title"         "epci_wfs_poll"
            "gml_include_items" "all" ## Optional (serves all attributes for layer)
            "gml_featureid"     "ID" ## REQUIRED
            # "wfs_enable_request" "*"
            # "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from cigale.epci_poll"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END   
   
    # WFS communes Nox PostGIS
    LAYER
        CONNECTIONTYPE postgis 
        NAME "comm_nox"
        # TEMPLATE fooOnlyForWFSGetFeature
        METADATA
            "wfs_title"         "comm_nox"
            "gml_include_items" "all" ## Optional (serves all attributes for layer)
            "gml_featureid"     "ID" ## REQUIRED
            # "gml_siren_epci_2017_type" "integer"
            # "gml_types" "auto"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from public.tmp_comm_nox"  
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END     
    
    # WFS EPCI PostGIS
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs"
        METADATA
            "wfs_title"         "epci_wfs"
            "gml_include_items" "all" ## Optional (serves all attributes for layer)
            "gml_featureid"     "ID" ## REQUIRED
            # "wfs_enable_request" "*"
            # "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=[user] dbname=[database] host=[host] password=[pwd]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from public.emi_epci_nox"
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END   
  
END
```