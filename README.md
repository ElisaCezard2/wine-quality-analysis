# Analyse statistique et prédiction de la qualité des vins

## Présentation du projet

Ce projet porte sur l'analyse statistique des caractéristiques physico-chimiques de vins portugais rouges et blancs, avec deux objectifs principaux :

- Prédire le type de vin (rouge ou blanc) à partir de ses caractéristiques physico-chimiques.
- Étudier et prédire la qualité des vins à l'aide de méthodes statistiques et de modèles de Machine Learning.

Ce projet a été réalisé dans le cadre du **Master 2 Mathématiques appliquées, statistiques – parcours Statistiques appliquées et analyse décisionnelle (SAAD)** à l'Université de Caen Normandie (2025-2026).

## Jeu de données

L'étude repose sur un jeu de données de **6 497 vins portugais**, composé de vins rouges et blancs.

Chaque observation est décrite par 11 variables physico-chimiques ainsi qu'une note de qualité comprise entre 3 et 9.

Les variables étudiées concernent notamment :
- L'acidité fixe et volatile.
- Le sucre résiduel.
- Les chlorures.
- Le dioxyde de soufre.
- La densité et le pH.
- Les sulfates.
- Le degré d'alcool.

**Source :** [Wine Quality Dataset – Kaggle](https://www.kaggle.com/datasets/rajyellow46/wine-quality)

## Méthodologie

### 1. Exploration et préparation des données
- Analyse exploratoire et statistiques descriptives.
- Étude et traitement des valeurs manquantes.
- Détection et traitement des valeurs aberrantes à l'aide de la méthode MAD (Median Absolute Deviation).
- Analyse des distributions et des corrélations.
- Création de variables dérivées à partir des caractéristiques physico-chimiques.

### 2. Analyses statistiques
- Étude de la normalité des distributions.
- Tests statistiques de comparaison entre les vins rouges et blancs (test de Mann-Whitney).
- Analyse des corrélations avec les coefficients de Pearson et Spearman.

### 3. Analyses multivariées
- Analyse en Composantes Principales (ACP) pour étudier les relations entre les variables et identifier les principales sources de variabilité.
- Classification non supervisée par K-Means pour identifier des groupes de vins aux caractéristiques similaires.
- Évaluation et interprétation des groupes obtenus.

### 4. Modélisation prédictive et Machine Learning

**Prédiction du type de vin (rouge ou blanc) :**
- Régression logistique.
- Support Vector Machine (SVM).
- Random Forest.

**Prédiction de la qualité des vins :**
- Régression linéaire multiple.
- Ridge Regression.
- Lasso.
- ElasticNet.
- Régression ordinale de Frank & Hall.

Les modèles sont comparés à l'aide de plusieurs indicateurs de performance : Accuracy, F1-score, MAE, R² et Kappa quadratique de Cohen.

## Principaux résultats

- **Classification du type de vin :** le modèle Random Forest obtient une accuracy de 99,44 %.
- **Prédiction de la qualité :** la régression ordinale de Frank & Hall obtient une erreur absolue moyenne (MAE) de 0,490.
- **Précision des prédictions :** 95,3 % des prédictions se situent à un point de qualité maximum de la note réelle.

L'étude met également en évidence l'importance de certaines variables physico-chimiques, notamment celles liées au dioxyde de soufre et aux chlorures, dans la distinction entre les vins rouges et blancs.

## Outils et technologies

- **Langage :** Python
- **Manipulation des données :** Pandas, NumPy
- **Analyses statistiques :** SciPy
- **Machine Learning :** Scikit-learn
- **Visualisation :** Matplotlib, Seaborn
- **Environnement :** Jupyter Notebook

## Contenu du dépôt

- `wine-quality-analysis.ipynb` : notebook contenant l'ensemble des analyses exploratoires, statistiques, multivariées et des modèles prédictifs.
- `docs/Rapport.pdf` : rapport présentant la démarche, les analyses et les résultats du projet.
