# API Automation – Bruno & GitHub Actions

## Présentation du projet

Ce projet a pour objectif de mettre en place une suite de tests automatisés d'API REST avec **Bruno**, puis d'automatiser leur exécution grâce à **GitHub Actions**.

Les tests sont réalisés sur l'API publique [JSONPlaceholder](https://jsonplaceholder.typicode.com/).

Le projet permet de vérifier plusieurs opérations HTTP, de contrôler les réponses de l'API et de générer un rapport HTML consultable dans un navigateur.

## Technologies utilisées

- **Bruno** : création et exécution des tests API.
- **JSONPlaceholder** : API REST utilisée pour les tests.
- **Node.js** : environnement d'exécution.
- **Bruno CLI** : exécution des tests en ligne de commande.
- **Git & GitHub** : gestion du code source.
- **GitHub Actions** : automatisation des tests (CI).
- **HTML** : génération du rapport de tests.

## Structure du projet

```text
API-Automation/
│
├── .github/
│   └── workflows/
│       └── api-tests.yml
│
├── Bruno-Collection/
│   ├── opencollection.yml
│   ├── Posts/
│   ├── Users/
│   └── environments/
│
└── README.md
```

## Tests API réalisés

La collection Bruno contient des tests couvrant plusieurs méthodes HTTP :

| Méthode | Opération testée |
|---|---|
| GET | Récupération des utilisateurs |
| GET | Récupération d'un utilisateur par ID |
| GET | Vérification d'un utilisateur inexistant |
| GET | Récupération des publications |
| GET | Récupération des publications d'un utilisateur |
| POST | Création d'un utilisateur |
| POST | Création d'une publication |
| PUT | Remplacement des informations d'un utilisateur |
| PATCH | Modification partielle d'un utilisateur |
| DELETE | Suppression d'un utilisateur |

Les tests vérifient notamment les codes HTTP, la structure des réponses et les données retournées.

## Exécution des tests en local

### Prérequis

- Node.js
- npm
- Bruno CLI

### Installation de Bruno CLI

```bash
npm install -g @usebruno/cli
```

### Lancer les tests

Depuis le dossier du projet :

```bash
cd Bruno-Collection
bru run --env local
```

Cette commande exécute l'ensemble des requêtes de la collection avec l'environnement `local`.

## Automatisation avec GitHub Actions

Un workflow GitHub Actions est configuré dans :

```
.github/workflows/api-tests.yml
```

Il permet d'automatiser les étapes suivantes :

1. Récupération du dépôt GitHub.
2. Installation de Node.js.
3. Installation de Bruno CLI.
4. Exécution de la collection de tests.
5. Génération du rapport HTML.
6. Publication du rapport comme artefact GitHub Actions.

Le workflow est déclenché lors d'un push sur la branche `main` et lors d'une pull request ciblant cette branche.

## Rapport de tests HTML

À la fin de l'exécution, Bruno génère un fichier :

```
results.html
```

Ce rapport permet de consulter les résultats des tests dans un navigateur et de visualiser les tests réussis ou échoués.

Le rapport est récupérable depuis la section **Artifacts** de l'exécution correspondante dans l'onglet **Actions** du dépôt GitHub.

## Résultats obtenus

Lors d'une exécution réussie de la collection :

- **10 requêtes API** exécutées.
- **39 tests réussis**.
- **0 test échoué**.
- **0 test ignoré**.

## Objectifs pédagogiques


- La conception et l'organisation d'une collection de tests API.
- L'utilisation des méthodes HTTP REST.
- La création d'assertions et la validation des réponses API.
- L'exécution de tests avec Bruno CLI.
- La gestion de versions avec Git et GitHub.
- La mise en place d'un pipeline CI avec GitHub Actions.
- La génération et la consultation d'un rapport HTML.
