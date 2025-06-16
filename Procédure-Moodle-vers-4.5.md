## Étapes à suivre

### Copie de sécurité
1. Placer le serveur Moodle en maintenance (Admin => Serveur => Mode de maintenance)
2. Faire une copie de sécurité de votre serveur

### Préparation du serveur
1. S'assurer que la [**dernière version du pack 4.1-4.3**](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/releases/plugins_recit_27_fevrier_2025.zip) plugins du RÉCIT est installée sur le serveur.
 ## Note : Assurez-vous que le plugin mod_recitcahiertraces-v2.4.1-stable.zip est installé sur votre serveur.
2. Accéder au serveur et placer le thème Boost par défaut (Présentation -> sélecteur de thème).
3. Télécharger localement le [**pack RÉCIT Moodle 4.5 du 16 juin 2025**](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/releases/plugins-recit-moodle-4.5_16_juin_2025.zip). Le pack sera installé après le changement de branche Moodle 4.5. Vous pouvez également télécharger les plugins à la pièce à partir des [Repositories](https://github.com/SN-RECIT-formation-a-distance/.github/wiki/Repositories)
4. Vérifier la disponibilité sur moodle.org de vos plugins additionnels en version 4.5 (Plugins-> vue d'ensemble des plugins -> Plugins additionnels).

5. Activer la console de déboguage (Développement -> Déboguage -> Messages de déboguage à Développeur et informations de déboguage cochée).
6. Accéder à la gestion des filtres et prendre une saisie d'écran Plugins activés -> Gestion des filtres.
7. Désactiver tous les filtres.

### Changement de branche vers Moodle 4.5 (cette procédure s'applique pour les installations GIT)
1. Suivre les directives relatives au changement de branche vers [Moodle 4.5](https://docs.moodle.org/405/en/Git_for_Administrators).
> Note : il est possible que vous deviez appliquer # Switch to track this branch
> git checkout -f MOODLE_405_STABLE. À UTILISER AVEC PRÉCAUTION si vous souhaitez forcer le checkout.
> Si vous possédez un plugin additionnel qui cause un problème, vous devrez peut être l'ignorer en localisant le répertoire et en renommant celui-ci.
2. Une fois le serveur redémarré, accéder au serveur Moodle par l'interface web afin de terminer le cycle d'installation dans l'interface Moodle.
> Note : les messages Warning seront affichés. Les thèmes et formats de cours additionnels sont susceptibles d'engendrer des erreurs. Les **Warning** n'empêchent pas la suite de l'installation.
3. Accepter les nouveaux réglages (vous pourrez les régler plus tard au beoin).
4. Vérifier la mise à jour suggérée pour vos plugins additionnels (Plugins -> Vue d'ensemble des plugins -> Mises à jour).
5. Installer les plugins requis pour la branche 4.5 (Plugins du RÉCIT, version 4.5) et purger les caches du navigateur web et de Moodle. Note : pour les serveurs Windows IIS, purger et redémarrer le serveur.
> Note : les **Warnings** vont disparaitre lorsque vous aurez installé les plugins en version 4.5. 
6. Restaurer le thème de site **RÉCIT Legacy**, un thème enfant de RÉCIT V2 (Admin => Présentation => Thèmes) Note : la version Legacy assure la compatibilité avec les contenus antérieurs développés par le RÉCIT.
7. Purger tous les caches et tester la navigation.
8. Ouvrir la console du navigateur web et vérifier l'absence d'erreur.
9. Accéder à «Vérifications serveur» et s'assurer que le status «ok» est présent (Serveur -> Environnement) 
10. Réactiver les filtres en vous référant à votre saisie d'écran.
11. Confirmer le bon fonctionnement des cours et désactiver la console de déboguage
12. Recommandation: Affecter Tiny MCE comme éditeur par défaut (Plugins -> Gérer les éditeurs) Conserver Tiny au premier rang.
 
## Note pour le changement vers 4.5 
* Le plugin qtype_ordering a été intégré dans Moodle (core plugin). L'administrateur doit déplacer le dossier de son plugin additionnel afin de permettre l'arrivée du dossier par le changement de branche (version native de qtype_ordering dans Moodle)
* Si vous possédez le module d'activité mod_pdfannotator, vous devrez substituer le plugin lors du changement de branche car la version 4.3 du plugin va vous empêcher de passer à la version 4.5  [https://moodle.org/plugins/mod_pdfannotator/versions](https://moodle.org/plugins/mod_pdfannotator/versions)
* Le plugin [https://moodle.org/plugins/filter_h5p/versions](https://moodle.org/plugins/filter_h5p/versions) est obsolète, vous pouvez le désinstaller

> En date du 26 février 2025, le plugin filter_embedquestion disponible sur moodle.org(https://moodle.org/plugins/filter_embedquestion) n'est pas offert en version 4.5. Cependant, vous trouverez en pièce jointe une version du développeur pour 4.5 qui est en cours de développement (également l'utilitaire tiny).

* [filter_embedquestion.zip](https://github.com/user-attachments/files/18987574/filter_embedquestion.zip)
* [tiny_embedquestion.zip](https://github.com/user-attachments/files/18988854/tiny_embedquestion.zip)
