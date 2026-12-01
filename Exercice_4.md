# Exercice 4 : Menu de Navigation Responsive

Le menu de navigation est la clé de voûte de l'expérience utilisateur.   
Dans cet exercice, tu vas faire évoluer une barre de navigation complète à travers **trois formats d'écran** (ordinateur, tablette et mobile) grâce aux media queries !

---

## Objectifs

- Maîtriser une transition responsive à **deux breakpoints** (`992px` et `576px`).
- Passer d'un menu horizontal à deux niveaux d'empilement (centré puis aligné à gauche).
- Utiliser la propriété `gap` sur un conteneur flex vertical.
- Cibler un élément spécifique grâce au pseudo-sélecteur `:first-child` pour créer un séparateur sur mobile.

---

## Maquette & Comportement attendu

### 1. Version Ordinateur (Desktop - plus de 992px)
* **Disposition** : Le logo / titre (`<h1>`) est à gauche, les liens de navigation (`<nav>`) sont alignés à droite sur une même ligne (utilises `justify-content`).
* **Menu** : Les liens sont horizontaux avec un espacement de `10px` entre eux.
* **Effet de survol** : La couleur passe en orange doux (`#ffcc80`).

<img src="images/menu-pc.png" alt="PC" width="100%"/>

### 2. Version Tablette (`max-width: 992px`)
* **Changement d'axe** : Le `header` bascule en colonne.
* Le titre se retrouve en haut et les liens en dessous, toujours centrés.
* Un espacement de `20px` sépare proprement le titre du groupe de liens.
* Les liens restent alignés horizontalement côte à côte.

<img src="images/menu-tablette.png" alt="tab" width="600"/>

### 3. Version Smartphone (`max-width: 576px`)
* **Alignement** : Le `header` reste en colonne mais aligne cette fois tout son contenu à gauche.
* **Menu vertical** : La balise `<nav>` prend toute la largeur disponible et ses liens basculent les uns sous les autres.
* **Espacement des liens** : Les liens ont un padding horizontal de `10px` et s'alignent à gauche.
* **Ligne de séparation** : Grâce à `:first-child`, une fine bordure apparaît au-dessus du premier lien (`Accueil`) avec un espacement de `20px` pour bien délimiter la navigation.

<img src="images/menu-smartphone.png" alt="Tel" width="400"/>

---

## Instructions étape par étape

1. Ouvre `menu.html` et vérifie la structure : un `<header>` contenant un `<h1>` et une balise `<nav>` avec 4 liens `<a>`.
2. Ouvre `menu.css` et observe les styles par défaut pour grand écran.
3. **Étape 1 — Palier Tablette (`@media (max-width: 992px)`)** :
   - Fais passer le `header` en colonne.
   - Ajoute un `gap: 20px` pour aérer l'espace entre le titre et la navigation.
4. **Étape 2 — Palier Mobile (`@media (max-width: 576px)`)** :
   - Caler le `header` à gauche avec `align-items`.
   - Passe la navigation en colonne et donne-lui une largeur de `100%`.
   - Aligne le texte des liens à gauche avec un padding de `0 10px`.
   - Utilise le pseudo-sélecteur `first-child` pour créer la ligne séparatrice supérieure (`border-top`).
