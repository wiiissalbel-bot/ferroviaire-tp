# 02 — Conception : diagrammes de classes MVC (Travail n°1)

Les diagrammes sont écrits en **Mermaid** : GitHub les affiche directement. Pour les voir en local, ouvre `docs/uml/diagrammes.html` dans un navigateur.

Rappel MVC appliqué ici :
- **Model** : les données. Côté métier, ce sont les classes de `cartographie-lib`. Côté gestion, ce sont les entités JPA (`*DAO`) et les modèles d'échange REST générés par OpenAPI (`Train`, `Trajet`…).
- **View** : les templates Thymeleaf (`ihm_*.html`) qui produisent le HTML.
- **Controller** : il reçoit la requête HTTP, appelle un **Service** et renvoie soit du JSON (`@RestController`), soit le nom d'une vue (`@Controller`).
- **Service** : les règles métier (calcul des horaires, disponibilité des places).
- **Repository** : l'accès à la base H2 (Spring Data JPA).

---

## D1 — Vue d'ensemble : composants et interactions

```mermaid
flowchart LR
    subgraph NAV["Navigateur"]
        IHMG["IHM Gestionnaires"]
        IHMU["IHM Usager"]
    end
    subgraph USAGER["usager-app :8081"]
        UC["Controllers IHM usager"] --> US["UsagerService"]
        US --> CLI["Client REST généré (TrainApi, TrajetApi, ReservationApi)"]
    end
    subgraph GESTION["gestion-app :8080"]
        RC["@RestController (implémentent *Api générées)"] --> SVC["Services"]
        VC["@Controller IHM"] --> SVC
        SVC --> REPO["Repositories JPA"]
        SVC --> LIB
    end
    subgraph LIB["cartographie-lib (jar)"]
        RES["Reseau / Itineraire"]
    end
    DB[("H2 ferroviairedb")]
    IHMG -- "HTTP (HTML)" --> VC
    IHMU -- "HTTP (HTML)" --> UC
    CLI -- "REST JSON (openapi-spec-ferroviaire.json)" --> RC
    REPO --> DB
```

---

## D2 — `cartographie-lib` : modèle métier (Model) et façade

Package `fr.cours.info.tp.ferroviaire.cartographie` (sous-package `models`). Ce sont des classes Java pures, sans Spring : la bibliothèque est réutilisable et testable seule.

```mermaid
classDiagram
    direction LR
    class Reseau {
        -Map~String,Gare~ gares
        -List~CheminDeFer~ cheminsDeFer
        -List~Aiguillage~ aiguillages
        +ajouterGare(Gare gare) void
        +modifierGare(String nom, Gare nouvelle) void
        +supprimerGare(String nom) void
        +getGare(String nom) Optional~Gare~
        +relier(String code, Gare a, Gare b, double distanceKm) CheminDeFer
        +supprimerCheminDeFer(String code) void
        +ajouterAiguillage(Aiguillage aiguillage) void
        +rechercherItineraire(Gare depart, Gare arrivee) Itineraire
        +calculerDistance(Gare depart, Gare arrivee) double
    }
    class Gare {
        -String nom
        -int nombreQuais
        -List~CheminDeFer~ cheminsDeFer
        +getNom() String
        +getNombreQuais() int
        +getCheminsDeFer() List~CheminDeFer~
    }
    class CheminDeFer {
        -String code
        -Gare gareA
        -Gare gareB
        -double distanceKm
        -List~Voie~ voies
        +ajouterVoie(Voie voie) void
        +relie(Gare gare) boolean
        +autreExtremite(Gare gare) Gare
        +voiesPraticables(Gare depart) List~Voie~
        +vitesseMaxDepuis(Gare depart) int
    }
    class Voie {
        -int numero
        -SensCirculation sens
        -int vitesseMaxKmh
        +permetDepuis(Gare depart) boolean
    }
    class SensCirculation {
        <<enumeration>>
        A_VERS_B
        B_VERS_A
        ALTERNE
    }
    class Aiguillage {
        -String code
        -Gare gare
        -Voie voieEntree
        -Voie voieSortie
    }
    class Itineraire {
        -List~Gare~ gares
        -List~CheminDeFer~ troncons
        +getDistanceKm() double
        +calculerDuree(int vitesseMaxTrainKmh) Duration
    }
    class CartographieException {
        <<exception>>
    }
    Reseau "1" o-- "*" Gare
    Reseau "1" o-- "*" CheminDeFer
    Reseau "1" o-- "*" Aiguillage
    Gare "2" -- "*" CheminDeFer : relie
    CheminDeFer "1" *-- "1..*" Voie
    Voie --> SensCirculation
    Aiguillage --> "2" Voie : relie
    Aiguillage --> Gare : situé dans
    Reseau ..> Itineraire : crée
    Itineraire --> "*" CheminDeFer
    Reseau ..> CartographieException : lève
```

