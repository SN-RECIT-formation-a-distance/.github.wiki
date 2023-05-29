## Explication
Le thème RÉCIT, le FORMAT de cours RÉCIT et le Cahier de traces V1 sont remplacés par 3 nouveaux plugins nommés V2.
L'objectif de la migration consiste à vous permettre à terme (après validation du bon fonctionnement des cours après la migration) de retirer les plugins thème RÉCIT, format RÉCIT (treetopics) et cahier de traces V1(cahiercanada) **qui seront abandonnés** au profit des nouvelles versions V2 disponibles.

## Migration requise
Les enseignants possèdent des cours ayant été créés avec le thème RÉCIT, le  format de cours RÉCIT et le cahier de traces V1 (cahier canada).
Le changement de thème par défaut du serveur affectera l'affichage de tous les cours utilisant le thème/format RÉCIT. Nous avons créé un outil de migration qui automatise la migration des paramètres des cours utilisant le thème/format de cours RÉCIT ainsi que le cahier de traces V1 pour tous les cours présents sur la plateforme. 

Après la migration,
* thème RÉCIT devient thème RÉCIT V2
* format RÉCIT (treetopics) devient format RÉCIT V2
* Cahier de traces V1 (cahiercanada) est masqué et Cahier de traces V2 est créé à l'intérieur de chaque cours

## Procédure
Vous devez installer la dernière version du pack ainsi que le pack de migration.

Une fois installé, vous trouvez l'utilitaire de migration dans Admin=> Général => RÉCIT Migrate
***


## Étape 1 : 
Admin => Présentation => Sélecteur de thème
Sélectionner RÉCIT Legacy
![RÉCIT Legacy](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/recitmigrator/01_reglage_theme_legacy.jpg?raw=true)

***

## Étape 2 : 
Admin => Présentation => Réglages thème
Autoriser les thèmes de cours
![Thèmes de cours](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/recitmigrator/02_reglages_themes.jpg?raw=true)

***

## Étape 3 : 
Admin => Cours => Réglages par défaut des cours
Si le format actuel est «Format RÉCIT», vous devez sélectionner «Format RÉCIT v2»
![Format du cours](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/recitmigrator/03_reglages_cours.jpg?raw=true)

***

## Étape 4 : 
Admin => Plugins=> Gestion des filtres
Effectuer les changements requis
![Gestion des filtres](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/recitmigrator/04_gestion_filtres.jpg?raw=true)

***

## Étape 5 : 
# `La migration du cahier des traces V1 vers V2 n'est possible qu'avec la version v2.2.1`
[https://github.com/SN-RECIT-formation-a-distance/moodle-mod_recitcahiertraces/releases/tag/v2.2.0-beta](https://github.com/SN-RECIT-formation-a-distance/moodle-mod_recitcahiertraces/releases/tag/v2.2.0-beta) 

Admin => RÉCIT Migrate
Successivement, démarrer la migration
![Récit Migrate](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/recitmigrator/05_migrate.jpg?raw=true)
![Récit Migrate](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/recitmigrator/migration_vvveb.jpg?raw=true)

***
# Les étapes suivantes s'adressent aux enseignants/concepteurs de cours qui utilisent le format de cours «Tuiles»
***
![Format tuiles](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/recitmigrator/06_tuiles.jpg?raw=true)

## Étape 1 : 
Cliquer sur l'engrenage puis cliquer sur Paramètres
![Paramètres](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/recitmigrator/07_tuiles_parametres.jpg?raw=true)

***

## Étape 2 : 
Déplier la section «Personnalisation du thème RÉCIT» et sélectionner «Aucun menu»
![Personnalisation](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/recitmigrator/08_tuiles_aucun_menu.jpg?raw=true)

***
