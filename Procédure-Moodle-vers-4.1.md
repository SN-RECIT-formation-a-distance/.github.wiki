## Étapes à suivre

### Copie de sécurité
1. Faire une copie de sécurité de votre serveur

### Préparation du serveur
1. S'assurer que la dernière version du pack plugins du RÉCIT est installée sur le serveur
2. Installer le pack de migration et lancer l'utilitaire de migration (migrer les données thème/format/cahier traces) en suivant la [procédure de migration de V1 vers V2](https://github.com/SN-RECIT-formation-a-distance/.github/wiki/Proc%C3%A9dure-de-migration-de-V1-vers-V2)
3. **Valider que la migration a réussie en vérifiant un cours**
4. Désinstaller tous les plugins obsolètes ainsi que ceux qui ne sont plus requis
* block_recitdiagtagquestion (uninstall)
* availability_recittagrate (uninstall)
* filter_recitcahiercanada (uninstall)
* mod_recitcahiercanada v1.15.0 format for Moodle 3.* (uninstall)
* local_recitcommon (uninstall) `Le pack 6 février 2023 ou plus récent doit être installé pour suppimer les dépendances à recitcommon`
[Le pack RÉCIT du 6 février](https://github.com/SN-RECIT-formation-a-distance/.github/blob/main/wiki/releases/plugins_recit_6_fevrier_2023.zip) contient mod_recitcahiertraces-v2.2.1-beta.zip et filter_recitcahiertraces-v2.1.0-beta.zip mis à jour qui vous permettent de désinstaller par la suite local_recitcommon
* atto_vvvebjs (uninstall)
* theme_recitv1.15.1 theme for Moodle 3.* (uninstall)
* format_treetopics1.15.1 format for Moodle 3.* (uninstall)
* tool_recitmigrator (uninstall)

### Changement de branche vers Moodle 4.1
1. Placer le serveur Moodle en maintenance (Admin => Serveur => Mode de maintenance)
2. Appliquer temporairement le thème de site Boost (Admin => Présentation => Sélecteur de thème)
   `Note : Au redémarrage, le thème RÉCIT V2 va causer un message d'erreur provisoire, le temps que le plugin soit mis à jour avec la branche 4.1. Il faut saisir l'url du serveur à nouveau.`
3. Suivre les directives relatives au changement de branche vers [Moodle 4.1](https://docs.moodle.org/401/en/Git_for_Administrators)
4. Une fois le serveur redémarré, accéder au serveur Moodle afin de terminer le cycle d'installation dans l'interface Moodle
5. Installer les plugins requis pour la branche 4.1 (Plugins du RÉCIT, version 4.1)
6. Restaurer le thème de site RÉCIT Legacy, un thème enfant de RÉCIT V2 (Admin => Présentation => Sélecteur de thème)
7. Valider l'installation en activant la console de déboguage et les message d'erreur (Admin => Développement=> Déboguage)
8. Confirmer le bon fonctionnement des cours et désactiver la console de déboguage