Règles portées par la bibliothèque :
- `relier` refuse une distance ≤ 0 et une gare inconnue.
- Une voie `ALTERNE` (cas d'un chemin de fer à **une seule** voie, scénario 1) est praticable dans les deux sens, mais pas simultanément.
- `rechercherItineraire` applique un plus court chemin par distance (Dijkstra) en ne passant que par des chemins de fer qui ont au moins une voie praticable dans le sens du parcours.
- `calculerDuree` : pour chaque tronçon, vitesse = `min(vitesseMaxTrain, vitesseMaxDepuis(gare))`.

---

## D3 — `gestion-app` : MVC complet (Controllers / Services / Repositories / Views)

```mermaid
classDiagram
    direction TB
    namespace controllers_rest {
        class TrainController {
            <<RestController>>
            +consulterTrain(String matricule) Train
            +listerTrains() List~Train~
        }
        class GareController {
            <<RestController>>
            +listerGares() List~Gare~
            +consulterHorairesGare(String nom, LocalDate date) List~HoraireDepart~
        }
        class TrajetController {
            <<RestController>>
            +rechercherTrajets(String gareDepart, String gareArrivee, LocalDate date) List~PropositionTrajet~
            +consulterTrajet(Long id) Trajet
        }
        class ReservationController {
            <<RestController>>
            +reserverTrajet(DemandeReservation d) Reservation
            +consulterReservation(Long numero) Reservation
            +annulerReservation(Long numero) Reservation
        }
    }
    namespace controllers_ihm {
        class TrainViewController {
            <<Controller>>
            +ihmConsulterTrain(String matricule, Model m) String
            +ihmListerTrains(Model m) String
            +ihmEnregistrerTrain(TrainForm f) String
        }
        class ReseauViewController {
            <<Controller>>
            +ihmGares(Model m) String
            +ihmEnregistrerGare(...) String
            +ihmCheminsDeFer(Model m) String
        }
        class TrajetViewController {
            <<Controller>>
            +ihmTrajets(Model m) String
            +ihmCreerTrajet(TrajetForm f) String
        }
    }
    namespace services {
        class TrainService {
            -TrainRepository repository
            +creer(String matricule) Train
            +rechercher(String matricule) Train
            +lister() List~Train~
            +enregistrer(TrainDAO t) TrainDAO
            +ajouterWagon(String matricule, int places) void
            +supprimer(String matricule) void
        }
        class ReseauService {
            -GareRepository gares
            -CheminDeFerRepository chemins
            +construireReseau() Reseau
            +calculerDistance(String a, String b) double
        }
        class TrajetService {
            -TrajetRepository trajets
            -ReseauService reseau
            +creer(String matricule, List~String~ gares, LocalDateTime depart) TrajetDAO
            +calculerHoraires(TrajetDAO t) void
            +rechercher(String a, String b, LocalDate date) List~PropositionTrajet~
        }
        class ReservationService {
            -ReservationRepository reservations
            -TrajetRepository trajets
            +reserver(DemandeReservation d) Reservation
            +annuler(Long numero) Reservation
            +placesDisponibles(TrajetDAO t, int d, int a) int
        }
    }
    namespace views {
        class ihm_train_html {
            <<Thymeleaf>>
        }
        class ihm_trains_html {
            <<Thymeleaf>>
        }
        class ihm_gares_html {
            <<Thymeleaf>>
        }
        class ihm_trajets_html {
            <<Thymeleaf>>
        }
    }
    namespace repositories {
        class TrainRepository {
            <<CrudRepository>>
            +findByMatricule(String m) TrainDAO
        }
        class GareRepository {
            <<CrudRepository>>
        }
        class CheminDeFerRepository {
            <<CrudRepository>>
        }
        class TrajetRepository {
            <<CrudRepository>>
        }
        class ReservationRepository {
            <<CrudRepository>>
            +findByTrajetIdAndStatut(Long id, Statut s) List~ReservationDAO~
        }
    }
    class TrainApi {
        <<interface générée>>
    }
    class TrajetApi {
        <<interface générée>>
    }
    class ReservationApi {
        <<interface générée>>
    }
    class GareApi {
        <<interface générée>>
    }
    class Reseau {
        <<cartographie-lib>>
    }

    TrainController ..|> TrainApi
    GareController ..|> GareApi
    TrajetController ..|> TrajetApi
    ReservationController ..|> ReservationApi
    TrainController --> TrainService
    GareController --> ReseauService
    GareController --> TrajetService
    TrajetController --> TrajetService
    ReservationController --> ReservationService
    TrainViewController --> TrainService
    ReseauViewController --> ReseauService
    TrajetViewController --> TrajetService
    TrainViewController ..> ihm_train_html : rend
    TrainViewController ..> ihm_trains_html : rend
    ReseauViewController ..> ihm_gares_html : rend
    TrajetViewController ..> ihm_trajets_html : rend
    TrainService --> TrainRepository
    ReseauService --> GareRepository
    ReseauService --> CheminDeFerRepository
    ReseauService ..> Reseau : construit
    TrajetService --> TrajetRepository
    TrajetService --> ReseauService
    TrajetService --> TrainService
    ReservationService --> ReservationRepository
    ReservationService --> TrajetRepository
```

---

## D4 — `gestion-app` : modèle persistant (entités JPA du package `bdd.models`)

```mermaid
classDiagram
    direction LR
    class GareDAO {
        Long id
        String nom
        int nombreQuais
    }
    class CheminDeFerDAO {
        Long id
        String code
        double distanceKm
    }
    class VoieDAO {
        Long id
        int numero
        SensCirculation sens
        int vitesseMaxKmh
    }
    class AiguillageDAO {
        Long id
        String code
    }
    class TrainDAO {
        Long id
        String matricule
        TypeTrain type
        int vitesseMaxKmh
    }
    class WagonDAO {
        Long id
        int numero
    }
    class PlaceDAO {
        Long id
        int numero
        PositionPlace position
    }
    class TrajetDAO {
        Long id
        int dureeArretMinutes
    }
    class EtapeDAO {
        Long id
        int ordre
        int quai
        LocalDateTime heureArrivee
        LocalDateTime heureDepart
    }
    class ReservationDAO {
        Long numero
        String nomUsager
        int ordreDepart
        int ordreArrivee
        StatutReservation statut
    }
    CheminDeFerDAO "*" --> "1" GareDAO : gareA
    CheminDeFerDAO "*" --> "1" GareDAO : gareB
    CheminDeFerDAO "1" *-- "1..*" VoieDAO
    AiguillageDAO --> GareDAO
    AiguillageDAO --> "2" VoieDAO
    TrainDAO "1" *-- "*" WagonDAO
    WagonDAO "1" *-- "*" PlaceDAO
    TrajetDAO "*" --> "1" TrainDAO
    TrajetDAO "1" *-- "2..*" EtapeDAO : etapes (ordonnées)
    EtapeDAO "*" --> "1" GareDAO
    EtapeDAO "*" --> "0..1" VoieDAO : voie vers l'étape suivante
    ReservationDAO "*" --> "1" TrajetDAO
    ReservationDAO "*" --> "1" PlaceDAO
```

Disponibilité : une `PlaceDAO` est libre pour `[d, a[` sur un trajet s'il n'existe aucune réservation `CONFIRMEE` sur cette place et ce trajet telle que `r.ordreDepart < a` **et** `d < r.ordreArrivee`.

---

## D5 — `usager-app` : MVC côté usager

```mermaid
classDiagram
    direction LR
    class UsagerApp {
        <<SpringBootApplication>>
    }
    class RestClientConfig {
        <<Configuration>>
        +apiClient(String gestionUrl) ApiClient
    }
    class AccueilController {
        <<Controller>>
        +accueil(Model m) String
    }
    class RechercheController {
        <<Controller>>
        +rechercher(String depart, String arrivee, LocalDate date, Model m) String
        +detail(Long trajetId, Model m) String
        +horaires(String gare, Model m) String
    }
    class ReservationUsagerController {
        <<Controller>>
        +reserver(DemandeReservation d, Model m) String
        +consulter(Long numero, Model m) String
        +annuler(Long numero, Model m) String
    }
    class UsagerService {
        -TrajetApi trajetApi
        -ReservationApi reservationApi
        -GareApi gareApi
        +gares() List~Gare~
        +rechercher(...) List~PropositionTrajet~
        +reserver(DemandeReservation d) Reservation
        +annuler(Long numero) Reservation
    }
    class TrajetApi {
        <<client généré>>
    }
    class ReservationApi {
        <<client généré>>
    }
    class GareApi {
        <<client généré>>
    }
    class index_html {
        <<Thymeleaf>>
    }
    class resultats_html {
        <<Thymeleaf>>
    }
    class reservation_html {
        <<Thymeleaf>>
    }

    AccueilController --> UsagerService
    RechercheController --> UsagerService
    ReservationUsagerController --> UsagerService
    UsagerService --> TrajetApi
    UsagerService --> ReservationApi
    UsagerService --> GareApi
    RestClientConfig ..> TrajetApi : configure baseUrl
    AccueilController ..> index_html
    RechercheController ..> resultats_html
    ReservationUsagerController ..> reservation_html
```

Le client REST est **généré** à partir de la **même** spécification `openapi-spec-ferroviaire.json` (générateur `java`, bibliothèque `restclient`). Les deux applications partagent donc exactement le même contrat. Le Travail 27 commencera par un appel manuel avec `RestClient`, comme dans la documentation Spring citée par le sujet.

---

## D6 — Interaction : réservation (scénario 4)

```mermaid
sequenceDiagram
    actor U as Usager
    participant UI as usager-app (Controller + Thymeleaf)
    participant API as gestion-app ReservationController
    participant RS as ReservationService
    participant DB as H2 (Repositories)
    U->>UI: Recherche C → B
    UI->>API: GET /trajet/rechercher?gareDepart=C&gareArrivee=B
    API-->>UI: 200 [PropositionTrajet(trajet 2, TER 8921, quai 1, 08:00, durée)]
    U->>UI: Réserver trajet 2
    UI->>API: POST /reservation/reserver {trajetId:2, C, B, nomUsager}
    API->>RS: reserver(demande)
    RS->>DB: réservations confirmées du trajet 2
    RS->>RS: 1re place libre sur [ordre(C), ordre(B)[
    RS->>DB: save(ReservationDAO)
    API-->>UI: 201 Reservation(n°, wagon, place, quai, horaires)
    UI-->>U: Confirmation
    Note over RS: Usager 2 (C → A, même trajet) : chevauchement sur [C,B[<br/>→ place différente, même train
```
