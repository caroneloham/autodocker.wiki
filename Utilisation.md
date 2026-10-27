# Utiliser AutoDocker

## 1. Composer

Choisissez les services dans le catalogue et renseignez le nom de l’infrastructure. Vous pouvez aussi décrire votre besoin à l’IA lorsque vous avez configuré un fournisseur.

## 2. Vérifier

Relisez les services, réseaux, volumes et paramètres proposés. La vue graphique aide à comprendre leurs connexions. Une génération réussie ne signifie pas que la configuration convient à tous les environnements.

## 3. Exporter

Récupérez les fichiers de l’infrastructure et vérifiez les valeurs à adapter avant de les utiliser sur une machine réelle.

## Choisir l’IA dans l’application locale

Dans **Mon compte**, choisissez Ollama, LM Studio, vLLM ou une API. Lancez votre fournisseur local, indiquez son adresse et le modèle souhaité dans l’interface. Une clé d’API, si nécessaire, reste une donnée privée.

## Connecter Docker

Démarrez Docker Engine ou Docker Desktop, puis utilisez les réglages de **Mon compte** pour connecter le moteur. Docker est nécessaire pour les opérations sur les conteneurs ; il ne l’est pas pour générer des fichiers.

## Continuer dans Docker Tracer

Importez votre Compose dans [l’atelier Docker Tracer](https://autodocker.eu/essai/tracer/) pour travailler sur sa carte et sa configuration. Sa [version locale](https://github.com/caroneloham/docker-tracer) peut se connecter à une installation Docker existante.

Pour les quotas et la configuration de l’essai, voir [la documentation technique](https://github.com/caroneloham/autodocker/blob/main/docs/Essai-public.md).

En cas de problème, consultez le [guide de dépannage](https://github.com/caroneloham/autodocker/wiki/Depannage).
