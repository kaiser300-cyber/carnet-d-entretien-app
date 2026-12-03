# Carnet Auto – version application installable (PWA)

Ce dossier contient tout ce qu'il faut : `index.html` (l'application), `manifest.webmanifest`, `sw.js` (fonctionnement hors ligne) et les icônes.
**Gardez tous les fichiers ensemble, dans le même dossier.**

## 1. Mettre l'application en ligne (gratuit, 2 minutes)
L'installation sur téléphone exige une adresse en **https**. Choisissez l'une des deux méthodes.

**Netlify (le plus simple)**
1. Allez sur https://app.netlify.com/drop (création de compte gratuite).
2. Faites glisser le **dossier** `carnet-auto-pwa` dans la zone indiquée.
3. Netlify vous donne une adresse du type `https://xxxx.netlify.app`. Vous pouvez la renommer dans « Site settings ».

**GitHub Pages**
1. Créez un dépôt public sur github.com et envoyez-y les fichiers du dossier.
2. Settings → Pages → Branch `main` → Save. L'adresse apparaît au bout d'une minute.

## 2. Installer sur le téléphone
- **Android (Chrome)** : ouvrez l'adresse, menu ⋮ → « Installer l'application » (ou « Ajouter à l'écran d'accueil »).
- **iPhone (Safari uniquement)** : ouvrez l'adresse, bouton Partager → « Sur l'écran d'accueil ».
- **Ordinateur (Chrome/Edge)** : icône d'installation dans la barre d'adresse.

Ouvrez l'application **une première fois avec internet** : les polices et la bibliothèque PDF sont alors mémorisées, puis tout fonctionne hors ligne.

## 3. Mettre à jour plus tard
Remplacez les fichiers sur Netlify/GitHub. Pour que tout le monde récupère la nouvelle version, changez aussi le numéro dans `sw.js` (`carnet-auto-v1` → `carnet-auto-v2`).

## Bon à savoir
- **Vos données restent sur le téléphone** (pas de serveur). Faites régulièrement « Sauvegarder mes données » (onglet Plus) : le fichier contient aussi les photos. Pour changer de téléphone, installez l'application puis « Restaurer une sauvegarde ».
- **Notifications** : l'alerte s'affiche à l'ouverture de l'application. Pour être prévenu application fermée, utilisez « Ajouter à mon agenda (.ics) ». Sur iPhone, les notifications demandent iOS 16.4 ou plus et l'application installée sur l'écran d'accueil.
- **OBD Bluetooth** : fonctionne avec Chrome sur Android et ordinateur, pas sur iPhone.
- Un téléphone installé via un navigateur différent aura ses propres données : utilisez toujours la même installation, ou la sauvegarde pour transférer.
