# Utilisation des flux de données CIGALE

## Flux cartographiques

URL du serveur cartographique: http://5.39.86.180/cgi-bin/mapserv?map=/home/rhum/projets/CIGALE/serv.map

WFS GetCapabilities: http://5.39.86.180/cgi-bin/mapserv?map=/home/rhum/projets/CIGALE/serv.map&SERVICE=WFS&REQUEST=GetCapabilities&VERSION=2.0.0

#### Récupération du flux WFS des données 2015 à l'EPCI
 
Remplacer "[variable]" par un des paramètres suivants: conso, prod, so2, nox, pm10, pm2.5, covnm, nh3, co, co2, ch4.co2e, n2o.co2e, prg100.3ges

http://5.39.86.180/cgi-bin/mapserv?map=/home/rhum/projets/CIGALE/serv.map&SERVICE=WFS&VERSION=2.0.0&REQUEST=GetFeature&TYPENAME=epci_wfs&outputformat=geojson&nom_abrege_polluant=[variable]

## API d'extraction des données

Récupération des émissions communales
http://5.39.86.180/cigale/scripts/tableau.php?query_ans=[année]&query_entite=[code insee commune]&query_entite_nom=[nom_commune]&query_sect=&query_ener=&query_var=[id variable]&query_detail_comm=false


