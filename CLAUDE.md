# Garlop GPS — notes pour les prochaines sessions

App de navigation Expo / React Native (iOS, Android **et web**), données HERE. Voir `README.md` et `AGENTS.md`.
Séparée du dépôt `garlop31/Garlop` (où vit l'app musicale **Onde**) en décembre 2026.

- Version web publiée par GitHub Pages depuis **`docs/` sur `main`** : https://garlop31.github.io/garlop-gps/
  - `docs/` est **généré** par `npm run deploy:web` : ne pas l'éditer à la main.
  - `experiments.baseUrl` (app.json) = `/garlop-gps` ; service worker `public/sw.js`, portée `/garlop-gps/`.
  - `docs/.nojekyll` est indispensable (sinon GitHub Pages ignore `_expo/`) : `publish-web.js` le crée.
- L'ancienne adresse `https://garlop31.github.io/Garlop/gps/` redirige ici (même domaine : les données
  localStorage `gps.*` et IndexedDB `gps-backup` sont partagées, rien à migrer).

## Feuille de route (demandée par l'utilisateur)
- **Plus tard : publier en vraie application mobile** (l'utilisateur a un iPhone) : compte Apple Developer,
  build EAS, icônes natives, éventuellement guidage en arrière-plan (expo-task-manager) et choix de fichier
  pour l'import de sauvegarde.
- Option : comptes + synchronisation en ligne (Supabase/Firebase). Non fait (protections locales + export suffisent).

## Règles
- Données utilisateur en double copie (localStorage + IndexedDB) côté web, avec export/import de sauvegarde.
  L'utilisateur ouvre la PWA dans DuckDuckGo (site « protégé »), sur iPhone.
- Aucune clé API dans le dépôt : la clé HERE est saisie dans l'app ; `deploy:web` refuse de publier si la clé
  du `.env` se retrouve dans les fichiers générés.
- Textes de l'interface en français.
