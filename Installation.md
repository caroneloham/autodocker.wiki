# Installer AutoDocker

## Essayer dans le navigateur

Ouvrez [la démo publique](https://autodocker.eu/essai/). Vous pouvez composer une infrastructure, vérifier sa configuration et exporter ses fichiers. L’IA de la démo est soumise à quota. La gestion d’un hôte Docker appartient à l’application locale.

## Windows x64

1. Ouvrez les [versions publiées](https://github.com/caroneloham/autodocker/releases) et choisissez l’archive Windows de la version voulue.
2. Extrayez **tous** les fichiers du ZIP dans un dossier où vous pouvez écrire.
3. Double-cliquez sur **Lancer AutoDocker.cmd**.
4. Utilisez l’onglet ouvert par le lanceur pour créer votre compte propriétaire.

## Linux x64

1. Téléchargez l’archive Linux depuis les [versions publiées](https://github.com/caroneloham/autodocker/releases).
2. Extrayez-la entièrement et ouvrez un terminal dans le dossier.
3. Lancez `./lancer-autodocker.sh`.
4. Créez votre compte dans l’onglet ouvert par le lanceur.

## Premier lancement

L’application est locale, à l’adresse `http://127.0.0.1:18743`. Utilisez l’ouverture du lanceur : elle initialise l’accès au premier compte. Si vous ne voyez pas le formulaire, relancez le script du même dossier et utilisez le nouvel onglet proposé.

Dans **Mon compte**, connectez votre moteur Docker et choisissez votre fournisseur d’IA. La génération manuelle reste disponible sans Docker et sans IA.

Les comptes, projets et réglages restent dans le dossier extrait. Conservez ce dossier pour garder vos données. Les instructions propres au paquet sont dans son fichier **Lisez-moi.txt**.

En cas de problème, consultez le [guide de dépannage](https://github.com/caroneloham/autodocker/wiki/Depannage).
