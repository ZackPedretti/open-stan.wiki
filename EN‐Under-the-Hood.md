# 🛠 Under the Hood

Open STAN provides a developer-friendly REST API for Nancy's public transport system by reverse-engineering the internal APIs used by the official STAN website. Since no official public API is available, Open STAN combines HTML scraping, token generation, and presigned API calls to provide real-time and static transit data in a normalized format.

[French version | Version française](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Fonctionnement-Interne)

---

## Internal APIs Used

Open STAN relies on **two internal APIs**:

### 1. **STAN Website API (`https://www.reseau-stan.com/`)**  
   Used primarily for **real-time data** such as bus arrivals. Open STAN interacts with two main endpoints:

   #### GET `/`
   - Returns the homepage HTML of the STAN website.  
   - Open STAN scrapes this HTML to retrieve **bus line information**, including line number, name, color, and code.  
   - This scraping is necessary because the official API does not expose a lines endpoint, and some attributes (e.g., line number) are only available through this HTML.  

   #### POST `/?type=476`
   - Used to retrieve **real-time arrivals** for a specific bus stop.  
   - Requests must include headers:
     ```
     Content-Type: application/x-www-form-urlencoded; charset=UTF-8
     X-Requested-With: XMLHttpRequest
     ```
     Without these, the API returns an "Ajax only" error.  

   - The request body must be URL-encoded and specify a **stop point**, not a stop area:
     ```
     requete=tempsreel_submit&requete_val%5Barret%5D=stop_point%3AGST%3ASP%3ATRBLA0
     ```
     > ⚠️ You **cannot** simply replace this with the stop area ID like `stop_area:GST:SA:TRBLA`. The request requires a `stop_point` format with additional encoding, even though the underlying IDs remain the same.  
     > The exact encoding format is not fully documented publicly, but it involves:
     > - Using `stop_point` instead of `stop_area`  
     > - URL-encoding the value, replacing characters such as `:` with `%3A`  
     > - Appending an internal suffix (often `0`) to match the website's expected input  

   - The endpoint returns **HTML**, which Open STAN parses to extract arrivals including the line, direction, and arrival times.

---

### 2. **Navitia-based API (`https://nws-main.hove.io/api/`)**  
   Used primarily for **static schedules and stop metadata**. This API powers the non-real-time information on the STAN website.

   #### Token Generation (`X-Auth`)
   - Requests to this API require authentication tokens:
     - `'X-Auth'` for `/api/presign`
     - `'x-auth-token'` for `/api/proxy`
   - Open STAN replicates the website’s cryptographic token generation in Rust. The process involves:
     1. **Deriving a 256-bit encryption key** using PBKDF2-HMAC-SHA256 with a fixed origin, salt, and 100,000 iterations.  
     2. **Creating a payload** containing:
        - The client name (`stan`)  
        - A random UUID token ID  
        - The issued-at timestamp (current UNIX time)  
     3. **Encrypting the payload** using AES-256-GCM with a random 12-byte nonce.  
     4. **Encoding** both the nonce and the ciphertext in Base64 and combining them to produce the final token.  

   - This token is required to request **presigned URLs** from `/api/presign` and access the main proxy endpoint. It ensures that Open STAN requests appear as if they originate from the official website.

   #### Presigned URLs
   - Before requesting stop or line data, Open STAN obtains a **presigned URL** from:
     ```
     POST /api/presign
     ```
   - The request requires the generated `X-Auth` token and a JSON body specifying the target endpoint.  
   - The response contains a presigned URL for the main API request.

   #### Proxy Request
   - Open STAN sends a POST request to `/api/proxy` with:
     ```json
     {
       "presignedUrl": "[presigned URL from previous step]",
       "href": "[target endpoint]",
       "clientName": "stan"
     }
     ```
   - The `x-auth-token` header must match the generated token.  
   - This request returns **JSON containing bus stop data**, including coordinates, stop names, and associated lines.

---

## Key Implementation Notes

- **HTML scraping for real-time data**  
  Real-time arrivals are obtained by parsing HTML from the STAN website, since no JSON endpoint exists for lines or arrivals. Open STAN extracts structured data such as line IDs, names, colors, and predicted arrival times.  
  > ⚠️ Developers cannot directly POST using `stop_area` IDs. The STAN website expects `stop_point` IDs with specific formatting and URL encoding, even though the underlying stop identifiers are derived from the stop areas.

- **Static data and stop metadata from Navitia**  
  Open STAN reverse-engineers the token generation and presigned URL process used by the STAN website to fetch bus stop data.

- **Headers and request requirements**  
  Both APIs require specific headers and request formats to respond successfully. Open STAN replicates these headers internally to avoid errors.