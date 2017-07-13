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
MAP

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
            "wms_title"  "[...]"
            "wms_abstract"  "[...]"
            "wms_encoding"  "utf-8"
            "wms_enable_request"  "*"
            "wms_feature_info_mime_type" "text/html"
            "wms_srs"  "EPSG:2154 EPSG:4326 EPSG:3857"
            "wms_format" "image/png"
            "wms_keywordlist" "1487070000.0"
            
            # WFS
            "wfs_title"          "[...]"
            "wfs_srs"            "EPSG:2154 EPSG:4326 EPSG:3857"
            "wfs_abstract"       "[...]"
            "wfs_enable_request" "*"
            "wfs_getfeature_formatlist" "geojson"
            
        END
    END

    OUTPUTFORMAT
        NAME "geojson"
        DRIVER "OGR/GEOJSON"
        MIMETYPE "application/json"
        FORMATOPTION "STORAGE=memory"
        FORMATOPTION "FORM=SIMPLE"
    END 

    # WFS EPCI PostGIS
    LAYER
        CONNECTIONTYPE postgis 
        NAME "epci_wfs"
        METADATA
            "wfs_title"         "epci_wfs"
            "gml_include_items" "all"
            "gml_featureid"     "ID"
            # "wfs_enable_request" "*"
            # "wfs_getfeature_formatlist" "geojson"
        END        
        TYPE POLYGON
        STATUS ON
        CONNECTION "user=[...] dbname=[...] host=[...] password=[...]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from public.emi_epci_nox"
        USING srid=4326"        
        CLASS
            OUTLINECOLOR 10 10 10
            COLOR 200 255 0
        END 
    END   

    # WMS EPCI PostGIS
    LAYER 
        CONNECTIONTYPE postgis 
        NAME "epci" 
        CONNECTION "user=[...] dbname=[...] host=[...] password=[...]"
        PROCESSING "CLOSE_CONNECTION=DEFER"
        DATA "geom from sig.epci" 
        STATUS ON
        TYPE POLYGON 
        CLASS
            OUTLINECOLOR 10 10 10
            # OUTLINEWIDTH 5.0
            COLOR 200 255 0
        END      
    END  
  
END
```