# MIRA — Miroir intelligent, styliste IA personnel

Projet de Marketing Digital (ESSECT, 2e année, 2026) : Chapitre 2, « De l'idéation à la conception d'une application intelligente ».

## Liens en ligne

| Livrable | URL |
|---|---|
| Site du projet MIRA (avec démo interactive) | https://mira-miroir-intelligent.vercel.app |
| Portfolio de Marah Bouzid | https://marah-bouzid-portfolio.vercel.app |
| Dossier de conception (7 étapes, PDF) | [`docs/MIRA_Conception_7_etapes.pdf`](docs/MIRA_Conception_7_etapes.pdf) |

## Contenu du dépôt

```
CC/
├── smart-mirror/index.html          # Site vitrine MIRA + démo interactive
├── portfolio/index.html             # Portfolio de Marah Bouzid (d'après son CV)
└── docs/MIRA_Conception_7_etapes.pdf
```

Les deux sites sont des pages HTML autonomes (HTML, CSS et JavaScript, sans dépendance à compiler). Pour les ouvrir en local, il suffit d'ouvrir `index.html` dans un navigateur.

## Le projet en bref

- **Problème** : choisir une tenue prend du temps ; on hésite et on porte toujours les mêmes pièces.
- **Solution** : un miroir connecté qui propose des tenues complètes à partir des vêtements que l'on possède déjà, selon la météo, l'occasion et ses goûts.
- **Approche IA** : RAG (garde-robe numérique, préférences, règles de style) + trois agents (Archiviste, Styliste, Contrôleur), avec validation finale par l'utilisateur.
- **Responsabilité** : reconnaissance faciale exécutée localement, aucune image du corps conservée, aucun commentaire sur le physique.

## À propos de la démo

Dans le site, le moteur de recommandation est un **algorithme de règles exécuté dans le navigateur**. Il *simule* le comportement attendu de l'IA et n'appelle aucun modèle. La météo vient en direct de l'API publique [Open-Meteo](https://open-meteo.com) (Tunis). Les goûts (« J'adore » / « Pas pour moi ») sont gardés dans le `localStorage` du navigateur.

## Déploiement

Les deux sites sont déployés sur Vercel comme sites statiques (deux projets distincts). Pour les publier aussi avec GitHub Pages : *Settings → Pages → Deploy from branch → main / (root)*. Ils seront alors accessibles à `/smart-mirror/` et `/portfolio/`.
