# Finances · Suivi des comptes

Petite application web pour suivre l'épargne du foyer mois par mois : Livret A, PER LBP, PEE/PER Tommy (Amundi CL), PEE et PER Anaïs (Amundi CASTOR), PEA (Boursorama) et Bitcoin.

## Mise en ligne sur GitHub Pages

1. Déposer **tous** les fichiers à la racine du dépôt : `index.html`, `styles.css`, `app.js`, `logo.svg`, `manifest.webmanifest`, `sw.js` et les icônes `.png`.
2. Sur GitHub : **Settings → Pages → Build and deployment**, choisir *Deploy from a branch*, la branche `main` et le dossier `/ (root)`.
3. Après une minute environ, l'application est disponible à l'adresse `https://<utilisateur>.github.io/<dépôt>/`.

## Installer comme une application

- **iPhone** : ouvrir le site dans **Safari**, puis toucher Partager → **Sur l'écran d'accueil**.
- **Android** : ouvrir le site dans **Chrome**, puis toucher ⋮ → **Installer l'application** (ou « Ajouter à l'écran d'accueil »).

L'application s'ouvre alors en plein écran, sans barre de navigateur, et fonctionne aussi hors connexion.

## Utilisation

- **Suivi** : saisir le montant de chaque compte. L'enregistrement est automatique. La touche *Entrée* passe au compte suivant. Les calculs sont acceptés (`1200+350`, `15k`).
- Seuls le **mois en cours** et le **mois précédent** sont modifiables. Les mois plus anciens sont verrouillés.
- Un compte laissé vide reprend la dernière valeur connue (affichée en gris). Le bouton *Reprendre les montants manquants* la recopie d'un clic.
- Pour chaque mois, ces sections sont facultatives : **objectifs** (à cocher, mis en avant une fois validés), **événements** (dépense exceptionnelle, prime, observation) et **placements prévus** pour le mois suivant. Ces placements sont rappelés le mois venu.
- Couleurs : vert = disponible tout de suite (Livret A, BTC), orange = bientôt accessible (PEE Anaïs, PEA), rouge = bloqué.
- **Graphiques** : évolution du patrimoine par disponibilité, évolution par compte, variation mensuelle, répartition, repères (meilleur mois, projection, primes et dépenses) et objectifs atteints.

## Données

Les données sont enregistrées **dans le navigateur** (localStorage). Elles ne sont envoyées nulle part, et elles ne sont pas partagées entre appareils.
Dans l'onglet **Données** :
- *Exporter (.json)* crée une sauvegarde. Il est conseillé d'en faire une régulièrement.
- *Importer* restaure une sauvegarde ou transfère les données sur un autre appareil.
- *Exporter le tableau (.csv)* produit un fichier à ouvrir dans Excel.

## Modifier la liste des comptes

Dans `app.js`, le tableau `ACCOUNTS` en haut du fichier définit chaque compte : nom, sous-titre, disponibilité (`green`, `orange` ou `red`) et couleur du graphique.
