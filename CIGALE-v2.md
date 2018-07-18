# Evolutions CIGALE pour 2018

## Installation sur les serveurs AIR PACA

[x] Configuration du serveur web
[x] Changements multiples pour passage sur Geoserver. Script de publication des tables. 

## Changements de logo

[x] Effectué de partout

## Intégrer IREP et vérifier requêtes SS

Intégrer IREP pour sortir ces données du SS.

Vérifier les algo SS et les adapter si besoin.

## Ajouter des échelles d'extraction (PNR, ...) [ORECA]

Ok mais force à changer les algos SS.

## Pouvoir se comparer à un aute EPCI [ORECA]

Profiter des devs Flexgrid? Comment le faire rentrer dans CIGALE sachant que la bdd utilisée est totalement différente?

## Séparer le maritime de la branche autres transports [DR]

Info importante

Mais attention aux formats de rapportage choisis et à conserver une cohérence.

Changer formats de rapportage 

ou

Avoir la possibilité d'extraire cette donnée en complément de l'interface actuelle

## Avoir les déchets séparés pour les PPA [SM]

Quelles sont les autres modifications qui auraient aidées à la réalisation des bilans PPA

## Avoir une interface 100% responsive

Il reste à traiter la partie graphiques.

Tout passer en Bootstrap

Éventuel changement de librairie?

## Avoir accès en interne aux données non secrétisées et % de secrétisation [LM, XV]

Avoir une connexion admin

Si admin choix supplémentaire dans l'export (secrétisé ou non)

Si secrétisé, ajouter le % par rapport au total si admin.

## Etre aux normes RGPD!

On ne récupère pas de données utilisateurs pour l'instant.

Par contre, si connexion admin (ou collectivités par ex) il y aura data utilisateur + cookies (infos sessions)

## Extraction plus fine sur demande pour les référents

Peut-être long si pas dispo dans la table d'entrée!

## Ajouter un bouton pour exporter les flux dans un SIG

Semble rapide et intéressant

Ajouter également l'utilisation de l'API dans la méthodo.

Attention si utilisation de l'API deviens publique et plus sur demande alors il faudra un système de jetons (JWT?)

## Connexion

Pas adm