# Exercice 5 : La Landing Page en "Zig-Zag" & l'ordre d'affichage

Sur le web moderne (pages d'accueil de jeux vidéo, marques tech, SaaS), la présentation des fonctionnalités alterne très souvent une image à gauche, puis une image à droite. C'est ce qu'on appelle une mise en page en **"Zig-Zag"**.

Le défi ? Obtenir cette alternance sur grand écran **sans casser la logique de lecture sur smartphone** !

---

## Objectifs

- Modifier la structure HTML pour ajouter une classe de modification.
- Manipuler la direction d'un conteneur Flexbox sur grand écran avec `flex-direction`.
- Réinitialiser proprement l'ordre d'affichage sur smartphone avec une Media Query.
- Adapter les composants interactifs (boutons) aux écrans tactiles.

---

## Le problème à résoudre

Au départ, vos deux blocs sont construits de la même façon dans le HTML :
1. L'image
2. Le texte

Si vous échangez le texte et l'image directement dans le HTML du deuxième bloc pour créer le zig-zag sur PC, que va-t-il se passer sur smartphone ?  

Le premier bloc affichera l'**image puis le texte**, mais le second affichera le **texte puis l'image** ! La cohérence visuelle sera rompue.

**La bonne pratique de pro :** conserver la même structure HTML (image toujours en premier) et gérer l'inversion visuelle **exclusivement en CSS**.

---

## Instructions étape par étape

### Étape 1 : Modifier le fichier HTML
1. Ouvre `showcase.html`.
2. Repère la deuxième balise `<section class="bloc">` (celle du casque audio).
3. Ajoute-lui une class (par ex. `inverse`).
4. Attention : ne touche pas à l'ordre des éléments à l'intérieur ! L'image doit rester au-dessus du texte dans le code HTML.

### Étape 2 : Créer l'effet "Zig-Zag" sur ordinateur (Desktop)

1. Ouvre `showcase.css`.
2. Repère la règle existante sur `.bloc`.
3. Crée une nouvelle règle CSS pour cibler uniquement les blocs inversés avec ta nouvelle class.
4. Enregistre et vérifie dans ton navigateur : le deuxième bloc doit maintenant afficher le texte à gauche et l'image à droite.

<img src="images/showcase-pc.png" alt="PC" width="800"/>
   
### Étape 3 : Remettre tout en forme sur smartphone (max-width: 768px)

Lorsque l'écran rétrécit, le mode deux colonnes devient illisible. Il faut tout réaligner verticalement.

Dans ta media query `@media (max-width: 768px)` :

1. Empile les blocs : Fais repasser tous les blocs en colonne classique avec `flex-direction`.
2. Vérifie l'ordre visuel : Grâce à cela, sur mobile, l'image sera toujours au-dessus du texte, pour le bloc 1 comme pour le bloc 2 !
3. Harmonise les espacements : Réduis l'écart entre l'image et le texte avec un `gap`.
4. Centre le texte.
5. Ergonomie tactile pour le bouton :
 - Donne-lui une largeur de 100%.
 - Augmente son `padding` (ex: 14px) pour qu'il soit facile à actionner au doigt sans devoir viser.

<img src="images/showcase-smartphone.png" alt="Tel" width="400"/>
