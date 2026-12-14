# 03 — Définition des API (Travail n°2)

Deux API sont demandées :
1. l'**API Java** de la bibliothèque `cartographie-lib` (ce qu'elle offre aux autres projets) ;
2. l'**API REST** entre `usager-app` (client) et `gestion-app` (serveur), décrite en **OpenAPI 3.0.3** dans [`api/openapi-spec-ferroviaire.json`](api/openapi-spec-ferroviaire.json).

> Validation réelle effectuée : `openapi-generator-cli 7.15.0 validate` → **« No validation issues detected. »**
> Tu peux aussi ouvrir le fichier dans https://editor.swagger.io/ ou Apicurito (Fichier → Importer) pour le visualiser.

---

## 1. API de la bibliothèque `cartographie-lib`

Package racine : `fr.cours.info.tp.ferroviaire.cartographie`. C'est du Java pur, sans Spring et sans base de données. Toutes les méthodes publiques auront une Javadoc (Travail 14).

### 1.1 Modèles (`...cartographie.models`)

| Classe | Rôle | Méthodes publiques principales |
|---|---|---|
| `Gare` | Gare du réseau, avec ses quais | `Gare(String nom, int nombreQuais)`, `getNom()`, `setNom()`, `getNombreQuais()`, `setNombreQuais()`, `getCheminsDeFer()` (lecture seule) |
| `CheminDeFer` | Liaison entre 2 gares, avec une distance, composée de voies | `CheminDeFer(String code, Gare a, Gare b, double distanceKm)`, `ajouterVoie(Voie)`, `getVoies()`, `getDistanceKm()`, `setDistanceKm()`, `relie(Gare)`, `autreExtremite(Gare)`, `voiesPraticables(Gare depart)`, `vitesseMaxDepuis(Gare depart)` |
| `Voie` | Rails à sens unique, avec une vitesse maximale | `Voie(int numero, SensCirculation sens, int vitesseMaxKmh)`, getters et setters, `permetDepuis(Gare depart)` |
| `SensCirculation` | Sens d'une voie | `A_VERS_B`, `B_VERS_A`, `ALTERNE` (voie unique utilisée dans les 2 sens, mais pas simultanément) |
| `Aiguillage` | Jonction entre deux voies, dans une gare | `Aiguillage(String code, Gare gare, Voie entree, Voie sortie)`, getters |
| `Itineraire` | Résultat d'une recherche : liste ordonnée de gares et de tronçons | `getGares()`, `getTroncons()`, `getDistanceKm()`, `calculerDuree(int vitesseMaxTrainKmh)` → `java.time.Duration` |

### 1.2 Façade `Reseau`

| Méthode | Description | Erreurs (`CartographieException`, non vérifiée) |
|---|---|---|
| `ajouterGare(Gare)` | Ajoute une gare | nom vide, nom déjà utilisé, `nombreQuais < 1` |
| `modifierGare(String nom, Gare nouvelle)` | Modifie le nom et/ou le nombre de quais | gare inconnue |
| `supprimerGare(String nom)` | Supprime la gare **et** ses chemins de fer | gare inconnue |
| `getGare(String nom)` | Recherche | → `Optional.empty()` |
| `getGares()`, `getCheminsDeFer()` | Lecture | — |
| `relier(String code, Gare a, Gare b, double km)` | Crée un chemin de fer entre deux gares connues | `km ≤ 0`, `a == b`, gare inconnue |
| `supprimerCheminDeFer(String code)` | Supprime un chemin de fer | inconnu |
| `ajouterAiguillage(Aiguillage)` | Ajoute une jonction | voies qui n'arrivent pas dans cette gare |
| `rechercherItineraire(Gare dep, Gare arr)` | Plus court chemin (en distance) qui respecte le sens des voies | aucun itinéraire possible |
| `calculerDistance(Gare dep, Gare arr)` | `rechercherItineraire(dep, arr).getDistanceKm()` | idem |

### 1.3 Exemple d'utilisation (scénario 1, Travail 19)

```java
Reseau reseau = new Reseau();
Gare a = new Gare("A", 2), b = new Gare("B", 1), c = new Gare("C", 2);
reseau.ajouterGare(a); reseau.ajouterGare(b); reseau.ajouterGare(c);

CheminDeFer ab = reseau.relier("A-B", a, b, 42.0);   // 1 voie
ab.ajouterVoie(new Voie(1, SensCirculation.ALTERNE, 120));

CheminDeFer bc = reseau.relier("B-C", b, c, 80.0);   // 2 voies
bc.ajouterVoie(new Voie(1, SensCirculation.A_VERS_B, 160));
bc.ajouterVoie(new Voie(2, SensCirculation.B_VERS_A, 160));

double km = reseau.calculerDistance(c, a);                       // 122.0
Duration d = reseau.rechercherItineraire(c, a).calculerDuree(140); // TER à 140 km/h
```

