## Listes de données
* __commun.tpk_communes__ Liste des communes. Utiliser le champ contour pour obtenir la géométrie.
* __cigale.epci__ Objets géographiques des EPCI crée à partir des communes GEOFLA 2017. Le champ superficie est en hectares. EPSG 4326.
* __cigale.epci_2154__ Identique à cigale.epci mais projeté en RGF93
* __commun.tpk_depts__ Liste des départements. 
* __commun.tpk_polluants__ Liste des polluants.
* __commun.tpk_unite__ Liste des unités.
* __transversal.tpk_energie__ Identifiants de chaque énergie (id_energie) et grande catégorie d'énergie de rattachement (code_cat_energie)
* __transversal.tpk_secten1__ Liste des SECTEN niveau 1
* __cigale.liste_entites_admin__ Liste de toutes les entités administratives, pour différents échelons. Sera utilisée pour remplir les listes de choix.
* __src_prod_energie.tpk_detail_filiere_cigale__ Filières utilisées pour la production d'énergie.
* __src_prod_energie.tpk_grande_filiere_cigale__ Grandes filières utilisées pour la production d'énergie.

## Tables de correspondance
* __commun.tpk_commune_2015_2016__ Lien entre les identifiants de chaque commune (id_comm) et l'EPCI auquel elles sont * rattachées, selon l'année.
* __total.tpk_cat_energie_color__ Couleur à affecter à chaque catégorie d'énergie
* __total.tpk_secten1_color__ Couleur à affecter à chaque secten 

## Objets géographiques
* __cigale.comm_poll__ Emissions totales à la commune et objets géographiques pour affichage cartographique.
* __cigale.epci_poll__ Emissions totales à l'EPCI et objets géographiques pour affichage cartographique.

## Données d'émissions, consommations, productions
* __total.bilan_comm_v4_secten1__ Table non découpée des émissions et consommations par commune, catégorie d'énergie,  SECTEN 1, ... Cette table n'est pas directement utilisée dans l'application.
* __ total.bilan_comm_v4_secten1_[X] __ Identique à total.bilan_comm_v4_secten1 mais pour une seule variable par table dans le but d'accélérer les temps de chargement de l'application.
* __total.bilan_comm_v4_prod__ Données de production d'énergie par commune, filière, ...


