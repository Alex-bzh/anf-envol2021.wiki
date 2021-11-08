# Installation de l’environnement de travail

Vous trouverez ci-dessous les informations essentielles pour installer et configurer votre environnement de travail.

## Git

Il s’agit d’un logiciel de versionnage qui permet notamment de récupérer le dépôt des sources. L’installation du *package* depuis le [site officiel](https://git-scm.com/downloads) mettra à disposition la commande `git`.

## Node.js

Vérifiez la version de *Node.js* installée sur votre système avec la commande :

```shell
node --version
```

Si *Node.js* est absent ou si vous disposez d’une version inférieure à 14.x, mettez-le à jour ou téléchargez un *package* à jour sur [le site de *Node.js*](https://nodejs.org/).

L’installation de *Node.js* mettra à disposition deux utilitaires : `node` pour exécuter des scripts *Node.js* et `npm` (*Node Package Manager*) pour gérer les extensions.

## MySQL (ou MariaDB)

### MacOs

```
brew install mariadb
```