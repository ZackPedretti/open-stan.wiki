# 🛠 Fonctionnement Interne

Open STAN fournit une API REST conviviale pour les développeurs du système de transport public de Nancy en réutilisant les API internes utilisées par le site officiel de STAN. Comme aucune API publique officielle n’est disponible, Open STAN combine **scraping HTML**, **génération de tokens** et **appels API pré-signés** pour fournir des données de transport en temps réel et statiques dans un format normalisé.

---

## APIs internes utilisées

Open STAN s’appuie sur **deux APIs internes** :

### 1. **API du site STAN (`https://www.reseau-stan.com/`)**  
   Principalement utilisée pour les **données en temps réel** comme les arrivées des bus. Open STAN interagit avec deux endpoints principaux :

   #### GET `/`
   - Retourne le HTML de la page d’accueil du site STAN.  
   - Open STAN analyse ce HTML pour récupérer les **informations sur les lignes de bus**, incluant le numéro, le nom, la couleur et le code de la ligne.  
   - Ce scraping est nécessaire car l’API officielle ne propose pas de endpoint pour les lignes, et certains attributs (comme le numéro de ligne) ne sont disponibles que via ce HTML.  

   #### POST `/?type=476`
   - Utilisé pour récupérer les **arrivées en temps réel** à un arrêt spécifique.  
   - Les requêtes doivent inclure les headers suivants :
     ```
     Content-Type: application/x-www-form-urlencoded; charset=UTF-8
     X-Requested-With: XMLHttpRequest
     ```
     Sans ces headers, l’API renvoie une erreur "Ajax only".  

   - Le corps de la requête doit être **URL-encodé** et spécifier un **stop point**, et non un stop area :
     ```
     requete=tempsreel_submit&requete_val%5Barret%5D=stop_point%3AGST%3ASP%3ATRBLA0
     ```
     > ⚠️ Il est **impossible** de remplacer simplement par l’ID du stop area, par exemple `stop_area:GST:SA:TRBLA`. La requête exige un format `stop_point` avec un encodage spécifique, même si les identifiants sous-jacents restent les mêmes.  
     > Le format exact n’est pas entièrement documenté publiquement, mais implique :
     > - Utiliser `stop_point` au lieu de `stop_area`  
     > - URL-encoder la valeur, remplaçant les caractères comme `:` par `%3A`  
     > - Ajouter un suffixe interne (souvent `0`) pour correspondre à ce que le site attend  

   - Le endpoint retourne du **HTML**, qu’Open STAN analyse pour extraire les arrivées avec la ligne, la direction et l’heure d’arrivée.

---

### 2. **API basée sur Navitia (`https://nws-main.hove.io/api/`)**  
   Principalement utilisée pour les **horaires statiques et les métadonnées des arrêts**. Cette API fournit les informations non temps réel du site STAN.

   #### Génération de token (`X-Auth`)
   - Les requêtes vers cette API nécessitent des tokens d’authentification :
     - `'X-Auth'` pour `/api/presign`  
     - `'x-auth-token'` pour `/api/proxy`  
   - Open STAN reproduit la génération de token cryptographique du site en Rust. Le processus implique :
     1. **Dériver une clé de chiffrement de 256 bits** avec PBKDF2-HMAC-SHA256, un origin fixe, un sel, et 100 000 itérations.  
     2. **Créer un payload** contenant :
        - Le nom du client (`stan`)  
        - Un token ID aléatoire (UUID)  
        - Le timestamp d’émission (temps UNIX courant)  
     3. **Chiffrer le payload** avec AES-256-GCM et un nonce aléatoire de 12 octets.  
     4. **Encoder** le nonce et le ciphertext en Base64 et les combiner pour produire le token final.  

   - Ce token est requis pour obtenir des **URLs pré-signées** via `/api/presign` et accéder au endpoint proxy principal. Il garantit que les requêtes Open STAN apparaissent comme provenant du site officiel.

   #### URLs pré-signées
   - Avant de récupérer les données d’arrêts ou de lignes, Open STAN obtient une **URL pré-signée** via :
     ```
     POST /api/presign
     ```
   - La requête nécessite le token `X-Auth` généré et un corps JSON spécifiant le endpoint cible.  
   - La réponse contient l’URL pré-signée pour la requête principale.

   #### Requête proxy
   - Open STAN envoie une requête POST à `/api/proxy` avec :
     ```json
     {
       "presignedUrl": "[URL pré-signée de l’étape précédente]",
       "href": "[endpoint cible]",
       "clientName": "stan"
     }
     ```
   - Le header `x-auth-token` doit correspondre au token généré.  
   - Cette requête retourne du **JSON contenant les données des arrêts**, incluant coordonnées, noms et lignes associées.

---

## Notes importantes d’implémentation

- **Scraping HTML pour les données temps réel**  
  Les arrivées en temps réel sont obtenues en analysant le HTML du site STAN, car aucun endpoint JSON n’existe pour les lignes ou les arrivées. Open STAN extrait des données structurées telles que IDs de ligne, noms, couleurs et heures d’arrivée prévues.  
  > ⚠️ Les développeurs ne peuvent pas POST directement avec des IDs `stop_area`. Le site STAN attend des IDs `stop_point` avec un formatage spécifique et un encodage URL, même si les identifiants sous-jacents proviennent des stop areas.

- **Données statiques et métadonnées des arrêts depuis Navitia**  
  Open STAN reverse-engineer la génération de token et le processus des URLs pré-signées pour récupérer les données des arrêts.

- **Headers et formats de requête**  
  Les deux APIs nécessitent des headers et formats spécifiques pour répondre correctement. Open STAN les reproduit en interne pour éviter les erreurs.
