# 🧪 Tests

Open STAN currently has very few automated tests, but this is **temporary**.  
A testing library is planned, and this page explains both the current state and the future testing strategy.

The goal is to make all endpoints, parsing logic, and internal utilities **fully testable**, without needing to call the real STAN or Navitia APIs.

---

## 🚧 Current Situation

Open STAN’s endpoint handlers rely on a shared `reqwest::Client`, and only expose their `router()` functions.
This is clean architecturally, but it makes end-to-end testing difficult because:

- The handlers make **real external HTTP requests**
- There is no current mechanism to **mock or intercept** those requests
- The STAN website and Navitia API do not provide stable test environments
- Parsing logic depends on external HTML/JSON that changes frequently
- Testing internal functions would alter the architecture, as it would either need to change the scopes of the functions (private to public) or bloat the endpoint files by writing integration tests inside of it

Because of this, full endpoint tests are not yet implemented—but they are planned.

---

## Future Testing Strategy

A dedicated crate, tentatively named **reqwest-rewire**, will be created to enable reliable testing of API endpoints without modifying production code.

### What is reqwest-rewire?

`reqwest-rewire` is a lightweight crate designed to wrap `reqwest::Client` and support transparent URL rewriting.
It allows the test suite to redirect external API calls to local mock servers or static fixtures.

### Example Rewire Rule

```json
    {
        "https://real-api.com/" : "http://localhost:3000/real-api-mock/"
    }
```

### Meaning

This rule means:

- Any request to
  `https://real-api.com/...`
  becomes
  `http://localhost:3000/real-api-mock/...`

### Why this is useful

With this mechanism, Open STAN will be able to:

- Test **endpoint routers** directly with a rewire-enabled client
- Replace external services with **local deterministic mocks**
- Test HTML parsing using **fake HTML stored in fixtures**
- Simulate real-time and static data conditions
- Avoid using the real STAN website or Navitia API during tests

This approach enables full integration-style testing **without touching production code**, and without introducing heavy mocking frameworks.

---

## Test Folder Structure

Tests will live in the `/tests` directory, following Rust’s standard integration test layout:

Shown as plain text (not a code block):

    tests/
    ├── arrivals_test.rs
    ├── stops_test.rs
    ├── lines_test.rs
    └── data/
        ├── arrivals_sample.html
        ├── lines_sample.html
        └── stops_sample.json

### The `data/` Folder

This folder will store:

- Sample HTML pages mimicking STAN’s frontend responses
- Sample Navitia-like JSON payloads
- Any additional fixtures needed to simulate real external APIs

All endpoint tests will load these fixtures and verify that parsing is correct and robust.

---

## 🧪 What Will Be Tested?

Once the test framework is implemented, the following areas will be covered:

### ✔ Endpoint Behavior  
Using only `router()` and a rewire-enabled client:
- `/lines`
- `/stops`
- `/arrivals`

### ✔ HTML Parsing  
Ensuring the parser correctly extracts:
- Line numbers  
- Colors  
- Arrival times  
- Directions  

### ✔ Token Generation  
Verifying consistency in:
- PBKDF2 key derivation  
- AES-GCM encryption  
- Base64 payload format  

### ✔ Utility Functions  
Testing reusable helpers from `utils.rs`.

---

## Summary

Testing support for Open STAN is under construction, but a clear plan exists:

- A `reqwest-rewire` crate will make endpoint tests possible  
- Tests will run locally without external network calls  
- Deterministic mock data will ensure stability  
- Full coverage of routing, parsing, and token logic is planned  

For contributors:  
Even though tests are not yet implemented, please keep testability in mind when writing new code, particularly for parsing logic and request handling.

When the test framework is ready, updates will be added to this page.

If you'd like to contribute to the test infrastructure—or help build `reqwest-rewire`—your help is more than welcome!
