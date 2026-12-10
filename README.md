# Prospect Dakar · CRM des PME

Application web de prospection pour les PME de Dakar et de sa banlieue : capture de fiches Google Maps, tableur de prospects, pipeline, relances WhatsApp, rendez-vous et tableau de bord.

## Déploiement sur Vercel

1. Sur [vercel.com/new](https://vercel.com/new), importez ce dépôt GitHub.
2. Framework : **Other**. Pas de commande de build, dossier de sortie : la racine.
3. Cliquez sur **Deploy**. Chaque `git push` met ensuite le site à jour automatiquement.

## Fonctionnement

- Site statique : `index.html` contient toute l'application.
- Les données sont enregistrées dans le navigateur de chaque utilisateur (localStorage). Pensez à faire des sauvegardes depuis **Réglages → Sauvegarde (.json)**, que vous pourrez restaurer sur un autre appareil.
- Installable sur téléphone : ouvrez le site, puis « Ajouter à l'écran d'accueil ».
- Fonctionne hors connexion une fois chargé (service worker `sw.js`).

## Fichiers

| Fichier | Rôle |
| --- | --- |
| `index.html` | L'application |
| `manifest.webmanifest`, `icons/` | Installation sur téléphone |
| `sw.js` | Mode hors connexion |
| `vercel.json` | En-têtes et réglages Vercel |
