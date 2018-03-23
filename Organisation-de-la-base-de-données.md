## Listes de données
* commun.tpk_communes: Liste des communes. Utiliser le champ contour pour obtenir la géométrie.
* cigale.epci Objets géographiques des EPCI crée à partir des communes GEOFLA 2017. Le champ superficie est en hectares. EPSG 4326.
* cigale.epci_2154 Identique à cigale.epci mais projeté en RGF93
* commun.tpk_depts: Liste des départements. 
* commun.tpk_polluants: Liste des polluants.
* commun.tpk_unite: Liste des unités.
* transversal.tpk_energie: Identifiants de chaque énergie (id_energie) et grande catégorie d'énergie de rattachement (code_cat_energie)
* transversal.tpk_secten1: Liste des SECTEN niveau 1
* cigale.liste_entites_admin: Liste de toutes les entités administratives, pour différents échelons. Sera utilisée pour remplir les listes de choix.
* src_prod_energie.tpk_detail_filiere_cigale: Filières utilisées pour la production d'énergie.
* src_prod_energie.tpk_grande_filiere_cigale: Grandes filières utilisées pour la production d'énergie.

## Tables de correspondance
* commun.tpk_commune_2015_2016 Lien entre les identifiants de chaque commune (id_comm) et l'EPCI auquel elles sont * rattachées, selon l'année.
* total.tpk_cat_energie_color: Couleur à affecter à chaque catégorie d'énergie
* total.tpk_secten1_color: Couleur à affecter à chaque secten 

## Objets géographiques
* cigale.comm_poll Emissions totales à la commune et objets géographiques pour affichage cartographique.
* cigale.epci_poll Emissions totales à l'EPCI et objets géographiques pour affichage cartographique.

## Données d'émissions, consommations, productions
* total.bilan_comm_v4_secten1: Table non découpée des émissions et consommations par commune, catégorie d'énergie,  SECTEN 1, ...
* total.bilan_comm_v4_secten1_*: Identique à total.bilan_comm_v4_secten1 mais pour une seule variable par table dans le but d'accélérer les temps de chargement de l'application.
* total.bilan_comm_v4_prod: Données de production d'énergie par commune, filière, ...


