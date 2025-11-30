# 🤝 Contribuer

Open STAN est un projet open-source qui accueille volontiers **les contributions, rapports d’issues, demandes de fonctionnalités et pull requests**.  
Que vous corrigiez un bug, amélioriez la documentation ou ajoutiez un nouvel endpoint, votre aide est grandement appréciée.

Cette page explique comment contribuer efficacement et en cohérence avec l’architecture et les standards du projet.

---

## Workflow de Contribution

### 1. **Ouvrir une Issue (Optionnel mais Recommandé)**
Avant de commencer, vous pouvez ouvrir une issue pour :
- Proposer une nouvelle fonctionnalité  
- Signaler un bug  
- Discuter d’une question architecturale  
- Suggérer une amélioration  

Cela permet de garder tout le monde aligné et d’éviter les doublons.

---

### 2. **Suivre l’Architecture**
Lors de votre contribution, essayez de respecter la structure existante décrite dans la  
[page Architecture du wiki](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Architecture) :

- Chaque endpoint appartient au module `endpoints/`  
- Tous les types JSON publics doivent se trouver dans le module `entities/`  
- La logique partagée va dans `utils.rs`  
- La complexité doit être masquée derrière des structs propres et normalisés  
- La logique de génération du token doit rester dans `navitia_token.rs`

Respecter cette structure maintient la lisibilité et la cohérence du projet.

---

### 3. **Écrire un Code Clair et Explicite**
Open STAN privilégie la clarté au “code malin”.  
Votre code doit être :

- Facile à comprendre  
- Explicite plutôt qu’implicite  
- Doté de noms de variables significatifs  
- Commenté lorsque le comportement n’est pas évident  
- Dépourvu d’abstractions inutiles  

Si quelque chose est complexe, laissez un commentaire expliquant **pourquoi**, pas seulement *ce que ça fait*.

---

### 4. **Créer une Pull Request**
Une fois prêt :

1. Poussez vos changements dans une branche  
2. Ouvrez une pull request sur GitHub  
3. Fournissez une description claire :
   - Du problème résolu  
   - De l’approche utilisée  
   - Des limitations éventuelles  
4. Liez les issues concernées si nécessaire  

Les pull requests sont évaluées selon :
- La clarté du code  
- La cohérence architecturale  
- Les cas limites potentiels  
- L’impact sur la maintenabilité  

---

## À Propos des Tests

Open STAN ne dispose actuellement que de peu de tests automatisés, mais cela est **temporaire**.  
Une crate dédiée aux tests est prévue pour faciliter la vérification de **toutes les fonctions effectuant des requêtes**.

Une page séparée décrit les objectifs et la structure prévue :  
➡️ Consultez la **[page Tests du wiki](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Tests)**.

Les contributeurs sont encouragés à garder la testabilité en tête lorsqu’ils développent de nouvelles fonctionnalités, même avant l’arrivée de la suite de tests complète.

---

## 🙌 Merci

Chaque contribution — petite ou grande — aide à rendre Open STAN plus robuste, fiable et utile pour la communauté.

Si vous ne savez pas par où commencer, n’hésitez pas à ouvrir une issue ou poser une question !