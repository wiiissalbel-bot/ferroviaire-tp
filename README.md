# TP API et outillage — Un réseau ferroviaire

Application de gestion d'un réseau ferroviaire et de ses trains, réalisée dans le cadre du TP « API et outillage » (sujet du 23 janvier 2026, 28 travaux).

> **État : travail en cours, publication intermédiaire.** Seule la base du projet existe à ce stade : conception et projets Maven vides. Les fonctionnalités ne sont **pas** encore développées.
> L'avancement détaillé et honnête, travail par travail, se trouve dans [`TP-PROGRESS.md`](TP-PROGRESS.md) : **3 / 28 travaux terminés et vérifiés**.

## Architecture (imposée par le sujet)

Trois projets Maven distincts, groupId `fr.cours.info.tp.ferroviaire` :

| Projet | Rôle | État |
|---|---|---|
| [`cartographie-lib/`](cartographie-lib) | Bibliothèque Java : gares, chemins de fer, voies, aiguillages, distances | Projet vide généré (Travail 5) |
| [`gestion-app/`](gestion-app) | Application gestionnaire : trains, trajets, API REST, H2/JPA, IHM Thymeleaf | Projet vide généré (Travail 5) |
| [`usager-app/`](usager-app) | Application usager : recherche, réservation, appels REST vers `gestion-app` | Projet vide généré (Travail 5) |

Versions : Java 17, Maven 3.9.9, archétype `maven-archetype-quickstart` 1.5, JUnit 5.11.0. Spring Boot 4.0.0 et OpenAPI Generator 7.15.0 viendront aux travaux 20 et suivants.

## Documents de conception

- [Analyse du sujet, diagnostic et feuille de route](docs/01-analyse-et-feuille-de-route.md)
- [Diagrammes de classes MVC (Travail 1)](docs/02-conception-uml.md), affichés directement par GitHub ([version HTML](docs/uml/diagrammes.html))
- [Définition des API (Travail 2)](docs/03-specification-api.md) et [spécification OpenAPI](docs/api/openapi-spec-ferroviaire.json)

Les travaux 1 et 2 sont produits et vérifiés techniquement (rendu des diagrammes, validation de la spécification par OpenAPI Generator 7.15.0), mais ils sont encore **en attente de validation** de l'étudiante.

## Construire un projet

```bash
cd cartographie-lib    # ou gestion-app, usager-app
mvn clean test
```

## Ce que contient ce dépôt et pourquoi

Localement, chacun des trois projets possède **son propre dépôt Git**, comme le demande le Travail 6. Il y a aussi un dépôt « distant » local `repo_dist_git` destiné aux exercices Git des travaux 8 à 13. Pour fournir un lien unique et consultable, cette publication est construite à partir d'une liste explicite de fichiers, **sans modifier** ces dépôts locaux.

Volontairement **non publiés** :
- `target/` : fichiers compilés ;
- `.idea/` : configuration personnelle de l'IDE ;
- `.mvn/` : configuration Maven locale ; le sujet (Travail 9) demande de ne pas la versionner ;
- les dépôts Git locaux et `repo_dist_git` ;
- le sujet PDF de l'enseignant.

Les fins de ligne sont normalisées en LF (`.gitattributes`). L'indentation est de 4 espaces (`.editorconfig`).
