# Générateur de repère (Generateur_figure)

Générateur de repères cartésiens vides personnalisables, prêts pour l'impression PDF et la projection en classe. Application web autonome : un seul fichier HTML, sans serveur.

## Utilisation

Ouvrir `generateur reperes.html` dans un navigateur : tout fonctionne hors ligne, y compris l'export PDF (bibliothèques embarquées).

### Fonctionnalités

- **Profils prédéfinis** : Fonctions (lycée), Géométrie repérée (O, I, J), Papier millimétré, Trame cahier 5×5, Recherche de fonction (repère vide) — un clic reconfigure tout ; toute modification manuelle repasse en « Personnalisé ».
- **Points I et J** : représentation du repère (O, I, J) du cycle 4 et de seconde, avec cercles et étiquettes.
- **Cadre** : option cadre autour de la figure (usage courant des figures fermées).
- **Sauvegarde automatique** : tous les réglages sont conservés entre les sessions (localStorage).
- **Export PNG** : en plus du PDF, pour l'insertion dans un document.
- **Bornes des axes** : `xmin`, `xmax`, `ymin`, `ymax` (validation : `xmin < xmax`, `ymin < ymax`).
- **Unité & subdivisions** : pas des graduations principales personnalisable sur chaque axe (ex. 1, 2, 10, 0,5 — la virgule décimale française est acceptée), et 1, 2, 4, 5 ou 10 subdivisions de cette unité.
- **Affichage** : quadrillage principal / secondaire, graduations chiffrées, noms des axes (x, y) et origine O, flèches, épaisseur des traits, taille de la police des graduations (10 à 20).
- **Repères par feuille** : 1, 2, 3, 4 ou 6 repères par A4, en portrait ou paysage, à l'impression comme à l'export PDF. Les dimensions en cm s'adaptent automatiquement pour remplir au mieux la page (l'option orthonormé préserve les proportions ; décochée, la figure remplit toute la cellule).
- **Mode vidéoprojecteur** : plein écran, panneau masqué, contraste renforcé, fond blanc ou sombre (tableau noir), retour par `Échap` ou bouton discret.
- **Molettes de taille des axes** : deux curseurs (30 % → 300 %) étirent indépendamment les abscisses et les ordonnées — le repère est recalculé, donc seul l'axe concerné s'agrandit (chiffres et épaisseurs inchangés). Disponibles dans l'éditeur comme en vidéoprojecteur ; sans effet sur l'impression et le PDF, qui gardent les dimensions automatiques.
- **Éditeur ajustable** : la largeur du panneau de contrôle se règle en glissant le séparateur central (mémorisée entre les sessions).
- **Export PDF vectoriel** : A4 portrait ou paysage, repère centré, dimensions respectées.

### Rendu

Le repère est tracé en **SVG** : netteté parfaite au vidéoprojecteur, à l'impression et à tout niveau de zoom. Mise à jour instantanée à chaque modification des paramètres.

## Détails techniques

- Fichier unique `generateur reperes.html` (HTML + CSS + JavaScript intégrés).
- Si 0 n'appartient pas à l'intervalle d'un axe, celui-ci est placé sur le bord du repère.
- Export : `jsPDF` + `svg2pdf.js` chargés par CDN ; l'impression navigateur (`Ctrl+P`) est également calibrée via `@media print`.

- **Éléments pré-tracés** : points nommés, droites, segments et polygones via une syntaxe simple (`pt A 2 3`, `dr 1 -2` pour y = x − 2, `seg x₁ y₁ x₂ y₂`, `poly x₁ y₁ …`), virgule décimale acceptée.
- **Titre / consigne** : texte affiché au-dessus du repère, inclus à l'impression et dans le PDF.
- **QR code des réglages** : option qui imprime sur la fiche un QR code pointant vers la page avec les réglages encodés dans l'URL (utile si le fichier est hébergé) ; bouton « Copier le lien des réglages ».
- **Plan complexe** : axes renommés Re / Im (Terminale maths expertes).
- **Fonctionne hors ligne** : jsPDF, svg2pdf et le générateur QR sont embarqués dans le fichier — plus aucun CDN, l'export PDF fonctionne sans connexion.

## Charte graphique

L'interface reprend la charte des documents LaTeX : cadre `mycyan` (rgb 0, 0.83, 0.9), fonds `myyellow` (rgb 1, 1, 0.8), blocs façon `tcolorbox` (bordure cyan 2 pt, coins arrondis, ombre portée), erreurs en rouge, titre à la manière de `\MyTitle` (auteur en cyan, année en gris), corps en serif.
