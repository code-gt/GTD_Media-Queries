# Exercice 2 : Menu Coffee Shop en Responsive

Dans cet exercice, tu vas travailler sur une carte de boissons.  
Ici, le responsive ne sert pas juste à redimensionner des blocs : **on change complètement la disposition interne des cartes** selon l'appareil.

---

## Objectifs pédagogiques

- Maîtriser le passage d'une disposition verticale à une disposition horizontale dans un composant.
- Combiner des conteneurs Flexbox imbriqués.
- Centrer des éléments spécifiques uniquement sur petit écran.

---

## Maquette & Comportement attendu

### 1. Version Ordinateur (Desktop)
* Les 3 cartes de café sont alignées côte à côte sur une seule ligne.
* Dans chaque carte, la disposition est verticale : l'image en haut, le titre, la description, le prix et le bouton en bas.

<img src="images/cafe-pc.png" alt="PC" width="800"/>

### 2. Version Tablette (`max-width: 1024px`)
* Chaque carte s'élargit pour prendre presque toute la largeur de l'écran.
* **Changement de layout interne** : La carte devient un conteneur flex ! L'image vient se placer à gauche (50% de la largeur) et le texte/bouton se placent à droite.

<img src="images/cafe-tablette.png" alt="Tab" width="500"/>

### 3. Version Smartphone (`max-width: 576px`)
* La carte redevient verticale pour que le texte ne soit pas trop écrasé.
* L'image reprend toute la largeur de la carte.
* Le prix est centré.
* Le bouton **Commander** est centré en bas de la carte.

<img src="images/cafe-smartphone.png" alt="Tel" width="300"/>

---

## Instructions étape par étape

1. Ouvre `cafe.css` et repère la disposition de base des cartes `.card`.
2. **Étape 1 (Tablette - 1024px)** :
   - Active le retour à la ligne sur le conteneur parent `.cartes`.
   - Transforme `.card` en conteneur flex horizontal.
   - Modifie la largeur de l'image et ajoute un espacement avec le texte.
3. **Étape 2 (Mobile - 576px)** :
   - Modifie à nouveau le display flex de `.card`.
   - Remets l'image à 100% de largeur.
   - Centre le prix (`h3`) et le bouton.
