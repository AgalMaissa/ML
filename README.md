# Détection d'intrusions réseau avec le Machine Learning (NSL-KDD)

Projet de Machine Learning appliqué à la **cybersécurité** : détecter et classer les connexions réseau malveillantes à partir du jeu de données de référence **NSL-KDD**.

Le projet suit la démarche **CRISP-DM** (Business Understanding → Data Understanding → Data Preparation → Modeling → Evaluation) et compare plusieurs approches :

1. **Classification multi-classes supervisée** des attaques (DoS, Probe, R2L, U2R, normal).
2. **Détection d'anomalies** (normal / anomalie) à l'aide d'un modèle de probabilités par mélange gaussien (*Feature Gaussian Mixture Probability*), inspirée d'un article scientifique.

## Jeu de données

[NSL-KDD](https://www.unb.ca/cic/datasets/nsl.html) est une version améliorée de KDD Cup 99 (sans doublons dans le train/test). Chaque connexion est décrite par **41 caractéristiques** (durée, protocole, service, octets transférés, taux d'erreurs, etc.) et une étiquette d'attaque.

| Fichier | Contenu | Lignes |
|---|---|---|
| `data/KDDTrain+.txt` / `.arff` | Jeu d'entraînement complet | 125 973 |
| `data/KDDTest+.txt` / `.arff` | Jeu de test | 22 544 |

Les 39 types d'attaques sont regroupés en 4 familles :

| Famille | Description | Exemples |
|---|---|---|
| **DoS** | Déni de service | neptune, smurf, back, teardrop |
| **Probe** | Reconnaissance / scan | satan, ipsweep, nmap, portsweep |
| **R2L** | Accès distant non autorisé | guess_passwd, warezclient, ftp_write |
| **U2R** | Élévation de privilèges | buffer_overflow, rootkit, perl |

La description officielle du dataset est disponible dans [`docs/NSL-KDD.html`](docs/NSL-KDD.html).

## Structure du projet

```
.
├── data/                     # Données NSL-KDD (train / test, formats .txt et .arff)
├── docs/                     # Description officielle du dataset + aperçus
├── notebooks/
│   ├── 01_paper1_decision_tree_knn.ipynb                    # Article 1 : Decision Tree & KNN (multi-classes)
│   ├── 02_paper2_gaussian_mixture_anomaly_detection.ipynb   # Article 2 : détection d'anomalies (GMM)
│   ├── 03_projet_classification_multiclasse.ipynb           # Projet complet : 8 datasets + 8 modèles
│   └── brouillons/           # Notebooks d'exploration (EDA, outliers, PCA, normalisation)
├── requirements.txt
└── README.md
```

## Notebooks

### 01 — Decision Tree et KNN pour un IDS (classification multi-classes)
- Exploration : distributions, protocoles/services, répartition des attaques, matrice de corrélation.
- Préparation : suppression des doublons et des variables très corrélées (|r| > 0,75), encodage One-Hot (`protocol_type`, `service`, `flag`), standardisation.
- Sélection de variables : ANOVA (`SelectKBest`, 30 variables).
- Modèles : **KNN**, **Decision Tree**, **Gaussian Naive Bayes**.

| Modèle | Accuracy (KDDTest+) |
|---|---|
| KNN (k = 10) | 74,6 % |
| Decision Tree | ≈ 75 % |
| Gaussian Naive Bayes | 72,8 % |

### 02 — Détection d'anomalies par probabilités de mélange gaussien
- Transformation de chaque variable en probabilité via un modèle gaussien, puis création de **8 variantes du dataset** : brut, normalisé, PCA, probabilités, et leurs combinaisons.
- Modèles : KM-D, KM-C (K-Means), Decision Tree, SVM, MLP et un **vote** sur les probabilités.
- Métriques : F1-score, sensibilité et **CAP**.
- Meilleurs résultats : SVM / MLP / KM-C sur les données brutes ou normalisées (F1 ≈ 0,77–0,79).

### 03 — Projet complet (deux parties)
- **Partie 1** : reproduction de l'approche « Gaussian Mixture Probability » (8 datasets, KM-D, One-Class SVM).
- **Partie 2** : classification multi-classes avec KNN, Decision Tree, SVM (linéaire, polynomial, sigmoïde, RBF), régression logistique et Random Forest, avec recherche d'hyperparamètres (GridSearchCV), matrices de confusion, précision/rappel/F1 et **courbes ROC**.

| Modèle | Accuracy | F1 pondéré |
|---|---|---|
| **KNN** | **78,8 %** | **0,76** |
| Régression logistique | 75,2 % | 0,72 |
| SVM RBF | 74,4 % | 0,69 |
| SVM polynomial | 74,0 % | 0,70 |
| SVM linéaire | 72,4 % | 0,67 |
| SVM sigmoïde | 70,1 % | 0,65 |
| Decision Tree | 68,2 % | 0,64 |
| Random Forest | 59,0 % | 0,53 |

> Les résultats peuvent légèrement varier d'une exécution à l'autre (modèles avec une part d'aléatoire).

## Installation et exécution

```bash
git clone <url-du-depot>
cd nsl-kdd-intrusion-detection
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/
```

Les notebooks lisent les données dans `../data/`, il faut donc les lancer depuis le dossier `notebooks/` (c'est le cas par défaut avec Jupyter).

## Corrections apportées lors de la mise en ligne

- **Bugs corrigés** : variable mal orthographiée (`voting_d_raw_probs_predicitons`), fonction `has_outliers_iqr` manquante, nom de fichier `KDDTrain+.TXT` (casse incompatible avec Linux/macOS), première ligne de données perdue (lecture des `.txt` sans `header=None`), cellule ROC réécrite (erreur de dimensions `112720 vs 22544`), conclusions corrigées dans le notebook 03 (KNN est le meilleur modèle, pas Random Forest).
- **Compatibilité avec les versions récentes** de NumPy, pandas et scikit-learn : `np.object`/`np.bool`/`np.int` → types Python, `applymap` → `map`, `OneHotEncoder(sparse=…)` → `sparse_output`, `corr(numeric_only=True)`, `drop(columns=…, axis=1)`, remplacement des `inplace=True` sur colonnes.
- **Organisation** : arborescence `data/`, `notebooks/`, `docs/` ; noms de notebooks explicites ; suppression des fichiers temporaires (`.ipynb_checkpoints`, fichiers vides) et des cellules `pip install`.
