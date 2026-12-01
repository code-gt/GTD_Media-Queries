# Exercice 3 : Game Zone - Grille de jeux vidéo

Découvre comment adapter une grille de fiches de jeux vidéo sur plusieurs résolutions en utilisant la technique des colonnes en `inline-block`.

---

## Objectifs

- Maîtriser le système de colonnes basé sur des pourcentages (`25%`, `50%`, `100%`).
- Modifier des éléments graphiques et typographiques selon la taille de l'écran (couleurs, bordures, tailles de police).

---

## Maquette & Comportement attendu

### 1. Version Ordinateur (Desktop)
* Les cartes de jeu sont réparties sur **4 colonnes** de même largeur.
* Les cartes et les blocs d'illustration ont des coins arrondis.
* Le fond du header est violet moyen (`#6336bd`).

<img src="images/jeux-videos-pc.png" alt="PC" width="800"/>

### 2. Version Tablette (`max-width: 1024px`)
* Les colonnes passent deux à deux : on a maintenant **2 colonnes** par ligne.
* Le header devient plus sombre (`#290376`) et le titre `<h1>` grossit à `48px`.
* Les titres de sections `<h2>` sont centrés et mis en majuscules.

<img src="images/jeux-videos-tablette.png" alt="Tab" width="500"/>

### 3. Version Smartphone (`max-width: 576px`)
* Chaque jeu prend toute la largeur de l'écran, soit **1 seule colonne**.
* La taille générale de police des colonnes passe à `14px`.
* Pour donner un aspect plus net et plein écran sur mobile, les bordures arrondies des cartes et des images sont remises à zéro.

<img src="images/jeux-videos-smartphone.png" alt="Tel" width="300"/>

---

## Instructions étape par étape

1. Examine attentivement le fichier `jeux.css`, en particulier les classes `.conteneur` et `.colonne`.
2. Rédige la media query pour la tablette (`max-width: 1024px`) :
   - Ajuste la largeur de `.colonne`.
   - Modifie la couleur de fond et la taille du titre dans `header`.
   - Centre et transforme le texte des `<h2>`.
3. Rédige la media query pour le smartphone (`max-width: 576px`) :
   - Modifie la largeur de `.colonne`.  
   - Réinitialise le `border-radius` de `.carte` et `.image`.
