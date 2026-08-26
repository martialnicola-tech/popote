# 🍲 Popote

**Tes menus de la semaine, ta liste de courses chiffrée et ton batch cooking —
gratuit, hors-ligne, Suisse 🇨🇭 & France 🇫🇷.**

Application web (PWA) sans compte ni serveur : toutes les données restent dans
le navigateur de l'utilisateur.

- **Production** : https://iasmart.tech/popote/ (déployée par `.github/workflows/deploy.yml`)
- **Bêta** : https://martialnicola-tech.github.io/popote/ (GitHub Pages, `.github/workflows/pages.yml`)

## Fonctionnalités

- Planning **7 jours × 3 créneaux** (🌅 petit-déj · ☀️ midi · 🌙 soir), avec un
  nombre de convives **propre à chaque repas** — familles recomposées, cantine,
  invités du week-end
- 53 recettes complètes (ingrédients chiffrés, étapes, kcal, astuces),
  saisonnalité automatique, anti-répétition, verrouillage 🔒 et échange ↔️
- **Bons plans** : les menus privilégient les produits en action dans les
  enseignes de l'utilisateur (Migros, Coop, Lidl… / Carrefour, E.Leclerc…) —
  flux catalogue branchable via `feed/promos.json` (voir `feed/README.md`)
- Liste de courses agrégée par rayon, prix CHF/EUR, budget, partage, impression
- Plan de **batch cooking** en 4 phases avec minuteurs sonores
- **Frigo anti-gaspi** : les ingrédients déjà possédés sortent de la liste
- Repas 🍱 ×2 (restes → lunchs), stats d'économies, thème clair/sombre
- PWA installable, 100 % hors-ligne (service worker)

## Structure

```
index.html            l'app (une page)
css/app.css           styles (clair/sombre, impression)
js/data.js            ingrédients + recettes + prix CH/FR + promos démo
js/app.js             moteur (génération, courses, batch, créneaux…)
feed/                 flux catalogue « bons plans » (format documenté)
sw.js                 service worker hors-ligne
manifest.webmanifest  manifeste PWA
```

## Déploiement

Trois secrets Actions à créer pour la production : `FTP_HOST`, `FTP_USER`,
`FTP_PASS` (compte FTP Hostinger du site iasmart.tech). Chaque push sur `main`
déploie ; déclenchement manuel possible depuis l'onglet Actions.

## Développement

Aucun build : servir le dossier tel quel (`npx serve .`) ou ouvrir
`index.html`. Après modification des fichiers, incrémenter `CACHE` dans
`sw.js` pour invalider le cache hors-ligne des utilisateurs.
