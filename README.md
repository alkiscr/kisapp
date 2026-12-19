# Kisapp

Application web pour gérer les ventes : clients, factures, paiements et dettes, stock, archives et rapports, avec envoi du rapport par WhatsApp. Un seul fichier `index.html`, sans serveur ni base de données. Elle s'installe sur le téléphone et fonctionne hors ligne après la première ouverture.

## Déployer sur GitHub Pages (depuis un téléphone)

1. Créez un dépôt (par exemple `kisapp`) sur github.com.
2. Dans Chrome, ouvrez `https://github.com/VOTRE-NOM/kisapp/upload/main`.
3. Envoyez les fichiers : `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` (et `README.md`). Appuyez sur **Commit changes**.
4. **Settings → Pages → Deploy from a branch → main → / (root) → Save**.
5. Après 1 à 2 minutes, l'application est sur `https://VOTRE-NOM.github.io/kisapp/`.

## Installer sur le téléphone

- **Android (Chrome)** : menu ⋮ → **Installer l'application**.
- **iPhone (Safari)** : bouton Partager → **Sur l'écran d'accueil**. Créer ses données dans l'application installée, pas dans Safari (les deux sont séparés).

## Mettre à jour

Renvoyez `index.html` (et `sw.js`) sur GitHub avec les mêmes noms. À la prochaine ouverture avec internet, la nouvelle version se charge. Les données restent sur le téléphone.

## Données

Elles sont enregistrées dans le navigateur de chaque appareil (pas sur GitHub) et ne se synchronisent pas entre appareils. Vider les données du navigateur les efface. Il n'y a pas encore de sauvegarde ou d'export intégré.

Le logo large `logo-kisapp.png` est fourni pour vos visuels ; il n'a pas besoin d'être déployé.
