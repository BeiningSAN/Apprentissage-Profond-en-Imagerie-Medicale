# Apprentissage profond en imagerie médicale

## Segmentation automatique de la rate par un U-Net 3D

**Master 2 Mathématiques et Applications**  
**Parcours Simulation Numérique pour la Santé (SNS)**  
Université de Rennes – Année universitaire 2026-2027

**Auteur :** Beining SAN

## 1. Objectif

L'objectif de ce projet est de segmenter automatiquement
la rate à partir d'images de scanner (CT) à l'aide d'un U-Net 3D.

On étudie l'influence de trois fonctions de coût sur
la qualité de la segmentation et la calibration des probabilités.

- Entropie croisée (CE)
- Dice
- Dice + Entropie croisée (DiceCE)

### Exemple de segmentation

![Segmentation de la rate](segmentation.png)

## 2. Données

Le jeu de données Task09_Spleen provient du
Medical Segmentation Decathlon.

Il contient 41 volumes CT annotés au format NIfTI.

| Ensemble | Nombre de patients |
|---|---:|
| Entraînement | 24 |
| Validation | 8 |
| Test | 9 |
| Total | 41 |

La séparation est réalisée par patient afin d'éviter
les fuites de données.

## 3. Méthodologie

- Prétraitement des images CT avec MONAI
- Rééchantillonnage à 3 × 3 × 3 mm
- Extraction de patchs de taille 64 × 64 × 64
- Entraînement d'un U-Net 3D pendant 50 époques
- Comparaison de trois fonctions de coût
- Inférence par fenêtre glissante avec pondération gaussienne
- Post-traitement par conservation de la plus grande composante connexe

### Courbes d'entraînement et de validation

![Courbes d'entraînement](entrainement.png)

## 4. Résultats sur l'ensemble de validation

| Fonction de coût | Dice avant | Dice après | HD95 avant (mm) | HD95 après (mm) |
|---|---:|---:|---:|---:|
| CE | 0,6071 | 0,6120 | 47,26 | 22,01 |
| Dice | 0,3224 | 0,4572 | 231,93 | 87,80 |
| DiceCE | 0,6405 | 0,7001 | 127,56 | 19,02 |

Le modèle DiceCE avec post-traitement obtient les meilleurs
résultats parmi les trois modèles étudiés dans cette comparaison.

### Effet du post-traitement

![Effet du post-traitement](post-traitement.png)

La conservation de la plus grande composante connexe
permet de supprimer les faux positifs isolés.

## 5. Résultats sur l'ensemble de test

Les intervalles de confiance à 95 % sont estimés par bootstrap
avec 2 000 tirages sur les 9 patients.

| Métrique | Moyenne | IC à 95 % |
|---|---:|---:|
| Dice | 0,6362 | [0,5499 – 0,7076] |
| HD95 (mm) | 28,10 | [19,07 – 37,93] |
| Erreur moyenne signée (mL) | 131,16 | [73,32 – 182,23] |
| Erreur absolue moyenne (mL) | 133,86 | [77,98 – 182,68] |

## 6. Environnement

- Python
- PyTorch
- MONAI
- NumPy
- SciPy
- Pandas
- Matplotlib
- Google Colab

## 7. Organisation du dépôt

| Fichier | Description |
|---|---|
| [TP2_Segmentation_Beining_SAN.ipynb](TP2_Segmentation_Beining_SAN.ipynb) | Notebook complet du projet |
| [split_patients.csv](split_patients.csv) | Répartition des patients |
| [segmentation.png](segmentation.png) | Exemple de segmentation |
| [entrainement.png](entrainement.png) | Courbes d'entraînement et de validation |
| [post-traitement.png](post-traitement.png) | Effet du post-traitement |

