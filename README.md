Awa diatta 
L2 IAGE/G3

-boutique React

Une mini-boutique réalisée avec React et TypeScript.

 Fonctionnalités

 Catalogue de produits
 Recherche
 Filtre par catégorie
 Panier

npm install
npm.run dev


Ouvrez ensuite l'adresse affichée dans le terminal.

 Comparaison des deux ateliers

 Combien de fois écrivait-on afficherPanier() ou afficherCatalogue() ?

 Atelier  Utilisation 

 Atelier 1 afficherPanier() appelée 3 fois, afficherCatalogue()appelée 1 fois, et afficherCatalogue donnée à 2 écouteurs d'événements 
 Atelier 2  Aucune : quand l'état change, React met l'écran à jour 

Quels fichiers sont identiques dans les deux ateliers ? Pourquoi ?

types.ts, catalogue.ts, outils.ts et panier.ts. Ils contiennent seulement des données et des calculs en TypeScript, sans manipuler la page.

 Un avantage et une limite de React

Avantage :l'écran se met à jour quand l'état change, sans appeler soi-même les fonctions d'affichage.
Limite :il faut apprendre de nouvelles notions (composants, état, props), ce qui peut être lourd pour une très petite page.