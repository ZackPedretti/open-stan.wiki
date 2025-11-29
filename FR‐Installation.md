# 📦 Installation

Open STAN peut être exécuté localement ou en production avec Docker, ou vous pouvez le compiler à partir des sources en utilisant Rust. Choisissez la méthode qui convient le mieux à votre environnement.

---

## Option 1 — Utiliser Docker (recommandé)

Open STAN est livré avec un **Dockerfile prêt pour la production**, qui crée une image Debian légère contenant le binaire Rust compilé.

### Prérequis
- Docker

### Cloner le dépôt
```bash
git clone https://github.com/ZackPedretti/open-stan
cd open-stan
```

### **Construire l’image Docker**
```bash
docker build -t open-stan .
```

### **Lancer le serveur**
```bash
docker run -p 3000:3000 open-stan
```

L’API sera maintenant accessible à :
```
http://localhost:3000
```

### Notes

- Le serveur écoute sur le port 3000 (tel que défini dans le Dockerfile)  
- Le binaire est **stripped** pour réduire la taille de l’image et améliorer la performance au démarrage  
- Le port 3000 de l’hôte est mappé sur le port 3000 dans le conteneur (`-p 3000:3000`)

---

## Option 2 — Construire à partir des sources (Rust)

Si vous préférez exécuter Open STAN sans Docker :

### Prérequis
- Rust version 1.91 ou supérieure  
- Cargo installé

### Cloner le dépôt
```bash
git clone https://github.com/ZackPedretti/open-stan
cd open-stan
```

### Compiler et lancer
```bash
cargo run --release
```

L’API sera maintenant accessible à :
```
http://localhost:3000
```

---

## Conseils
- Docker est recommandé pour les environnements de production afin d’isoler les dépendances et simplifier le déploiement  
- Si vous exécutez directement avec Rust, assurez-vous que votre serveur dispose d’une version compatible de Rust et des bibliothèques système nécessaires (`ca-certificates`, etc.)

---

## Améliorations futures
- Créer une image Docker plus légère avec **musl** serait intéressant, mais je n’ai pas trouvé de solution fonctionnelle car la crate `reqwest` utilise OpenSSL.

Voir le [Guide d’utilisation](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Guide-d'utilisation) pour explorer les endpoints et des exemples de requêtes.
