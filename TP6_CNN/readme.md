# TP – Convolutional Neural Networks pour la Classification d’Images

## Objectif
Mettre en œuvre un réseau de neurones convolutif (CNN) pour un problème de classification d’images, et comprendre l’apport des convolutions par rapport aux réseaux de neurones denses classiques.

L’objectif est d’exploiter la structure spatiale des images afin d’améliorer les performances de classification.

## Problème étudié
Il s’agit d’un problème de classification supervisée d’images, où les observations présentent une forte dimension et des dépendances spatiales locales.

Les approches classiques basées sur des features vectorisées montrent rapidement leurs limites dans ce contexte.

## Méthodes mises en œuvre
- Architecture du modèle :
  - couches de convolution (Conv2D),
  - couches de pooling,
  - couches entièrement connectées.
- Apprentissage :
  - fonction de perte adaptée à la classification,
  - optimisation par descente de gradient,
  - ajustement des hyperparamètres (profondeur, filtres, epochs).
- Prétraitement :
  - normalisation des images,
  - gestion des dimensions d’entrée.

## Données
Jeu de données académique d’images d’animaux, utilisé pour illustrer l’apprentissage par réseaux convolutifs.

## Résultats
Les résultats montrent que :
- les CNN capturent efficacement les motifs locaux et les structures spatiales,
- les performances sont nettement supérieures à celles des réseaux denses sur des données d’images,
- la capacité du modèle dépend fortement de la profondeur et du nombre de filtres.

## Analyse critique
Ce TP met en évidence l’intérêt des CNN pour le traitement d’images, ainsi que leurs limites :
- besoin accru en données,
- risque de sur-apprentissage,
- coût de calcul plus élevé.

Il souligne l’importance de l’architecture et de la régularisation dans les modèles de deep learning appliqués à la vision.
