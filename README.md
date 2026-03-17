# TP — Docker & GitHub Actions CI/CD

## Contexte 

Vous avez déjà réalisé le TP JUnit 5 sur le projet Boutique. Vous disposez d'un
projet Maven fonctionnel avec des tests unitaires.
Ce TP a pour objectif de dockeriser l'application, puis de mettre en place un
pipeline CI/CD GitHub Actions qui exécute les tests, construit l'image Docker et
la pousse automatiquement vers GitHub Container Registry (ghcr.io) à chaque
push.