---

## 2. API REST `gestion-app` ↔ `usager-app`

**Choix de conception :**
- **Style d'URL** : on reprend celui du sujet (`/train/consulter?matricule=…`, donc `/<ressource>/<action>`) pour que `TrainApi.PATH_CONSULTER_TRAIN` corresponde exactement à l'exemple du Travail 21.
- **Périmètre** : uniquement ce dont l'usager a besoin. Les opérations des gestionnaires (CRUD gares, trains, trajets) passent par l'**IHM Thymeleaf** de `gestion-app` (figure 3 : IHM Gestionnaires → Application gestionnaire). Elles ne sont donc pas exposées à `usager-app`.
- **Identification** : une gare par son **nom**, un train par son **matricule**, un trajet par son **id**, une réservation par son **numéro**.

| Méthode | URL | Paramètres | Réponse OK | Erreurs |
|---|---|---|---|---|
| GET | `/train/consulter` | `matricule` (requis) | 200 `Train` | 400, 404 `TRAIN_INCONNU` |
| GET | `/train/lister` | — | 200 `Train[]` | — |
| GET | `/gare/lister` | — | 200 `Gare[]` | — |
| GET | `/gare/horaires` | `nom` (requis), `date` (option) | 200 `HoraireDepart[]` | 400, 404 `GARE_INCONNUE` |
| GET | `/trajet/rechercher` | `gareDepart`, `gareArrivee` (requis), `date` (option) | 200 `PropositionTrajet[]` | 400, 404 `GARE_INCONNUE` |
| GET | `/trajet/consulter` | `id` (requis) | 200 `Trajet` | 400, 404 `TRAJET_INCONNU` |
| POST | `/reservation/reserver` | corps `DemandeReservation` | **201** `Reservation` | 400, 404, **409 `COMPLET`** |
| GET | `/reservation/consulter` | `numero` (requis) | 200 `Reservation` | 404 `RESERVATION_INCONNUE` |
| DELETE | `/reservation/annuler` | `numero` (requis) | 200 `Reservation` (statut `ANNULEE`) | 404, **409 `DEJA_ANNULEE`** |

Toutes les erreurs renvoient un corps `Erreur { code, message }`.

### Modèles de données

| Schéma | Champs |
|---|---|
| `Train` | `matricule`*, `type` (TER/TGV), `vitesseMaxKmh`, `wagons`* |
| `Wagon` | `numero`*, `places`* |
| `Place` | `numero`*, `position`* (FENETRE/COULOIR) |
| `Gare` | `nom`*, `nombreQuais`* |
| `Trajet` | `id`*, `matricule`*, `typeTrain`*, `distanceKm`, `dureeMinutes`, `etapes`* |
| `Etape` | `ordre`*, `gare`*, `quai`*, `heureArrivee`, `heureDepart` |
| `PropositionTrajet` | `trajetId`, `matricule`, `typeTrain`, `gareDepart`, **`quaiDepart`**, `heureDepart`, `gareArrivee`, `heureArrivee`, **`dureeMinutes`**, `distanceKm`, **`placesDisponibles`** |
| `HoraireDepart` | `trajetId`, `matricule`, `typeTrain`, `quai`, `heureDepart`, `terminus` |
| `DemandeReservation` | `trajetId`*, `gareDepart`*, `gareArrivee`*, `nomUsager`*, `positionSouhaitee` |
| `Reservation` | `numero`, `statut`, `nomUsager`, `trajetId`, `matricule`, `numeroWagon`, `numeroPlace`, `position`, `gareDepart`, `quaiDepart`, `heureDepart`, `gareArrivee`, `heureArrivee`, `dureeMinutes` |

(* = obligatoire)

### Exemple : scénario 4

```http
POST /reservation/reserver
{ "trajetId": 2, "gareDepart": "C", "gareArrivee": "B", "nomUsager": "Usager 1" }
→ 201 { "numero": 1, "statut": "CONFIRMEE", "matricule": "8921", "numeroWagon": 1, "numeroPlace": 1, ... }

POST /reservation/reserver
{ "trajetId": 2, "gareDepart": "C", "gareArrivee": "A", "nomUsager": "Usager 2" }
→ 201 { "numero": 2, "matricule": "8921", "numeroWagon": 1, "numeroPlace": 2, ... }   ← même train, autre place
```

### Vérification de génération (effectuée en phase 1)

Avec la configuration exacte du Travail 20, `openapi-generator 7.15.0` produit `TrainApi`, `GareApi`, `TrajetApi`, `ReservationApi` et 14 modèles. On y trouve notamment `TrainApi.PATH_CONSULTER_TRAIN = "/train/consulter"` et `Train.wagons = new ArrayList<>()`.
