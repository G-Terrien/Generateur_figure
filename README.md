# Generateur_figure

Générateur de repères cartésiens vides personnalisables, prêts pour l'impression PDF et la projection en classe. Application web autonome : un seul fichier HTML, sans serveur.

## Utilisation

Ouvrir `generateur reperes.html` dans un navigateur (connexion requise uniquement pour l'export PDF, via CDN jsPDF + svg2pdf.js).

### Fonctionnalités

- **Bornes des axes** : `xmin`, `xmax`, `ymin`, `ymax` (validation : `xmin < xmax`, `ymin < ymax`).
- **Unité & subdivisions** : pas des graduations principales personnalisable sur chaque axe (ex. 1, 2, 10, 0,5 — la virgule décimale française est acceptée), et 1, 2, 4, 5 ou 10 subdivisions de cette unité.
- **Dimensions** : hauteur min / max en cm (contraintes respectées à l'impression), option repère orthonormé.
- **Affichage** : quadrillage principal / secondaire, graduations chiffrées, noms des axes (x, y) et origine O, flèches, épaisseur des traits.
- **Mode vidéoprojecteur** : plein écran, panneau masqué, contraste renforcé, fond blanc ou sombre (tableau noir), zoom de la figure (boutons +/−, 100 %, ou Ctrl + molette), retour par `Échap` ou bouton discret.
- **Éditeur ajustable** : la largeur du panneau de contrôle se règle en glissant le séparateur central (mémorisée entre les sessions).
- **Plusieurs repères par feuille** : 1, 2, 3, 4 ou 6 repères par A4, à l'impression comme à l'export PDF, répartis en grille et centrés.
- **Export PDF vectoriel** : A4 portrait ou paysage, repère centré, dimensions respectées.

### Rendu

Le repère est tracé en **SVG** : netteté parfaite au vidéoprojecteur, à l'impression et à tout niveau de zoom. Mise à jour instantanée à chaque modification des paramètres.

## Détails techniques

- Fichier unique `generateur reperes.html` (HTML + CSS + JavaScript intégrés).
- Si 0 n'appartient pas à l'intervalle d'un axe, celui-ci est placé sur le bord du repère.
- Export : `jsPDF` + `svg2pdf.js` chargés par CDN ; l'impression navigateur (`Ctrl+P`) est également calibrée via `@media print`.
