# Analyse des Titres Netflix avec Python

## Presentation du projet

Ce projet consiste a nettoyer, transformer et analyser un dataset contenant des films et series disponibles sur Netflix a l'aide de Python et de la bibliotheque Pandas.

Le dataset regroupe plusieurs informations comme le type de contenu, les acteurs, les pays de production, les categories, les dates d'ajout ou encore les descriptions des titres.

L'objectif principal du projet etait de mettre en pratique differentes techniques de preparation et d'analyse de donnees sur un cas concret inspire d'un environnement reel.

---

## Technologies utilisees

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Matplotlib / Seaborn

---

## Contenu du dataset

Le dataset contient notamment :

- Le type de contenu (Film ou Serie)
- Les realisateurs
- Les acteurs
- Les pays de production
- L'annee de sortie
- Les categories et genres
- La duree des contenus
- La date d'ajout sur Netflix
- Une description du contenu

---

## Nettoyage et transformation des donnees

Plusieurs etapes de preparation des donnees ont ete realisees avant l'analyse :

- Gestion des problemes d'encodage lors de l'importation du fichier
- Suppression des colonnes inutiles
- Verification des doublons et des valeurs manquantes
- Conversion des colonnes de dates au bon format
- Separation des durees des films et des saisons des series
- Creation de tables annexes pour :
  - les pays
  - les categories
  - les acteurs
- Creation de nouvelles colonnes temporelles :
  - annee d'ajout
  - mois d'ajout
  - jour de la semaine

---

## Analyses realisees

Le projet permet de repondre a plusieurs questions d'analyse, notamment :

- Quelle est la repartition entre les films et les series ?
- Comment le nombre de contenus ajoutes evolue-t-il au fil des annees ?
- Quelles sont les categories les plus presentes sur Netflix ?
- Quels acteurs apparaissent le plus souvent dans les contenus americains ?
- Quels jours de la semaine les contenus sont-ils le plus souvent ajoutes ?
- Quels pays produisent le plus de documentaires ?
- Combien de saisons possedent les series en moyenne ?
- Quelle est la distribution des durees des films ?
- Combien de contenus abordent la thematique de la drogue dans leur description ?

---

## Competences mises en pratique

- Nettoyage de donnees avec Pandas
- Analyse exploratoire de donnees (EDA)
- Manipulation et transformation de donnees
- Gestion des valeurs manquantes
- Manipulation des dates
- Analyse statistique simple
- Utilisation de GroupBy et agregations
- Travail sur des colonnes multi-valeurs

---

## Structure du projet

```bash
netflix-data-analysis/
|
+-- analyse_des_titres_netflix
+-- netflix_titles.csv
+-- README.md
+-- .gitignore
```
