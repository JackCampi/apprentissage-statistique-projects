# TP – Random Forests

## Objectif
Étudier la méthode des forêts aléatoires (Random Forests) pour un problème de classification supervisée, et analyser l’apport de l’aléa et de l’agrégation par rapport aux arbres de décision classiques.

L’objectif est de comprendre comment les Random Forests améliorent la généralisation en combinant plusieurs arbres faiblement corrélés.

## Problème étudié
Il s’agit d’un problème de classification supervisée sur des données tabulaires, pour lequel les arbres de décision individuels sont sujets à une forte variance et au sur-apprentissage.

## Méthodes mises en œuvre
- Modèles étudiés :
  - Arbre de décision CART,
  - Random Forest.
- Mécanismes analysés :
  - échantillonnage bootstrap,
  - sélection aléatoire de variables à chaque nœud,
  - agrégation des prédictions.
- Étude de l’influence :
  - du nombre d’arbres,
  - de la profondeur des arbres,
  - du nombre de variables considérées.

## Données
Jeu de données académique de classification, utilisé pour comparer les performances et la stabilité des modèles arborescents et des méthodes d’ensemble.

## Résultats
Les expériences montrent que les Random Forests :
- réduisent significativement la variance par rapport à un arbre unique,
- offrent de meilleures performances de généralisation,
- sont plus robustes aux variations des données et aux choix d’hyperparamètres.

## Analyse critique
Ce TP met en évidence l’intérêt des Random Forests comme compromis efficace entre performance et robustesse.  
Il illustre également les limites de l’interprétabilité des modèles d’ensemble par rapport aux arbres individuels, malgré leurs meilleures performances prédictives.
