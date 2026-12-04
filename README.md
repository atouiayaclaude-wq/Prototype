# Prototype

NEMA — plateforme de suivi pour une unité de gestion de la salinité de l'eau d'irrigation (palmeraies, Biskra).

Maquette web statique (un seul fichier `index.html`), bilingue arabe / français, avec une simulation en direct.
Toutes les valeurs sont des données de démonstration : aucune mesure réelle, aucun appareil connecté.

## Lancer en local

Ouvrir `index.html` dans un navigateur, ou depuis le dossier :

    python -m http.server 8000

puis http://localhost:8000

## Déploiement

Site statique : Vercel détecte `index.html` sans configuration (voir `vercel.json`).
