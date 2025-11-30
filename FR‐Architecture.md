# 🏛 Architecture

Open STAN est conçu pour être léger, modulaire et facile à maintenir.  
Le code est organisé autour d’un petit nombre de modules clairement définis, chacun responsable d’un domaine précis : routage, modèles de données, utilitaires et génération de jetons.

Cette page donne un aperçu de la structure interne afin d’aider les contributeurs à comprendre le fonctionnement du projet et à savoir où ajouter de nouvelles fonctionnalités.

---

## Structure générale

La structure principale du projet ressemble à ceci :

```
src/
├── endpoints/
│   ├── arrivals.rs
│   ├── lines.rs
│   └── stops.rs
├── entities/
│   ├── arrival.rs
│   ├── line.rs
│   ├── stop.rs
|   ├── api_docs.rs
|   ├── api_query_args.rs
|   └── api_state.rs
├── utils.rs
├── navitia_token.rs
├── lib.rs
└── main.rs
```

---

## Axum comme framework web

Open STAN utilise **Axum**, un framework Rust asynchrone populaire, pour exposer l’API REST.  
Axum fournit le système de routage, la gestion des requêtes, les extracteurs et les réponses JSON utilisées par les endpoints `/lines`, `/stops` et `/arrivals`.

Dans `main.rs`, Axum est utilisé pour :

- Initialiser le routeur  
- Monter tous les gestionnaires d’endpoints  
- Attacher un client Reqwest à l’état de l’API  
- Démarrer le serveur HTTP  

La conception modulaire d’Axum permet aux gestionnaires d’être dans leurs propres fichiers tout en gardant `main.rs` minimal.

---

## Module Endpoints

Toutes les routes publiques de l’API se trouvent dans le dossier `endpoints/`.

Chaque endpoint possède son propre fichier :

### `/endpoints/lines.rs`
- Implémente le gestionnaire `GET /lines`  
- Récupère le HTML du site STAN  
- Extrait et normalise les métadonnées de ligne (code, numéro, couleur, couleur du texte, nom)

### `/endpoints/stops.rs`
- Implémente le gestionnaire `GET /stops`  
- Récupère les métadonnées d’arrêts via l’API proxy Navitia  
- Prend en charge un filtrage optionnel par ligne

### `/endpoints/arrivals.rs`
- Implémente le gestionnaire `GET /arrivals`  
- Envoie une requête POST avec des données de **stop-point** encodées à l’endpoint interne "Ajax-only" de STAN  
- Analyse le HTML retourné pour produire des objets d’arrivée structurés

Chaque module d’endpoint exporte une fonction :  

`router() -> Router<ApiState>`  

qui renvoie le routeur contenant les endpoints correspondants, afin qu’il puisse être fusionné dans `main.rs`.

---

## Module Entities

Le dossier `entities/` contient toutes les structures Rust utilisées par l’API publique.  
Chaque fichier correspond à un type de données majeur retourné par Open STAN :

### `/entities/line.rs`
- Définit la structure `Line`  
- Utilisée par `/lines` et `/arrivals`

### `/entities/stop.rs`
- Définit la structure `Stop` avec coordonnées et métadonnées  
- Utilisée par `/stops`

### `/entities/arrival.rs`
- Définit la structure `Arrival` et les sous-types d’infos de ligne  
- Fait la distinction entre `Line` (métadonnées complètes) et `PartialLineInfo` (fallback Navitia)

Ces structures représentent des **données JSON propres et normalisées**, masquant la complexité du HTML brut de STAN ou du schéma interne de Navitia.

---

## Module Utilities

Le fichier `utils.rs` contient les fonctions utilitaires partagées dans tout le projet.

Centraliser ces utilitaires évite la duplication et permet de garder les fichiers d’endpoints courts et lisibles.

---

## Génération du jeton Navitia X-Auth

Le module `navitia_token.rs` contient toute la logique permettant de générer le **jeton X-Auth** cryptographiquement valide nécessaire pour accéder aux endpoints internes Navitia via `https://nws-main.hove.io/api/`.  
Ce fonctionnement est expliqué plus en détail dans la page wiki [Fonctionnement Interne](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Fonctionnement-Interne#g%C3%A9n%C3%A9ration-de-token-x-auth).

Il est responsable de :

1. **Dériver une clé AES 256 bits** via PBKDF2-HMAC-SHA256  
2. **Créer le payload du jeton** (nom du client, UUID du token, timestamp)  
3. **Chiffrer ce payload** avec AES-256-GCM  
4. **Encoder en Base64** le vecteur d’initialisation et le ciphertext  
5. **Produire le format final** `iv.ciphertext`  

Ce module encapsule toute la cryptographie, de sorte que les endpoints puissent simplement appeler :

```rust
let token = create_token();
```

sans savoir comment le jeton fonctionne.

---

## Résumé

L’architecture d’Open STAN met l’accent sur :

- **La simplicité** – séparation claire entre routage, modèles, utilitaires et logique cryptographique  
- **La maintenabilité** – chaque module a une responsabilité unique  
- **La transparence** – le code reflète fidèlement les APIs STAN et Navitia  
- **La robustesse** – toutes les APIs internes sont abstraites derrière des structures JSON propres  

Cette structure facilite l’extension d’Open STAN, l’ajout de nouveaux endpoints ou la modification de la logique d’analyse sans toucher aux autres composants du projet.

Apprenez comment contribuer au projet dans la page wiki [Contribuer]().