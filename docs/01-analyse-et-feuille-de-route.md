# 01 — Analyse du sujet, diagnostic et feuille de route

> Source : `tp_api_outillage.pdf` (« TP API et outillage », 23 janvier 2026, 21 pages, 28 travaux).
> Document rédigé lors de la phase 1 (analyse et préparation). Aucun code n'a encore été écrit.

---

## 1. Diagnostic de l'environnement (vérifié le 2026-12-14)

| Outil | Résultat constaté | Statut |
|---|---|---|
| Java | `java 17.0.12` LTS (Oracle), `javac 17.0.12`, dans `C:\Program Files\Java\jdk-17` | OK (Spring Boot 4 exige Java ≥ 17) |
| `JAVA_HOME` | **non défini** | À traiter (voir §6) |
| Maven | **absent du PATH** (`mvn: command not found`) | Contourné |
| Maven intégré IntelliJ | `Apache Maven 3.9.9` dans `C:\Program Files\JetBrains\IntelliJ IDEA 2024.3.2\plugins\maven\lib\maven3` — fonctionne avec `JAVA_HOME=C:\Program Files\Java\jdk-17` | OK → utilisé |
| Encodage par défaut de la JVM | `platform encoding: Cp1252` | À neutraliser dans les `pom.xml` (UTF-8) |
| Dépôt Maven local `~/.m2/repository` | présent, **aucun** `fr/cours/...` (prérequis du Travail 17 respecté) | OK |
| Git | `git version 2.47.0.windows.2` | OK |
| Git `user.email` (global) | défini | OK |
| Git `user.name` (global) | **non défini** | À définir **localement** au dépôt (à me fournir) |
| Git `core.editor` | non défini | À définir localement (le PDF écrit `user.editor`, c'est une coquille : la vraie clé est `core.editor`) |
| Git `core.autocrlf` | `true` au niveau **système** | Neutralisé par `.gitattributes` (`eol=lf`) + `core.autocrlf=input` en local |
| GitHub CLI | `gh 2.106.1`, connecté au compte `wiiissalbel-bot`, scopes `repo`, `workflow` | OK |
| Dépôt `wiiissalbel-bot/ferroviaire-tp` | **n'existe pas** | OK (création plus tard, avec ton accord) |
| IntelliJ IDEA | `2024.3.2` installé | OK (configuration UTF-8/LF/4 espaces portée par `.editorconfig`) |

Commande Maven utilisée par l'assistant (sans toucher à ta configuration globale) :

```bash
JAVA_HOME="C:/Program Files/Java/jdk-17" \
  "C:/Program Files/JetBrains/IntelliJ IDEA 2024.3.2/plugins/maven/lib/maven3/bin/mvn" <goals>
```

Dans IntelliJ, la fenêtre Maven utilise ce même Maven intégré : aucune installation n'est nécessaire.

---

## 2. Analyse du sujet

### 2.1 Domaine métier (section 1 du PDF)

- **Réseau** = des **gares** reliées par des **chemins de fer**. Deux gares sont reliées soit directement, soit par une succession de chemins de fer, chacun avec **sa propre distance**.
- Un **chemin de fer** = une ou plusieurs **voies**.
- Une **voie** = des rails où les trains circulent **dans un sens unique** à un instant donné, avec une **vitesse maximale**.
- Un **aiguillage** = une jonction entre deux voies, qui permet de changer de voie.
- Un **train** = TER ou TGV, **vitesse maximale**, identifié par un **matricule**, composé de **wagons** ; chaque wagon a des **places** côté **fenêtre** ou côté **couloir**.
- Un **usager** effectue un **trajet** : il doit connaître la gare, le **quai** et l'**heure de départ**, le **train** et la gare d'arrivée ; l'application **calcule la durée**.

### 2.2 Cas d'utilisation (figure 1)

| Acteur | Cas d'utilisation |
|---|---|
| **Cartographe** | gérer réseau → gérer gare (créer / modifier / supprimer) ; gérer un chemin de fer (créer, modifier, supprimer, associer chemins de fer, associer chemin de fer et gare) qui **inclut** gérer voie et **calculer distance** |
| **Gérant des trajets** | gérer trajets (inclut **calculer temps trajet**) ; créer trajet (inclut modifier trajet) ; modifier trajet (associer / supprimer train, gare, chemin de fer du trajet) ; supprimer trajet ; **chercher trajet** |
| **Gérant des trains** | gérer parc de trains : créer train, modifier train (étendu par **gérer wagon**), supprimer train |
| **Usager** | **chercher trajet**, **réserver trajet**, **annuler réservation** |

> La figure contient deux fois « supprimer gare » : l'une des deux correspond manifestement à « créer gare ».

### 2.3 Architectures (figures 2 et 3)

- **Physique** : un serveur applicatif + une base de données ; des postes gestionnaires et usagers (navigateurs) ; un serveur de sources/versions (Git) relié aux postes développeurs.
- **Applicative** :
  - **Bibliothèque** `cartographie-lib` (module cartographie), utilisée par le **module trajets** de l'application gestionnaire.
  - **Application gestionnaire** `gestion-app` : module trajets + module trains ; elle sert l'**IHM gestionnaires** (Thymeleaf).
  - **Application usager** `usager-app` : module usager ; elle sert l'**IHM usager** et appelle l'application gestionnaire **en REST**.
  - L'IHM usager ne parle **jamais** directement à `gestion-app`.

### 2.4 Scénarios d'utilisation

1. Le cartographe ajoute une gare (B) avec **1 quai**, puis lui associe **deux chemins de fer** : l'un avec **1 voie**, l'autre avec **2 voies**.
2. Le gérant des trains ajoute un **TER à 3 wagons** : 2 × 20 places + 1 × 30 places (soit 70 places).
3. Le gérant des trajets associe ce train à ces voies par un **trajet A → B → C**.
4. L'usager 1 réserve **C → B**, l'usager 2 réserve **C → A** au même horaire de départ : les deux sont **dans le même train sur la section C–B**.

**Incohérence du sujet à trancher** : le trajet du scénario 3 va de A vers C, alors que les réservations du scénario 4 partent de C. Interprétation proposée : comme les voies sont à sens unique, le gérant crée le trajet A → B → C **et** son trajet retour C → B → A (sur les voies de sens opposé, ou sur la voie unique utilisée en alternance). Le scénario 4 porte sur le trajet retour. Le test automatisé vérifiera :
- les deux réservations portent sur le **même trajet** (même train) ;
- elles se chevauchent sur la section C–B, donc elles reçoivent **deux places différentes** ;
- les places restantes diminuent de 2 sur C–B et de 1 sur B–A.

### 2.5 Règle de disponibilité des places (déduite du scénario 4)

Un trajet est une suite ordonnée d'étapes `e0, e1, …, en`. Une réservation occupe une place sur le segment `[ordreDépart, ordreArrivée[`.
Une place est **libre** pour `[d, a[` si, pour toute réservation **confirmée** `r` sur la même place et le même trajet : `r.a ≤ d` **ou** `r.d ≥ a`.
Conséquence : un usager A → B et un autre B → C **peuvent** avoir la même place, ce qui est le comportement réel d'un train.

### 2.6 Calcul des distances et durées

- **Distance** d'un itinéraire = somme des distances des chemins de fer traversés (calculée dans `cartographie-lib`).
- **Durée** d'un tronçon = distance / vitesse effective, avec vitesse effective = `min(vitesse max du train, vitesse max de la voie)`.
- Lors de la création d'un trajet, le gérant fournit l'heure de départ et la durée d'arrêt en gare. Les heures d'arrivée et de départ de chaque étape sont **calculées**. L'usager voit alors la durée = heure d'arrivée − heure de départ.

---

## 3. Analyse des 28 travaux

| N° | Intitulé | Ce qu'il faut produire | Point d'attention |
|---|---|---|---|
| 1 | Diagramme de classe MVC | Diagrammes de classes mettant en avant les interactions entre composants | → `docs/02-conception-uml.md` |
| 2 | Définition des API | API Java de `cartographie-lib` + spécification **OpenAPI** usager ↔ gestionnaire (Apicurito / Swagger Editor) | Le nom de fichier attendu au Travail 20 est `openapi-spec-ferroviaire.json` |
| 3 | Installer et configurer git et maven | `git config user.name/email/editor`, Maven opérationnel | Maven : version IntelliJ ; config Git **locale** |
| 4 | Installer et configurer l'IDE | IntelliJ : UTF-8, LF, 4 espaces | Porté par `.editorconfig` + réglages IDE à vérifier |
| 5 | Générer 3 projets vides | `mvn archetype:generate … maven-archetype-quickstart 1.5` ×3 | groupId `fr.cours.info.tp.ferroviaire` |
| 6 | Initialiser les dépôts git | `git init` dans chaque projet + dépôt nu `repo_dist_git` (`git init --bare`) + `git remote add origin` | Voir la décision Git en §5 |
| 7 | Ouvrir et compiler dans l'IDE | `clean` + `test` dans IntelliJ | Je ferai aussi l'exécution en ligne de commande pour te montrer le résultat |
| 8 | Pousser cartographie-lib | `add / status / commit / push -u origin master` | Pousse volontairement `target/` (erreur pédagogique) |
| 9 | Nettoyer + `.gitignore` | `git rm -r target .idea .mvn`, `git checkout HEAD~1 -- .idea .mvn`, `git reset HEAD`, `.gitignore` | `.idea`/`.mvn` n'existeront que si IntelliJ a ouvert le projet |
| 10 | Supprimer App, créer Gare | Supprimer `App`/`AppTest`, créer `…cartographie.models.Gare` vide, compiler, commit, push | Suppression demandée par le sujet → je te demanderai confirmation |
| 11 | Cloner le projet | `git clone repo_dist_git cartographie-lib-collab` | Clone placé **dans** le dossier de travail |
| 12 | Modifier un même fichier à deux | `nom` (collab) puis `nombreQuais` (initial) → push refusé → `git pull` → CONFLICT | Conflit volontaire |
| 13 | Résolution d'un conflit | Fusion manuelle, compilation, commit de merge, push, `git log --all --graph` | |
| 14 | Javadoc avec maven | Javadoc sur `Gare` + `maven-javadoc-plugin 3.12.0`, `mvn package`, ouvrir `target/reports/apidocs/index.html` | |
| 15 | Plateforme collaborative | Créer le(s) dépôt(s) GitHub, `git remote set-url origin`, pousser | **Nécessite ton autorisation** (création + push) |
| 16 | Branches | Branche à ton nom, développement de `cartographie-lib` (TDD), fusions sur master | Aucun push sur master sans ton accord explicite |
| 17 | Installer cartographie-lib | Vérifier l'absence dans `~/.m2`, `mvn install`, vérifier la présence | |
| 18 | Intégrer cartographie-lib | Dépendance `cartographie-lib 1.0-SNAPSHOT` dans `gestion-app` | |
| 19 | Utiliser l'API cartographie | Scénario 1 dans le `main` de `gestion-app` | Le `main` sera remplacé au Travail 21 → le scénario passera dans un test |
| 20 | Générer le code REST | Spec dans `src/main/resources/openapi/`, `openapi-generator-maven-plugin 7.15.0`, parent Spring Boot **4.0.0**, dépendances web / swagger / validation | Option `springApiVersion` à vérifier (§6) |
| 21 | Web-service Spring | `@SpringBootApplication`, `TrainService.creer` + test `creer_matricule_ok`, `TrainController` → `GET /train/consulter?matricule=1234` | |
| 22 | Base de données | H2 + `spring-boot-h2console` + `spring-boot-starter-data-jpa`, `application.properties` | |
| 23 | Entity + repository | `bdd.models.GareDAO`, `bdd.repositories.GareRepository`, `data.sql`, console `/h2` | |
| 24 | Table Train + repository | `TrainDAO`, `findByMatricule`, injection par constructeur, Mockito 5.21.0, `rechercher` | Discussion final/constructeur à expliquer |
| 25 | Affichage web d'un train | Thymeleaf, `config.AppConfig`, `WEB-INF/templates/ihm_train.html`, `TrainViewController` → `/ihm/train` | Le fichier de config « fourni par l'enseignant » n'est pas dans le PDF → je l'écrirai (§6) |
| 26 | Autres composants gestionnaire | Gares, chemins de fer, voies, aiguillages, trains, wagons, places, trajets, réservations (REST + IHM) | Plus gros travail : découpé en sous-étapes |
| 27 | Appel REST avec Spring | Configurer `usager-app` (Spring Boot), contrôleur qui appelle `train/consulter` | `RestClient` (Spring 7) |
| 28 | Développer l'application usager | Recherche, horaires, réservation, annulation, scénario 4 | |

### Livrables obligatoires identifiés

1. Diagramme(s) de classes MVC (Travail 1).
2. API de `cartographie-lib` + spécification OpenAPI `openapi-spec-ferroviaire.json` (Travail 2).
3. Trois projets Maven `cartographie-lib`, `gestion-app`, `usager-app` (groupId `fr.cours.info.tp.ferroviaire`).
4. L'historique Git qui démontre les travaux 8 à 16 (commits, `.gitignore`, conflit résolu, branche personnelle).
5. Javadoc générée.
6. `gestion-app` : API REST, H2/JPA, IHM Thymeleaf.
7. `usager-app` : client REST + IHM usager.
8. Dépôt GitHub **public** `ferroviaire-tp`, avec un lien à remettre sur UMTICE.

---

## 4. Feuille de route (chaque ★ = point de validation avec toi)

| Étape | Travaux | Contenu | Vérification |
|---|---|---|---|
| **P1** Analyse et conception | 1, 2 | Ce document, UML, API, OpenAPI | Relecture ★ |
| **P2.a** Environnement | 3, 4 | Config Git **locale** (`user.name`, `core.editor`, `core.autocrlf=input`), vérification IntelliJ | `git config --local -l` ★ |
| **P2.b** Projets vides | 5, 7 | 3 × `archetype:generate`, puis `mvn clean test` sur chacun | BUILD SUCCESS ×3 ★ |
| **P2.c** Dépôts | 6 | `git init` ×3, dépôt nu local, remote | `git remote -v` ★ |
| **P3.a** Git pédagogique | 8 → 13 | Push, nettoyage, `.gitignore`, `Gare`, clone collab, conflit, merge | `git log --all --graph` ★ |
| **P3.b** Javadoc | 14 | Plugin javadoc, `mvn package` | `apidocs/index.html` ★ |
| **P3.c** GitHub | 15 | Création du dépôt **public** + premier push | **Autorisation explicite** ★ |
| **P3.d** Cartographie (TDD) | 16 | Branche perso ; `Gare`, `CheminDeFer`, `Voie`, `Aiguillage`, `Reseau`, `Itineraire`, distances, vitesses, Javadoc | `mvn test` ★ (plusieurs sous-étapes) |
| **P4.a** Intégration | 17 → 19 | `mvn install`, dépendance, scénario 1 | `~/.m2` + exécution ★ |
| **P4.b** REST | 20, 21 | OpenAPI Generator, Spring Boot 4, `TrainService`, `TrainController` | `curl /train/consulter` ★ |
| **P4.c** Persistance | 22 → 24 | H2, `GareDAO`, `TrainDAO`, repositories, Mockito | console H2 + tests ★ |
| **P4.d** Vue | 25 | Thymeleaf `/ihm/train` | page dans le navigateur ★ |
| **P4.e** Gestionnaire complet | 26 | Réseau → trains/wagons/places → trajets (calcul horaires) → réservations (disponibilité) → IHM | Tests + REST + IHM ★ (une validation par module) |
| **P5.a** Client REST | 27 | `usager-app` Spring Boot + `RestClient` → `train/consulter` | appel réel ★ |
| **P5.b** Application usager | 28 | Recherche, horaires, réservation, annulation | Scénario 4 de bout en bout ★ |
| **P6** Livraison | — | Build des 3 projets, tests, README, vérification des secrets, push final, lien public | ★ |

---

## 5. Structure finale prévue

```
API_et_OUTILLAGE/                       ← racine du dépôt GitHub « ferroviaire-tp »
├── .editorconfig  .gitattributes  .gitignore
├── README.md                           ← (phase 6)
├── TP-PROGRESS.md
├── docs/
│   ├── 01-analyse-et-feuille-de-route.md
│   ├── 02-conception-uml.md
│   ├── 03-specification-api.md
│   ├── api/openapi-spec-ferroviaire.json
│   └── uml/diagrammes.html
├── cartographie-lib/                   ← bibliothèque (jar)
│   ├── pom.xml
│   └── src/main/java/fr/cours/info/tp/ferroviaire/cartographie/
│       ├── models/      Gare, CheminDeFer, Voie, Aiguillage, SensCirculation, Itineraire
│       ├── Reseau.java  (façade de l'API)
│       └── CartographieException.java
├── gestion-app/                        ← Spring Boot : REST + IHM gestionnaires + H2
│   ├── pom.xml   (dépend de cartographie-lib 1.0-SNAPSHOT)
│   └── src/main/
│       ├── java/fr/cours/info/tp/ferroviaire/
│       │   ├── App.java
│       │   ├── config/AppConfig.java
│       │   ├── bdd/models/        *DAO
│       │   ├── bdd/repositories/  *Repository
│       │   └── gestion/{services,controllers,controllers/ihm,mappers}/
│       └── resources/
│           ├── application.properties, data.sql
│           ├── openapi/openapi-spec-ferroviaire.json
│           └── WEB-INF/templates/ihm_*.html
├── usager-app/                         ← Spring Boot : IHM usager + client REST (port 8081)
│   ├── pom.xml   (client généré depuis la même spec)
│   └── src/main/…/usager/{config,controllers,services}/  + templates
└── tp_api_outillage.pdf                ← conservé, exclu du dépôt (proposition)
```

### Décision Git à valider (travaux 6, 11 et 15)

Le sujet demande un `git init` **par projet**, un dépôt nu local `repo_dist_git` et un clone `cartographie-lib-collab`. Tu veux en plus **un seul** dépôt GitHub `ferroviaire-tp` qui contient les 3 projets. Proposition :

1. **Travaux 6 à 14** réalisés **à la lettre** : `cartographie-lib/` a son propre `.git`, avec pour remote `_git-local/repo_dist_git` (dépôt nu), et le clone `_git-local/cartographie-lib-collab`. Le dossier `_git-local/` reste dans ton dossier de travail et sera exclu du dépôt GitHub.
2. **Travail 15** : création du dépôt racine (monorepo). L'historique de `cartographie-lib` (commits, conflit, merge) est **importé** avec `git subtree add --prefix=cartographie-lib`, ce qui conserve toute la trace des travaux 8 à 13 sur GitHub. Cela demande de **renommer** (pas de supprimer) l'ancien dossier local : je te demanderai l'accord à ce moment-là.
3. `gestion-app` et `usager-app` sont développés directement dans le monorepo, puisque le sujet ne leur demande aucun exercice Git particulier. Le `git init` du Travail 6 sera tout de même montré pour eux.

---

## 6. Problèmes techniques identifiés

| # | Problème | Impact | Proposition |
|---|---|---|---|
| 1 | Maven absent du PATH, `JAVA_HOME` non défini | Le Maven en ligne de commande ne fonctionne pas en l'état | J'utilise le Maven 3.9.9 d'IntelliJ avec un `JAVA_HOME` passé **uniquement** à la commande. Aucune variable globale n'est modifiée sans ton accord |
| 2 | JVM en `Cp1252` | Risque d'accents corrompus | `project.build.sourceEncoding=UTF-8` dans les poms (déjà fourni par l'archétype 1.5, à vérifier) |
| 3 | `core.autocrlf=true` (système) | Commits en CRLF | `.gitattributes eol=lf` (créé) + `git config --local core.autocrlf input` |
| 4 | `user.name` non configuré | Commits impossibles ou anonymes | À configurer **localement** : **quel nom veux-tu ?** |
| 5 | Coquille du PDF : `git config user.editor` | La clé n'a aucun effet | Utiliser `core.editor` (par ex. Notepad++ ou `notepad`) |
| 6 | Spring Boot **4.0.0** + openapi-generator **7.15.0** + `springApiVersion` | **Testé en phase 1** (CLI 7.15.0, dans le dossier temporaire) : l'option `springApiVersion` **n'existe pas** en 7.15.0 et est ignorée sans erreur (`config-help` ne propose que `useSpringBoot3`). Avec `interfaceOnly=true` et `useJakartaEe=true`, le code généré utilise bien `jakarta.*`, contient `TrainApi.PATH_CONSULTER_TRAIN` et initialise `wagons` à une liste vide | Garder la configuration du sujet. La compilation réelle avec Boot 4 sera vérifiée au Travail 20 ; en cas d'échec, je t'explique l'erreur **avant** de changer une version. Ajouter `apiPackage`/`modelPackage` en `fr.cours.info.tp.ferroviaire.gestion.api` pour que le `scanBasePackages` du sujet trouve tout |
| 7 | Spring Boot 4 : `spring-boot-starter-web` renommé `spring-boot-starter-webmvc` (l'ancien nom est déprécié mais encore disponible) | Simple avertissement possible | Garder les noms du sujet ; signaler si Maven les refuse |
| 8 | Configuration Thymeleaf « fournie par l'enseignant » absente du PDF | Le Travail 25 n'est pas reproductible tel quel | Écrire un `AppConfig` équivalent (`SpringResourceTemplateResolver` avec le préfixe `classpath:/WEB-INF/templates/`) |
| 9 | `data.sql` avec `id = 0` et `GenerationType.AUTO` | Collision possible entre la séquence Hibernate et les ids insérés | Utiliser des ids négatifs ou élevés dans `data.sql`, ou `IDENTITY` ; je montrerai le problème |
| 10 | Incohérence des scénarios 3 et 4 (A → C contre C → A) | Interprétation | Trajet aller + trajet retour (§2.4) |
| 11 | IntelliJ 2024.3.2 est antérieur à Spring Boot 4 | Le support Maven/Java fonctionne ; l'assistance Spring peut être partielle | Sans impact sur le build |
| 12 | Le PDF contient le travail de l'enseignant | Droits d'auteur sur un dépôt public | Proposition : **ne pas publier** le PDF (`.gitignore`) |
