# Exercice 1 : Galerie "Mes Destinations" en Responsive

Bienvenue dans ce premier atelier sur les **Media Queries** ! L'objectif est d'adapter une page d'accueil de voyage pour qu'elle s'affiche parfaitement sur ordinateur, tablette et smartphone.

---

## Objectifs

- Comprendre le fonctionnement des règles `@media`.
- Savoir réorganiser un affichage Flexbox (`flex-direction`, `width`, `flex-wrap`).
- Gérer l'adaptation d'une grille de cartes (4 colonnes ➡️ 2 colonnes ➡️ 1 colonne).

---

## Maquette & Comportement attendu

### 1. Version Ordinateur (Desktop - au-delà de 992px)
* **Header** : Le titre `<h1>` et le menu `<nav>` sont alignés sur la même ligne, chacun à une extrémité (`justify-content: space-between`).
* **Menu** : Les liens sont alignés horizontalement avec un espacement de `20px`.
* **Grille de cartes** : Les 4 cartes s'affichent **sur une seule ligne** (environ 23% de largeur chacune).

<img src="images/mes-destinations-pc.png" alt="PC" width="800"/>

### 2. Version Tablette (`max-width: 992px`)
* **Header** : Le titre et le menu s'empilent verticalement.
* **Titre `<h1>`** : Passe en majuscules avec une taille augmentée à `3em`.
* **Grille de cartes** : Les cartes passent sur **2 colonnes**.

<img src="images/mes-destinations-tablette.png" alt="tablette" width="500"/>

### 3. Version Smartphone (`max-width: 576px`)
* **Titre `<h1>`** : La taille diminue à `2em` pour rester bien lisible sans déborder.
* **Menu** : Les liens s'empilent verticalement les uns sous les autres.
* **Grille de cartes** : Chaque carte prend toute la largeur disponible, soit **1 seule colonne**.

<img src="images/mes-destinations-smartphone.png" alt="Tel" width="300"/>

---

## Instructions étape par étape

1. Étudie le fichier `style.css`.
2. Repère les styles de base déjà appliqués pour la version ordinateur.
3. Crée une première media query pour les écrans de **992px et moins** :
   
   ```css
   @media (max-width: 992px) {
       /* Tes règles pour tablette ici */
   }
   ```
   
4. Crée une seconde media query pour les écrans de **576px et moins** :
   
   ```css
   @media (max-width: 576px) {
       /* Tes règles pour smartphone ici */
   }
   ```
