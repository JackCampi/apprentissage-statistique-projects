# TP – Human Activity Classification

## Objectif
Mettre en œuvre et comparer plusieurs méthodes d’apprentissage statistique pour un problème de classification multi-classes, à partir de données issues d’accéléromètres de smartphones.

L’objectif est de prédire l’activité humaine (marche, montée d’escaliers, position statique, etc.) à partir de descripteurs temporels et fréquentiels.

## Problème étudié
Il s’agit d’un problème de **classification supervisée à 6 classes**, avec des données de grande dimension et une structure dépendante des sujets (plusieurs observations par individu).

## Méthodes mises en œuvre
- Prétraitement des données :
  - standardisation des features,
  - séparation entraînement / test.
- Modèles de classification :
  - méthodes linéaires,
  - méthodes non linéaires.
- Évaluation des performances :
  - taux de bonne classification,
  - analyse comparative des modèles.

## Données
Jeu de données académique d’activités humaines, basé sur des enregistrements d’accéléromètres de smartphones, avec :
- des features pré-extraites,
- des labels d’activités,
- une information sur les sujets.

## Résultats
Les expériences montrent que les performances dépendent fortement :
- du choix du modèle,
- du prétraitement des données,
- de la capacité du modèle à capturer des relations non linéaires entre les features.

## Analyse critique
Ce TP met en évidence l’importance :
- de la standardisation des données,
- du choix de la complexité du modèle,
- et de la prise en compte de la structure des données (variabilité inter-sujets).
Il illustre également les limites des modèles simples face à des données réelles de type capteurs.
