# TP – Introduction aux Réseaux de Neurones avec Keras

## Objectif
Introduire les bases des réseaux de neurones artificiels à travers l’utilisation de l’API Keras (modèle Sequential), et analyser leur comportement sur un problème de classification supervisée.

L’objectif est de comprendre le fonctionnement d’un réseau dense simple, depuis la définition de l’architecture jusqu’à l’apprentissage et l’évaluation des performances.

## Problème étudié
Il s’agit d’un problème de classification supervisée, pour lequel des méthodes d’apprentissage profond sont comparées à des approches plus classiques d’apprentissage statistique.

## Méthodes mises en œuvre
- Architecture du réseau :
  - modèle Sequential,
  - couches entièrement connectées (Dense),
  - fonctions d’activation.
- Apprentissage :
  - choix de la fonction de perte,
  - optimisation par descente de gradient,
  - réglage des hyperparamètres (nombre de couches, neurones, epochs).
- Évaluation :
  - suivi de la convergence,
  - analyse des performances sur les ensembles d’entraînement et de test.

## Données
Jeu de données académique de classification, utilisé pour illustrer l’apprentissage supervisé par réseaux de neurones.

## Résultats
Les résultats montrent que :
- les réseaux de neurones peuvent modéliser des relations non linéaires complexes,
- les performances dépendent fortement de l’architecture et des hyperparamètres,
- un sur-apprentissage peut apparaître en l’absence de régularisation adaptée.

## Analyse critique
Ce TP met en évidence les forces et les limites des réseaux de neurones denses simples.  
Il souligne l’importance :
- du choix de l’architecture,
- du contrôle du sur-apprentissage,
- et de la comparaison avec des méthodes plus interprétables lorsque les données sont limitées.
