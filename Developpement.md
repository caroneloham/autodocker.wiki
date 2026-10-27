# Développer AutoDocker

Le [guide du dépôt](https://github.com/caroneloham/autodocker/blob/main/docs/Developper.md) contient les prérequis Go, commandes de test et scripts de lancement local.

```sh
git clone https://github.com/caroneloham/autodocker.git
cd autodocker
go test ./...
go build -o autodocker .
```

## Application locale et serveur public

L’application locale et le serveur `cmd/trial` ont des périmètres distincts. Pour assembler l’essai avec l’atelier Docker Tracer, utilisez le [guide de construction et d’hébergement](https://github.com/caroneloham/autodocker/blob/main/docs/Essai-public.md).

Les deux dépôts doivent être placés côte à côte pour cette construction. Les clés de fournisseur et fichiers d’état ne doivent pas être ajoutés au dépôt.

## Contribuer

Consultez [CONTRIBUTING.md](https://github.com/caroneloham/autodocker/blob/main/CONTRIBUTING.md). Une issue convient pour une idée ou un bug ordinaire ; une vulnérabilité doit passer par le [canal privé](https://github.com/caroneloham/autodocker/security/advisories/new).
