# Lisière — distribution officielle

Ce dépôt public contient uniquement les fichiers distribués de Lisière :

- les programmes d'installation Windows et les APK Android, publiés comme fichiers des « Releases » ;
- les manifestes signés par l'éditeur et les notes de version ;
- l'index signé de chaque canal de distribution (`canaux/production.json`, `canaux/test.json`).

Il ne contient aucun code source. Les applications Lisière vérifient la signature de l'éditeur (ECDSA P-256) et l'empreinte SHA-256
de chaque fichier avant toute installation : un fichier modifié, une version retirée ou une version plus ancienne sont refusés.
