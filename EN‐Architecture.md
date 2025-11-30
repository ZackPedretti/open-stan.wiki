# 🏛 Architecture

Open STAN is designed to be lightweight, modular, and easy to maintain.
The codebase is organized around a small number of clearly defined modules, each responsible for a specific concern: routing, data models, utilities, and token generation.

This page provides an overview of the internal structure to help contributors understand how the project works and where to add new features.

---

## High-Level Structure

The core structure of the project looks like this:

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

## Axum as the Web Framework

Open STAN uses **Axum**, a popular async Rust framework, to expose the REST API.
Axum provides the routing system, request handling, extractors, and JSON responses used by the `/lines`, `/stops`, and `/arrivals` endpoints.

In `main.rs`, Axum is used to:

- Initialize the router
- Mount all endpoint handlers
- Attach a Reqwest client to the API state
- Start the HTTP server

Axum’s modular design allows handlers to live in their own files while keeping `main.rs` minimal.

---

## Endpoints Module

All public API routes are located in the `endpoints/` module.

Each endpoint has its own file:

### `/endpoints/lines.rs`
- Implements the `GET /lines` handler
- Fetches HTML from the STAN website
- Extracts and normalizes line metadata (code, number, color, text color, name)

### `/endpoints/stops.rs`
- Implements the `GET /stops` handler
- Fetches bus stop metadata from the Navitia proxy API
- Supports optional filtering by line

### `/endpoints/arrivals.rs`
- Implements the `GET /arrivals` handler
- Sends a POST request with encoded stop-point data to STAN’s internal "Ajax-only" endpoint
- Parses returned HTML into structured arrival objects

Every endpoint module exports a `router() -> Router<ApiState>` function to retrieve the routers with their respective endpoints and merge them in `main.rs`.

---

## Entities Module

The `entities/` module contains all Rust structs used by the public API.
Each file corresponds to a major data type returned by Open STAN:

### `/entities/lines.rs`
- Defines the `Line` struct
- Used by `/lines` and `/arrivals`

### `/entities/stops.rs`
- Defines the `Stop` struct with coordinates and metadata
- Used by `/stops`

### `/entities/arrivals.rs`
- Defines the `Arrival` struct and related line info subtypes  
- Distinguishes between `Line` (full metadata) and `PartialLineInfo` (Navitia fallback)

These structs represent **clean, normalized JSON** returned by Open STAN, hiding the complexity of STAN’s raw HTML or Navitia’s internal schema.

---

## Utilities Module

`utils.rs` contains helper functions shared across the project.

Keeping utilities centralized avoids duplication and keeps endpoint files short and readable.

---

## Navitia X-Auth Token Generation

The `navitia_token.rs` module handles all logic for generating the cryptographically valid **X-Auth token** required to access Navitia’s internal endpoints via `https://nws-main.hove.io/api/`. It is explained in greater details in the [Under the Hood wiki page](https://github.com/ZackPedretti/open-stan/wiki/EN%E2%80%90Under-the-Hood#token-generation-x-auth).

It is responsible for:

1. **Deriving a 256-bit AES key** using PBKDF2-HMAC-SHA256  
2. **Creating the token payload** (client name, UUID token ID, timestamp)  
3. **Encrypting the payload** using AES-256-GCM  
4. **Base64-encoding** the IV and ciphertext  
5. **Producing the final token format** `iv.ciphertext`  

This module encapsulates all cryptography so the endpoints can simply call:

```rust
let token = create_token();
```

without knowing how the token works.

---

## Summary

Open STAN’s architecture prioritizes:

- **Simplicity** – Clear separation of routing, models, utilities, and cryptographic logic  
- **Maintainability** – Each module has a single responsibility  
- **Transparency** – The code reflects the real STAN and Navitia APIs cleanly  
- **Robustness** – All internal APIs are abstracted away behind normalized JSON structures  

This structure makes it easy to extend Open STAN, add new endpoints, or modify data parsing behavior without touching unrelated parts of the project.
Learn how you can contribute on the project in the [Contributing wiki page]().