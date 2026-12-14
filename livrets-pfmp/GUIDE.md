# Livrets PFMP – TMSPC : guide d'installation

L'application tient dans ce dossier (4 fichiers : `index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`).
Il n'y a rien à installer : c'est une page web qui fonctionne **sans réseau** une fois ouverte une première fois.

---

## 1. Essayer tout de suite sur l'ordinateur

Double-cliquez sur `index.html` : l'application s'ouvre dans le navigateur.
(Dans ce mode « fichier », le hors-ligne automatique et la synchro Drive ne sont pas actifs : il faut l'étape 2.)

## 2. Mettre l'application sur la tablette (une seule fois, ~5 min)

La tablette doit pouvoir ouvrir l'application par une adresse web. Le plus simple et gratuit :

**Option A – Netlify (le plus rapide)**
1. Créez un compte gratuit sur https://app.netlify.com
2. Menu *Sites* › *Add new site* › *Deploy manually*, puis **glissez le dossier `livrets-pfmp`** dans la page.
3. Netlify vous donne une adresse du type `https://xxxx.netlify.app` (renommable dans *Site configuration*).

**Option B – GitHub Pages** : créez un dépôt, déposez-y les 4 fichiers, activez *Settings › Pages*.

Puis, **sur la tablette** :
1. Ouvrez l'adresse dans **Chrome** (Android) ou **Safari** (iPad).
2. Ajoutez-la à l'écran d'accueil :
   - Android/Chrome : menu ⋮ › *Ajouter à l'écran d'accueil* (ou *Installer l'application*)
   - iPad/Safari : bouton Partager › *Sur l'écran d'accueil*
3. Lancez l'application depuis l'icône. Elle fonctionne ensuite **sans connexion** (atelier, entreprise…).

> Les grilles sont enregistrées automatiquement dans la tablette à chaque touche.
> Sur iPad, utilisez toujours l'icône de l'écran d'accueil (Safari peut effacer les données des sites non installés).

## 3. Activer la synchronisation Google Drive (recommandé, ~10 min, une seule fois)

Google exige que chaque application déclare un « ID client ». Il est gratuit :

1. Allez sur https://console.cloud.google.com avec le compte Google dont vous utilisez le Drive.
2. En haut : *Sélectionner un projet* › **Nouveau projet** › nom « Livrets PFMP » › Créer.
3. Menu ☰ › *API et services* › **Bibliothèque** › cherchez **Google Drive API** › **Activer**.
4. Menu ☰ › *API et services* › **Écran de consentement OAuth** (ou *Google Auth Platform*) :
   - Type d'utilisateur : **Externe** ; nom de l'application « Livrets PFMP » ; votre e-mail.
   - Dans *Audience / Utilisateurs test* : **ajoutez votre propre adresse Gmail**.
5. Menu ☰ › *API et services* › **Identifiants** › *Créer des identifiants* › **ID client OAuth** :
   - Type : **Application Web**
   - *Origines JavaScript autorisées* : l'adresse de l'étape 2, **sans** barre finale
     (ex. `https://livrets-pfmp.netlify.app`)
   - Créer, puis **copiez l'ID client** (`…apps.googleusercontent.com`).
6. Dans l'application : ⚙ **Réglages** › collez l'ID client › Enregistrer › autorisez l'accès Google.

Ensuite :
- Le bouton en haut à droite indique l'état : **☁ Synchronisé**, **✈ Hors ligne · n à synchroniser**, ou **☁ Synchroniser** (touchez-le).
- Hors ligne, tout est gardé sur la tablette ; dès que le réseau revient, touchez le bouton pour envoyer.
- Dans votre Drive, un dossier **« Livrets PFMP TMSPC »** contient le fichier de synchro
  (`Livrets_PFMP_TMSPC_synchro.json`) et les fichiers Excel que vous y envoyez.
- Sur un autre appareil (PC, 2ᵉ tablette) : même adresse, même ID client → vous retrouvez toutes les grilles.
  Si une même grille a été modifiée à deux endroits, c'est la version la plus récente qui est gardée.

> Pas envie de configurer Google ? Utilisez **💾 Sauvegarde / Restauration** sur l'accueil :
> la sauvegarde `.json` peut être enregistrée directement dans Drive via le bouton Partager de la tablette,
> et restaurée sur n'importe quel appareil.

---

## Utilisation au quotidien

1. **＋ Nouvelle grille** → Nom et Prénom (obligatoires), entreprise, tuteur… → choisissez **une seule situation** :
   C4.1 Maintenance améliorative, C4.2 Modification ou C4.3 Modernisation.
2. Avec le tuteur, touchez **N.E / 0 / 1 / 2 / 3** pour chaque indicateur (re-toucher = effacer).
   La barre du bas affiche en direct la couverture, la note brute et la note proposée.
3. **Bilan** : bonification +0 / +0,5 / +1, appréciation, signatures au doigt du tuteur et de l'enseignant.
4. **📄 PDF** : choisir « Enregistrer au format PDF » → grille au format du livret, sur une page.
   **📊 Excel** : fichier `.xlsx` avec les croix, les pondérations et les **formules de calcul**
   (si vous changez une croix dans Excel, la note se recalcule).
   **Exporter toutes les grilles** (accueil) : un classeur avec un récapitulatif + une feuille par élève.

### Calcul (identique au livret)
- Taux de couverture = somme des poids des indicateurs évalués (0 à 3 ; N.E et vides exclus).
- Note brute = Σ (poids × niveau / 3) ÷ taux × 12.
- Note proposée = note brute arrondie au ½ point + bonification (0 à 1), plafonnée à 12.
- Si le taux est inférieur à 50 %, la note est signalée **non recevable**.
