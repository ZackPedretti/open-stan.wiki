# 🧪 Tests

Open STAN dispose actuellement de très peu de tests automatisés, mais cela est **temporaire**.  
Une librairie de tests est prévue, et cette page explique à la fois l’état actuel et la stratégie de test future.

L’objectif est de rendre tous les endpoints, la logique de parsing et les utilitaires internes **entièrement testables**, sans avoir besoin d’appeler les API réelles de STAN ou Navitia.

---

## 🚧 Situation actuelle

Les handlers des endpoints d’Open STAN dépendent d’un `reqwest::Client` partagé et n’exposent que leurs fonctions `router()`.  
Ceci est propre sur le plan architectural, mais complique les tests end-to-end car :

- Les handlers effectuent des **requêtes HTTP externes réelles**  
- Il n’existe actuellement aucun mécanisme pour **simuler ou intercepter** ces requêtes  
- Le site STAN et l’API Navitia ne fournissent pas d’environnements de test stables  
- La logique de parsing dépend d’HTML/JSON externes qui changent fréquemment  
- Tester les fonctions internes impliquerait de modifier l’architecture, soit en rendant des fonctions privées publiques, soit en alourdissant les fichiers d’endpoint avec des tests d’intégration internes

Pour ces raisons, les tests complets des endpoints ne sont pas encore implémentés—mais ils sont prévus.

---

## Stratégie de test future

Une crate dédié, provisoirement nommé **reqwest-rewire**, sera créé pour permettre des tests fiables des endpoints sans modifier le code de production.

### Qu’est-ce que reqwest-rewire ?

`reqwest-rewire` est une crate léger conçu pour envelopper `reqwest::Client` et supporter la réécriture transparente des URL.  
Il permet à la suite de tests de rediriger les appels API externes vers des serveurs locaux simulés ou des fixtures statiques.

### Exemple de règle de réécriture

```json
{
    "https://real-api.com/" : "http://localhost:3000/real-api-mock/"
}
```

### Signification

Cette règle signifie :

- Toute requête vers  
  `https://real-api.com/...`  
  devient  
  `http://localhost:3000/real-api-mock/...`

### Pourquoi c’est utile

Grâce à ce mécanisme, Open STAN pourra :

- Tester **directement les routers des endpoints** avec un client rewire  
- Remplacer les services externes par des **mocks locaux déterministes**  
- Tester le parsing HTML en utilisant des **fixtures HTML factices**  
- Simuler des conditions de données en temps réel ou statiques  
- Éviter d’utiliser le site STAN ou l’API Navitia réels pendant les tests

Cette approche permet des tests d’intégration complets **sans toucher au code de production** et sans introduire de frameworks de mock lourds.

---

## Structure du dossier de tests

Les tests vivront dans le répertoire `/tests`, suivant l’organisation standard des tests d’intégration en Rust :

Affiché en texte brut (pas en bloc de code) :

    tests/
    ├── arrivals_test.rs
    ├── stops_test.rs
    ├── lines_test.rs
    └── data/
        ├── arrivals_sample.html
        ├── lines_sample.html
        └── stops_sample.json

### Le dossier `data/`

Ce dossier contiendra :

- Des pages HTML factices reproduisant les réponses du frontend STAN  
- Des payloads JSON simulant Navitia  
- Toute fixture supplémentaire nécessaire pour simuler des API externes

Tous les tests des endpoints chargeront ces fixtures et vérifieront que le parsing est correct et robuste.

---

## 🧪 Que sera testé ?

Une fois la suite de tests mise en place, les domaines suivants seront couverts :

### ✔ Comportement des endpoints  
En utilisant uniquement `router()` et un client rewire :
- `/lines`  
- `/stops`  
- `/arrivals`  

### ✔ Parsing HTML  
Vérification que le parser extrait correctement :
- Les numéros de lignes  
- Les couleurs  
- Les horaires d’arrivée  
- Les directions  

### ✔ Génération de token  
Vérification de la cohérence de :
- La dérivation de clé PBKDF2  
- Le chiffrement AES-GCM  
- Le format Base64 du payload  

### ✔ Fonctions utilitaires  
Test des helpers réutilisables dans `utils.rs`.

---

## Résumé

Le support des tests pour Open STAN est en cours de construction, mais un plan clair existe :

- Une crate `reqwest-rewire` permettra de tester les endpoints  
- Les tests s’exécuteront localement sans appels réseau externes  
- Les données mock déterministes assureront la stabilité  
- Une couverture complète du routing, du parsing et de la logique de token est prévue

Pour les contributeurs :  
Même si les tests ne sont pas encore implémentés, merci de garder la testabilité en tête lors de l’écriture de nouveau code, en particulier pour le parsing et la gestion des requêtes.

Lorsque le framework de test sera prêt, cette page sera mise à jour.

Si vous souhaitez contribuer à l’infrastructure de test ou aider à construire `reqwest-rewire`, votre aide sera la bienvenue !
