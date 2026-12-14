# TP-PROGRESS — TP API et outillage : un réseau ferroviaire

Convention :
- `[ ]` = non réalisé, partiellement réalisé ou **non vérifié**
- `[x]` = complètement réalisé **ET** vérifié (commande exécutée, résultat constaté)
- Les livrables de conception (travaux 1 et 2) ne sont cochés qu'après **validation explicite** de l'étudiante.

Dernière mise à jour : 2026-12-14. Phase 1 : documents produits, **validation explicite en attente**. Phase 2 : réalisée, vérifications IntelliJ (travaux 4 et 7) **en cours par l'étudiante**. Phase 3 : non commencée (en attente d'autorisation).

Documents de référence : [analyse et feuille de route](docs/01-analyse-et-feuille-de-route.md) · [UML](docs/02-conception-uml.md) · [API](docs/03-specification-api.md)

---

## Synthèse

| Phase | Travaux | Réalisés et vérifiés |
|---|---|---|
| 1. Analyse et conception | 1–2 | 0 / 2 (produits et vérifiés techniquement ; validation explicite en attente) |
| 2. Environnement et projets | 3–7 | 3 / 5 (4 et 7 : vérifications IntelliJ par l'étudiante) |
| 3. cartographie-lib et Git | 8–16 | 0 / 9 |
| 4. gestion-app | 17–26 | 0 / 10 |
| 5. usager-app | 27–28 | 0 / 2 |
| **Total** | | **3 / 28** |

---

## Phase 1 — Analyse et conception

### [ ] Travail n°1 — Diagrammes de classes MVC
- **État** : proposé. 6 diagrammes Mermaid : vue d'ensemble, cartographie-lib, MVC gestion-app, entités JPA, MVC usager-app, séquence de réservation.
- **Fichiers** : `docs/02-conception-uml.md`, `docs/uml/diagrammes.html`
- **Tests exécutés** : analyse et rendu de chaque diagramme par Mermaid 11 dans Edge headless ; vérification de l'unicité des ids SVG ; capture d'écran.
- **Résultats** : 6/6 diagrammes rendus sans erreur. Une collision d'ids SVG a été trouvée puis corrigée (rendu séquentiel avec ids uniques).
- **Prochaine action** : validation explicite par l'étudiante.

### [ ] Travail n°2 — Définition des API
- **État** : proposé. API Java de cartographie-lib et spécification OpenAPI 3.0.3 (9 opérations, 4 tags).
- **Fichiers** : `docs/03-specification-api.md`, `docs/api/openapi-spec-ferroviaire.json`
- **Tests exécutés** : `openapi-generator-cli 7.15.0 validate --recommend` ; génération d'essai `-g spring --library spring-boot` avec les options du Travail 20 (dans le dossier temporaire).
- **Résultats** : « No validation issues detected ». Génération OK : 4 interfaces `*Api` et 14 modèles. `PATH_CONSULTER_TRAIN` est présent. L'option `springApiVersion` est ignorée par la 7.15.0 (voir problème n°6).
- **Prochaine action** : validation explicite par l'étudiante, puis copie dans `gestion-app/src/main/resources/openapi/` au Travail 20.

## Phase 2 — Environnement et projets Maven

### [x] Travail n°3 — Installer et configurer git et maven
- **État** : terminé. Maven 3.9.9 (intégré à IntelliJ) + JDK 17 opérationnels. Git configuré **en local** (`git config --local`) dans les 3 dépôts : `user.name=Wissal Belhouane`, `core.editor=idea64.exe --wait` (le PDF écrit `user.editor`, c'est une coquille), `core.autocrlf=input`, `core.eol=lf`. `user.email` : valeur globale existante conservée, non modifiée. Configurations globale et système **non modifiées**.
- **Fichiers** : `*/.git/config` (sections locales), `.gitattributes`
- **Tests exécutés** : `git config --show-origin --get user.name` (origine `.git/config` ×3), `git config --local --list`, `git config --global --list` (inchangé), `mvn -version`
- **Résultats** : conforme.

### [ ] Travail n°4 — Installer et configurer l'IDE
- **État** : IntelliJ IDEA 2024.3.2 en service ; les 3 projets sont importés. `.editorconfig` (UTF-8, LF, 4 espaces) est à la racine et s'applique aux 3 projets. `encodings.xml` = UTF-8. JDK du projet corrigé de 23 à **17** dans les 3 `.idea/misc.xml` (IntelliJ avait choisi par défaut le `openjdk-23`).
- **Vérification 2026-12-14 (lecture des fichiers de configuration, pas de l'interface)** : aucun `.idea/codeStyles/` dans les projets, aucun schéma global personnalisé (`codestyles/`, `code.style.schemes.xml` absents) → IntelliJ utilise le schéma intégré « Default ». Les valeurs Java de ce schéma (tab 4, indent 4, **continuation 8**, tabulations non utilisées) sont **déduites** de la documentation d'IntelliJ, pas lues à l'écran. `.editorconfig` impose espaces + indent 4 (+ tab 4 par défaut), mais **ne règle pas** l'indentation de continuation.
- **Écart** : continuation indent probablement **8**, alors que 4 est attendu. Correction possible, **non appliquée** (aucune modification autorisée) : ajouter `ij_continuation_indent_size = 4` dans `.editorconfig` (projet uniquement).
- **Manque** : confirmation visuelle par l'étudiante (*Settings → Editor → Code Style → Java*), et décision sur la continuation.
- **Prochaine action** : confirmation de l'étudiante.

### [x] Travail n°5 — Générer les 3 projets vides (`archetype:generate`)
- **Fichiers** : `cartographie-lib/`, `gestion-app/`, `usager-app/` (`pom.xml`, `App.java`, `AppTest.java`, `.mvn/`)
- **Tests exécutés** : commande exacte du PDF, ×3, l'une après l'autre ; `diff` des poms ; `mvn dependency:tree` ×3
- **Résultats** : BUILD SUCCESS ×3. groupId `fr.cours.info.tp.ferroviaire`, version `1.0-SNAPSHOT`, Java 17 (`maven.compiler.release`), UTF-8, JUnit 5.11.0. Dépendances résolues (junit-jupiter-api et junit-jupiter-params 5.11.0, portée test).

### [x] Travail n°6 — Initialiser les dépôts git (+ dépôt nu `repo_dist_git`)
- **Fichiers** : `*/.git` ×3, `_git-local/repo_dist_git` (dépôt nu)
- **Tests exécutés** : `git init` ×3, `git init --bare`, `git remote add origin …` (cartographie-lib), `git remote -v`, `git status`
- **Résultats** : branche `master`, 0 commit dans les 3 dépôts. `origin` (fetch/push) → `_git-local/repo_dist_git` pour cartographie-lib uniquement, comme le demande le PDF.

### [ ] Travail n°7 — Ouvrir et compiler les projets dans l'IDE
- **État** : les 3 projets ont été ouverts dans IntelliJ, un par un, dans la même fenêtre. L'import Maven est vérifié sur le disque (`.idea/misc.xml` → `MavenProjectsManager`, `vcs.xml` → Git, JDK 17). `mvn clean test` a été exécuté en **ligne de commande** pour les 3 : BUILD SUCCESS, 1 test réussi par projet.
- **Manque** : le PDF demande de lancer *clean* + *test* **depuis le panneau Maven d'IntelliJ** (bouton ▶). Je ne peux pas cliquer dans l'IDE.
- **Vérification 2026-12-14 (TERMINAL, pas l'IDE)** : `mvn clean` puis `mvn test`, séparément, pour chacun des 3 projets → BUILD SUCCESS ×6, 1/1 test réussi par projet, aucune erreur ni aucun avertissement. Côté IntelliJ, seuls l'import et la résolution des dépendances sont attestés (`idea.log`). **Aucune exécution Maven depuis l'IDE** n'a été trouvée (ni configuration d'exécution, ni rapport de test à une autre heure).
- **Prochaine action** : l'étudiante lance Lifecycle → clean + test **dans IntelliJ** pour chacun des 3 projets et confirme le résultat.

## Phase 3 — Bibliothèque cartographie-lib et Git

### [ ] Travail n°8 — Pousser cartographie-lib sur le dépôt distant (local)
### [ ] Travail n°9 — Nettoyer le dépôt et ajouter `.gitignore`
### [ ] Travail n°10 — Supprimer App, créer la classe Gare
### [ ] Travail n°11 — Cloner le projet (`cartographie-lib-collab`)
### [ ] Travail n°12 — Modifier le même fichier à deux (conflit volontaire)
### [ ] Travail n°13 — Résoudre le conflit
### [ ] Travail n°14 — Javadoc avec maven (`maven-javadoc-plugin 3.12.0`)
### [ ] Travail n°15 — Plateforme collaborative (GitHub, dépôt public `ferroviaire-tp`) — **autorisation requise**
### [ ] Travail n°16 — Branches + développement de cartographie-lib (Gare, CheminDeFer, Voie, Aiguillage, Reseau, distances, vitesses, tests)

## Phase 4 — Application gestionnaire gestion-app

### [ ] Travail n°17 — Construire et installer cartographie-lib (`mvn install`)
### [ ] Travail n°18 — Intégrer cartographie-lib à gestion-app
### [ ] Travail n°19 — Utiliser l'API cartographie (scénario 1)
### [ ] Travail n°20 — Générer le code REST (OpenAPI Generator 7.15.0, Spring Boot 4.0.0)
### [ ] Travail n°21 — Web-service Spring (`TrainService`, `TrainController`, `/train/consulter`)
### [ ] Travail n°22 — Configurer H2
### [ ] Travail n°23 — Entity `GareDAO` + `GareRepository` + `data.sql`
### [ ] Travail n°24 — `TrainDAO`, `findByMatricule`, injection par constructeur, Mockito
### [ ] Travail n°25 — Affichage web d'un train (Thymeleaf, `/ihm/train`)
### [ ] Travail n°26 — Autres composants (réseau, trains/wagons/places, trajets, réservations)

## Phase 5 — Application usager usager-app

### [ ] Travail n°27 — Appel REST avec Spring (`train/consulter`)
### [ ] Travail n°28 — Application usager (recherche, horaires, réservation, annulation, scénario 4)

## Phase 6 — Livraison (hors numérotation)

- [ ] Build des 3 projets et tests au vert
- [ ] Scénarios 1 à 4 testés de bout en bout
- [ ] README.md
- [ ] Vérification de l'absence de secrets
- [ ] Dépôt GitHub public et lien UMTICE

---

## Journal

| Date | Étape | Résultat |
|---|---|---|
| 2026-12-14 | Phase 1 : lecture du PDF (21 p., 3 figures), diagnostic de l'environnement | OK — Maven via IntelliJ, `user.name` manquant |
| 2026-12-14 | Phase 1 : UML (6 diagrammes) | Rendu vérifié ; bug d'ids SVG corrigé |
| 2026-12-14 | Phase 1 : OpenAPI | Validée par openapi-generator 7.15.0 ; `springApiVersion` non supportée (sans blocage) |
| 2026-12-14 | Phase 2 : 3 × archetype:generate + git init (config locale) + mvn clean test | BUILD SUCCESS ×3, 3/3 tests OK, 0 commit |
| 2026-12-14 | Phase 2 : import dans IntelliJ | 3/3 projets reconnus comme Maven + Git ; JDK 23 → 17 corrigé |
| 2026-12-14 | Travail 3 : `user.name` local ×3 | OK, global inchangé, 0 commit |
| 2026-12-14 | Travaux 1 et 2 | Repassés en `[ ]` : validation explicite demandée par l'étudiante |
| 2026-12-14 | Travail 4 : lecture des réglages de style | Schéma « Default » + `.editorconfig` ; continuation probablement 8 (≠ 4) ; non corrigé, en attente |
| 2026-12-14 | Travail 7 : clean puis test (terminal) ×3 | BUILD SUCCESS ×6, 3/3 tests OK ; vérification dans l'IDE non faite |
