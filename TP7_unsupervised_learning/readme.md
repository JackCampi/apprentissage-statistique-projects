# TP – Partitionnement Non Supervisé

## Objectif
Étudier des méthodes de partitionnement non supervisé afin d’explorer la structure intrinsèque des données, sans information préalable sur les labels.

L’objectif est de comprendre comment regrouper des observations similaires et analyser la pertinence des partitions obtenues.

## Problème étudié
Il s’agit d’un problème d’apprentissage non supervisé, dans lequel on cherche à identifier des groupes homogènes à partir de données vectorielles, sans connaissance a priori des classes.

Ce type de problématique est central pour l’exploration de données et l’analyse descriptive.

## Méthodes mises en œuvre
- Algorithmes de partitionnement :
  - K-means,
  - autres méthodes de clustering étudiées dans le TP.
- Analyse :
  - choix du nombre de clusters,
  - sensibilité aux initialisations,
  - influence de la métrique.
- Évaluation qualitative :
  - visualisation des clusters,
  - interprétation des regroupements obtenus.

## Données
Jeu de données académique utilisé pour illustrer les méthodes de clustering et analyser la structure des données en l’absence de labels.

## Résultats
Les expériences montrent que :
- les résultats du partitionnement dépendent fortement du choix du nombre de clusters,
- certaines structures sont mieux capturées que d’autres selon l’algorithme utilisé,
- l’interprétation des clusters reste un enjeu central en apprentissage non supervisé.

## Analyse critique
Ce TP met en évidence les forces et limites des approches de partitionnement non supervisé :
- absence de critère de performance direct,
- dépendance aux hypothèses du modèle,
- difficulté d’interprétation des résultats.

Il souligne l’importance de combiner analyse quantitative et interprétation métier dans les tâches exploratoires.
