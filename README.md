# OMNIDEV - Copilote Codeur.com

Outil d'assistance local compose d'une extension navigateur (Manifest V3, compatible Chrome et Firefox) et d'un compagnon local (`server/` + `native-host/`) pour analyser les projets Codeur.com, preparer des brouillons de reponse et pre-remplir le formulaire d'offre **sans envoi automatique**.

## Fonctionnalites principales

- **Tableau de bord (`extension/dashboard.html` / `extension/dashboard.js`)** :
  - Tri par defaut sur **Plus recentes** (avec options de tri par score ou budget, filtre par statut et recherche texte).
  - Affichage du logo `image3.jpg` dans l'en-tete et l'onglet du tableau de bord.
  - Bouton **Ouvrir + Pre-remplir (1 clic)** qui ouvre ou active l'onglet du projet, declenche l'ouverture du formulaire d'offre et pre-remplit les champs sans soumettre la candidature.
- **Widget sur fiche projet (`extension/content.js`)** :
  - Affichage de `image3.jpg` et chargement instantane des brouillons connus depuis le serveur local.
  - Remplissage automatique des champs visibles des l'apparition du formulaire **Mon offre** apres un clic sur **Faire une offre** (lorsqu'un brouillon est present), tout en conservant le bouton de pre-remplissage manuel.
- **Serveur local & Native Host (`server/` et `native-host/`)** :
  - API locale sur `127.0.0.1:3737` (gestion des flux RSS, brouillons, configuration et journaux).
  - Hote natif `com.omnidev.codeur_host` pour demarrer/arreter le service local depuis le navigateur.

## Preparation et distribution

- **Extension (`dist/extension/` -> `dist/omnidev-extension.zip`)** : archive contenant `manifest.json` a la racine, prete pour les tests et la soumission/signature sur les boutiques d'extensions (Chrome Web Store et Firefox Add-ons / AMO).
- **Compagnon local (`dist/companion/`)** : regroupe `server/` et `native-host/` sans fichiers temporaires ni journaux. Lors d'un deploiement sur une autre machine, verifier les chemins absolus dans les manifestes JSON (`com.omnidev.codeur_host.chrome.json`, `com.omnidev.codeur_host.json`) et les scripts (`.cmd` / `.bat` / `.vbs`) ainsi que la disponibilite de `node.exe`.

## Confidentialite (RGPD) et conditions d'utilisation

- **Confidentialite (RGPD)** : le traitement des annonces, brouillons et configurations s'effectue en local sur `127.0.0.1:3737`. Evite d'enregistrer des donnees personnelles sensibles inutiles dans les fichiers locaux et conserve les donnees de test/etat hors des archives de distribution.
- **Conditions d'utilisation des plateformes tierces** : cet outil prepare des brouillons et pre-remplit les champs d'offre, mais laisse la validation finale et l'envoi sous ta responsabilite humaine. Respecte les conditions generales d'utilisation, les limites de requetes et les regles de la plateforme Codeur.com ainsi que celles des boutiques d'extensions.