# 🚏 Guide d’utilisation

Open STAN expose des endpoints pour les **lignes de bus, les arrêts et les arrivées en temps réel** à Nancy.  
Cette page explique comment interagir avec l’API et fournit des exemples de requêtes et de réponses.

---

## URL de base

Par défaut, l’API s’exécute sur :

```
http://localhost:3000
```

Tous les endpoints sont préfixés par `/` (ex. : `/stops`, `/lines`, `/arrivals`).

---

## Endpoint de documentation

La documentation est disponible sur l'API grâce à l'endpoint `/docs`. Celui-ci utilise l'interface Swagger, commune dans la documentation d'APIs.
Pour visualiser la documentation, vous pouvez ouvrir [http://localhost:3000/docs](http://localhost:3000/docs) sur votre navigateur (documentation en anglais uniquement).

## 1. Arrêts (Stops)

Récupère les informations sur les arrêts de bus.

**Endpoint :**

```
GET /stops
```

**Paramètres de requête :**

| Nom  | Type   | Description |
|------|--------|-------------|
| line | string | Identifiant de ligne optionnel (ID, numéro ou code). Si fourni, ne renvoie que les arrêts de cette ligne. |

**Exemple de requête :**

```bash
curl "http://localhost:3000/stops?line=T1"
```

**Exemple de réponse :**

```json
[
  {
    "coord": {
      "lat": "48.638481",
      "lon": "6.177644"
    },
    "id": "stop_area:GST:SA:HDRUZ",
    "label": "Rouzé (Houdemont)",
    "name": "Rouzé"
  }
]
```

---

## 2. Lignes (Lines)

Récupère toutes les lignes de bus.

**Endpoint :**

```
GET /lines
```

**Paramètres :** Aucun

**Exemple de requête :**

```bash
curl "http://localhost:3000/lines"
```

**Exemple de réponse :**

```json
[
  {
    "code": "T1",
    "color": "#E30613",
    "id": "line:GST:1-97",
    "name": "Vandoeuvre Brabois Hôpitaux - Essey Mouzimpré",
    "number": 2484,
    "text_color": "#FFFFFF"
  }
]
```

---

## 3. Arrivées (Arrivals)

Récupère les **arrivées prévues ou en temps réel** à un arrêt précis.

**Endpoint :**

```
GET /arrivals
```

**Paramètres de requête :**

| Nom   | Type   | Description |
|-------|--------|-------------|
| stop  | string | **Obligatoire**. Identifiant de l’arrêt (issu de `/stops`) |
| line  | string | Identifiant de ligne optionnel ; si fourni, ne renvoie les arrivées que pour cette ligne |

**Exemple de requête :**

```bash
curl "http://localhost:3000/arrivals?stop=stop_area:GST:SA:HDRUZ&line=T1"
```

**Exemple de réponse :**

```json
[
  {
    "direction": "Essey Mouzimpré",
    "line": {
      "code": "T1",
      "color": "#E30613",
      "id": "line:GST:1-97",
      "name": "Vandoeuvre Brabois Hôpitaux - Essey Mouzimpré",
      "number": 2484,
      "text_color": "#FFFFFF"
    },
    "static_time": true,
    "time": "2025-11-29T14:30:00+01:00"
  }
]
```

> **Remarque :** Le champ `static_time` indique si l’heure d’arrivée est **prévue (`true`)** ou **en temps réel (`false`)**.

---

## Schémas des objets

### Stop (Arrêt)

```json
{
  "id": "string",
  "name": "string",
  "label": "string",
  "coord": {
    "lat": "string",
    "lon": "string"
  }
}
```

### Line (Ligne)

```json
{
  "id": "string",
  "name": "string",
  "code": "string",
  "number": 0,
  "color": "string",
  "text_color": "string"
}
```

### Arrival (Arrivée)

```json
{
  "direction": "string",
  "line": { /* Objet Ligne */ },
  "static_time": true,
  "time": "string"
}
```

---

## Conseils

- Utilisez `/stops` pour récupérer les identifiants valides des arrêts avant d’appeler `/arrivals`.  
- Filtrer par ligne peut réduire la taille de la réponse et améliorer la lisibilité.  
- Toutes les réponses sont renvoyées au format **JSON**.  
- Les heures sont au format ISO 8601.

---

Consultez [Fonctionnement interne]() pour comprendre comment Open STAN utilise les endpoints internes du site STAN pour fournir les données de transport.
