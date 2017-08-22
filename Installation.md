# Prérequis serveur

- serveur web (apache ou nginx)
- php (5 ou 7)
- serveur cartographique MapServer.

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
-Fc [bdd] > /tmp/cigale.dump

# Export serveur
scp /tmp/cigale.dump [user]@[host]:/tmp/

# Restauration
pg_restore -U [user] -d [bdd] /tmp/cigale.dump
`

