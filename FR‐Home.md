# 🚌 Open STAN — Accueil
Open STAN est une API REST open-source et communautaire qui fournit des données de transport public pour Nancy, France.  
Comme STAN ne propose pas d’API publique pour les développeurs, ce projet a **reverse-engineered** les endpoints utilisés par le site officiel et les rend accessibles via une interface REST propre, documentée et stable.

# 🚀 Liens rapides
- [Qu’est-ce qu’Open STAN ?](#quest-ce-quopen-stan-)
- [Installation](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Installation)
- [Guide d’utilisation](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Guide-d'utilisation)
- [Fonctionnement Interne](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Fonctionnement-Interne)
- [Architecture](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Architecture)
- [Contribuer](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Contribuer)
- [Tests](https://github.com/ZackPedretti/open-stan/wiki/FR%E2%80%90Tests)

Open STAN facilite la création d’outils, de tableaux de bord et d’applications utilisant des données de mobilité en temps réel pour les développeurs, chercheurs et projets communautaires locaux.

---

# Qu’est-ce qu’Open STAN ?
Open STAN est une API REST open-source et communautaire qui centralise et normalise les données de transport public pour Nancy, France. Contrairement à des projets qui reposent sur une API publique publiée, Open STAN a été créé en **reverse-engineerant** le site web de STAN pour extraire les endpoints utilisés par le frontend officiel, puis en les enveloppant dans une interface REST stable et facile à utiliser pour les développeurs.

---

## Pourquoi ce projet existe
- Les données officielles de STAN ne sont pas publiées via une API publique. Le site web fournit les informations, mais pas de manière pratique ou documentée pour les développeurs.  
- Open STAN rend ces données faciles à exploiter en normalisant les réponses, en fournissant des endpoints cohérents (lignes, arrêts, horaires, arrivées en temps réel) et en proposant un service léger et auto-hébergeable.

---

## Pour qui est-ce ?
- Développeurs créant des applications ou des tableaux de bord pour le réseau STAN.  
- Chercheurs et passionnés souhaitant accéder aux données de mobilité de manière programmatique.  
- Projets communautaires locaux bénéficiant de données de transport ouvertes et réutilisables.

---

## Caractéristiques principales
- Dérivé des requêtes du frontend du site STAN — le projet documente et centralise les endpoints utilisés par le site officiel.  
- Léger et auto-hébergeable — exécutable localement ou sur votre propre serveur.  
- Open-source — contributions, signalements de bugs et forks sont les bienvenus sous licence MIT / Apache-2.0.  
- Pratique — expose facilement des endpoints pour lignes, arrêts, horaires et arrivées quasi temps réel, pour un développement rapide.

---

## Note rapide sur l’éthique et l’utilisation
Open STAN récupère les données disponibles publiquement sur le site de STAN ; toutefois, soyez respectueux : respectez les conditions d’utilisation du service original, évitez les patterns de scraping abusifs et appliquez un cache et des limites de requêtes raisonnables. Si STAN publie une API officielle à l’avenir, ce projet pourra s’adapter pour l’utiliser à la place.
