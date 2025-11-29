# 🚏 Usage Guide

Open STAN exposes endpoints for **bus lines, stops, and real-time arrivals** in Nancy.  
This page explains how to interact with the API and provides example requests and responses.

[French version | Version française](https://github.com/ZackPedretti/open-stan/wiki/FR-Usage-Guide)

---

## Base URL

By default, the API runs on:

```
http://localhost:3000
```

All endpoints are prefixed with `/` (e.g., `/stops`, `/lines`, `/arrivals`).

---

## Documentation endpoint

The API comes with a documentation endpoint at `/docs`. It uses the Swagger interface, commonly used for API documentation.
To visit it, you can open [http://localhost:3000/docs](http://localhost:3000/docs) in your browser.

## 1. Stops

Retrieve information about bus stops.

**Endpoint:**

```
GET /stops
```

**Query Parameters:**

| Name | Type   | Description |
|------|--------|-------------|
| line | string | Optional line identifier (ID, number, or code). If provided, returns only stops for that line. |

**Example Request:**

```bash
curl "http://localhost:3000/stops?line=T1"
```

**Example Response:**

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

## 2. Lines

Retrieve all bus lines.

**Endpoint:**

```
GET /lines
```

**Parameters:** None

**Example Request:**

```bash
curl "http://localhost:3000/lines"
```

**Example Response:**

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

## 3. Arrivals

Retrieve **real-time or scheduled bus arrivals** at a specific stop.

**Endpoint:**

```
GET /arrivals
```

**Query Parameters:**

| Name | Type   | Description |
|------|--------|-------------|
| stop | string | **Required** stop identifier (from `/stops`) |
| line | string | Optional line identifier; if provided, returns arrivals only for that line |

**Example Request:**

```bash
curl "http://localhost:3000/arrivals?stop=stop_area:GST:SA:HDRUZ&line=T1"
```

**Example Response:**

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

> **Note:** The `static_time` field indicates whether the arrival time is **scheduled (`true`)** or **real-time (`false`)**.

---

## Object Schemas

### Stop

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

### Line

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

### Arrival

```json
{
  "direction": "string",
  "line": { /* Line object */ },
  "static_time": true,
  "time": "string"
}
```

---

## Tips

- Use `/stops` to find valid stop identifiers before calling `/arrivals`.  
- Filtering by line can reduce response size and improve clarity.  
- All responses are returned in **JSON**.  
- Times are in ISO 8601 format.

---

See [Under the Hood](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Under-the-Hood) to learn how Open STAN leverages internal STAN endpoints to provide transit data.
