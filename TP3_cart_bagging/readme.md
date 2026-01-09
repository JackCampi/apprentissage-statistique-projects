# TP – CART et Bagged Trees

## Objectif
Étudier et comparer des méthodes d’apprentissage par arbres de décision pour un problème de classification supervisée, en mettant l’accent sur la réduction de la variance par des techniques d’agrégation.

L’objectif principal est d’analyser l’impact du bagging sur les performances et la stabilité des modèles de type CART.

## Problème étudié
Il s’agit d’un problème de classification supervisée sur des données tabulaires, pour lequel les modèles par arbres présentent un risque de sur-apprentissage lié à leur forte variance.

## Méthodes mises en œuvre
- Modèle de base :
  - Arbre de décision CART.
- Méthodes d’ensemble :
  - Bagged Trees (Bootstrap Aggregating).
- Analyse de l’influence :
  - de la profondeur des arbres,
  - du nombre d’arbres,
  - de l’échantillonnage bootstrap.

## Données
Jeu de données académique de classification, permettant d’évaluer le compromis biais–variance des modèles arborescents.

## Résultats
Les résultats montrent que :
- les arbres CART présentent une variance élevée,
- le bagging permet de stabiliser les prédictions,
- l’agrégation améliore significativement la performance de généralisation.

## Analyse critique
Ce TP met en évidence le rôle central des méthodes d’ensemble pour :
- réduire la variance des modèles instables,
- améliorer la robustesse face au sur-apprentissage,
- exploiter la diversité induite par l’échantillonnage bootstrap.

Il illustre également les limites des arbres individuels et l’intérêt des approches d’agrégation en apprentissage statistique.
