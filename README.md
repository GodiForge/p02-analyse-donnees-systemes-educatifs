# P02 — Analyse des Données de Systèmes Éducatifs (EdTech Academy)

[![Python](https://img.shields.io/badge/Python-%3E%3D3.9%20(test%C3%A9%203.12)-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/badge/Package%20Manager-uv-DE5FE9?logo=astral&logoColor=white)](https://docs.astral.sh/uv/)
[![Pandas](https://img.shields.io/badge/Pandas-3.x-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

Projet d'analyse exploratoire des données ouvertes de la Banque Mondiale (**Education Statistics — EdStats**, archive fournie dans le cadre du parcours OpenClassrooms) visant à déterminer les pays à plus fort potentiel pour l'expansion internationale de la start-up **EdTech Academy** (formation en ligne à destination des **lycéens** et **étudiants universitaires**).

---

## Sommaire

1. [Arborescence du projet et périmètre GitHub](#1-arborescence-du-projet-et-périmètre-github)
2. [Détail complet de la démarche analytique (Notebook)](#2-détail-complet-de-la-démarche-analytique-notebook)
3. [Résultats clés et recommandations (Top 10)](#3-résultats-clés-et-recommandations-top-10)
4. [Processus complet d'installation et d'exécution](#4-processus-complet-dinstallation-et-dexécution)

---

## 1. Arborescence du projet et périmètre GitHub

Ce dépôt est structuré pour séparer clairement le code et les livrables légers versionnés sur GitHub des fichiers bruts volumineux et exports locaux exclus par `.gitignore` :

```text
p02-analyse-donnees-systemes-educatifs/
├── .gitignore                                       # Exclut .venv/, data/raw/*.csv (> 100 Mo) et docs/
├── .python-version                                  # Version Python cible (3.12)
├── pyproject.toml                                   # Configuration du projet et dépendances Python (uv)
├── uv.lock                                          # Verrouillage déterministe des dépendances résolues
├── README.md                                        # Documentation du projet (méthodologie, résultats, exécution)
│
├── notebooks/
│   └── analyse_exploratoire_edstats.ipynb           # Notebook complet d'analyse exploratoire et de scoring
│
├── data/
│   ├── raw/
│   │   ├── README.md                                # Lien de téléchargement (AWS / OpenClassrooms) et consignes
│   │   └── (EdStats*.csv en local uniquement)       # Ignoré par Git via .gitignore (EdStatsData.csv ≈ 326 Mo)
│   └── processed/
│       ├── Matrice_Pays_Indicateurs_Clean.csv       # Matrice nettoyée finale (212 pays × 4 piliers)
│       └── Recommandations_Expansion_Academy.csv    # Palmarès final Top 10 avec Score_Attractivite (/100)
│
└── docs/                                            # [Ignoré par Git] Dossier local pour les figures exportées
    └── figures/                                     # Visuels générés par le notebook (PNG)
```

> **Note sur `.gitignore` :**
> - `data/raw/*.csv` (ainsi que `*.zip` et `*.xlsx`) est exclu car `EdStatsData.csv` pèse ~326 Mo et dépasse la limite stricte de **100 Mo par fichier** imposée par GitHub.
> - `docs/` (regroupant les images et figures générées en local) ainsi que `.venv/` sont également ignorés afin de garder le dépôt GitHub léger, propre et centré sur le code, la configuration `uv` et les résultats CSV exploitables.

---

## 2. Détail complet de la démarche analytique (Notebook)

L'intégralité du pipeline est implémentée dans [`notebooks/analyse_exploratoire_edstats.ipynb`](notebooks/analyse_exploratoire_edstats.ipynb) et se décompose en **5 grandes phases** :

### Phase 1 — Chargement et audit qualité des 5 tables sources

Chaque fichier CSV de la Banque Mondiale est chargé avec Pandas et inspecté via une fonction automatisée (`audit_et_nettoyage`) qui mesure la volumétrie, vérifie l'absence de doublons, supprime les colonnes vides à 100 % et calcule les statistiques descriptives :

| Fichier source | Rôle / Grain d'une ligne | Dimensions initiales | Après suppression des colonnes 100 % vides | Décision analytique |
| :--- | :--- | :---: | :---: | :--- |
| `EdStatsData.csv` | 1 ligne = 1 pays × 1 indicateur × séries annuelles | `886 930` × `70` | `886 930` × `69` (`1` col. supprimée) | **Table de faits principale** conservée pour le scoring |
| `EdStatsCountry.csv` | 1 ligne = 1 entité géographique (pays ou agrégat) | `241` × `32` | `241` × `31` (`1` col. supprimée) | **Référentiel géographique** utilisé pour purger les faux pays |
| `EdStatsSeries.csv` | 1 ligne = 1 indicateur (code, nom, méthodologie) | `3 665` × `21` | `3 665` × `15` (`6` col. supprimées) | **Dictionnaire métier** utilisé pour cibler les indicateurs |
| `EdStatsCountry-Series.csv` | 1 ligne = source spécifique d'un couple pays/indicateur | `613` × `4` | `613` × `3` (`1` col. supprimée) | Audité puis écarté (métadonnées non décisives pour le score) |
| `EdStatsFootNote.csv` | 1 ligne = commentaire annuel par pays et indicateur | `643 638` × `5` | `643 638` × `4` (`1` col. supprimée) | Audité et nettoyé puis écarté (faible ROI d'intégration) |

- **Doublons exacts :** `0` doublon détecté sur l'ensemble des 5 tables.

### Phase 2 — Nettoyage géographique & filtrage temporel initial

1. **Suppression des faux pays (agrégats régionaux/économiques) :**
   - Dans `EdStatsCountry`, seuls les véritables États souverains disposent d'une valeur non nulle dans la colonne `Region` (ex. `"Arab World"`, `"Euro area"`, `"World"` ont `Region = NaN`).
   - Résultat : **`214` vrais pays identifiés**, **`27` agrégats régionaux supprimés** de `df_country`, **`102 620` lignes** filtrées dans `df_data` via `.isin()` et **`127 886` lignes** filtrées dans `df_footnote` via un `inner join`.
2. **Suppression des années prévisionnelles (`> 2017`) :**
   - **`17` colonnes** d'estimations futures sont supprimées pour ne pas fonder une décision d'investissement sur des projections instables.

### Phase 3 — Réduction du périmètre en entonnoir (Métier → Qualité → Matrice Pivot)

1. **Filtre sémantique métier sur `EdStatsSeries` :**
   - Inclusion par expression régulière (insensible à la casse) sur `Indicator Name` : `Secondary`, `Tertiary`, `Higher`, `15-19`, `20-24`, `15-24`, `Internet`, `computer`, `Expenditure`, `GDP per capita`.
   - Exclusion stricte du collège (`lower secondary`).
   - Résultat : **`920` indicateurs pertinents** retenus (`2 745` indicateurs hors-sujet écartés), ramenant `df_data` à son périmètre cible (`592 780` lignes écartées).
2. **Purge de l'historique pré-numérique (`< 2005`) :**
   - **`35` colonnes** (`1970`–`2004`) sont supprimées car obsolètes face à la transformation numérique de l'éducation.
3. **Analyse de complétude & fenêtre dense `2010–2015` :**
   - Le calcul du taux de remplissage global par année (2005–2017) met en évidence un effondrement des données à partir de 2016 (`1,97 %` en 2016, `0,03 %` en 2017) et un cœur dense sur **2010–2015** (`45,22 %` en 2010, `16,35 %` à `18,74 %` entre 2011 et 2015).
   - Sélection via `groupby(['Indicator Code', 'Indicator Name']).count()` du **Top 17 des indicateurs les plus renseignés** sur `2010–2015`.
4. **Agrégation et pivot (`pivot_table`) :**
   - Calcul de la moyenne quinquennale par pays et par indicateur (`mean(axis=1, skipna=True)`) afin de lisser les oublis déclaratifs ponctuels.
   - Pivotement en matrice horizontale (`index='Country Name'`, `columns='Indicator Name'`) : **`212` pays × `17` indicateurs**.

### Phase 4 — Chasse aux doublons statistiques (Corrélations Pearson vs Spearman)

- Calcul de deux matrices de corrélation visualisées par heatmaps Seaborn :
  - **Pearson :** mesure la corrélation linéaire stricte, mais est fortement biaisé par les valeurs extrêmes (*outliers* démographiques comme la Chine ou l'Inde).
  - **Spearman :** mesure la corrélation monotone sur les **rangs**, permettant de comparer de manière fiable un géant démographique et un État européen.
- Filtrage automatique sur le triangle supérieur de la matrice de Spearman avec un seuil **`> 0,90`** : **`13` indicateurs redondants supprimés** (ex. variantes `current US$`, `PPP`, ventilations hommes/femmes, tranches d'âge corrélées à 0,99–1,00).
- **4 piliers totalement indépendants conservés :**
  1. `GDP per capita (constant 2005 US$)` (médiane : `5 759,44 $`, max : `144 246,37 $`, `202` pays renseignés)
  2. `Population of the official age for secondary education, both sexes (number)` (médiane : `749 368,50`, max : `172 722 760`, `195` pays renseignés)
  3. `Theoretical duration of secondary education (years)` (médiane : `6,00` ans, max : `9,00` ans, `202` pays renseignés)
  4. `Theoretical duration of upper secondary education (years)` (médiane : `3,00` ans, max : `5,00` ans, `202` pays renseignés)

### Phase 5 — Analyses univariées, Scoring et Export

1. **Analyse univariée :** boucle `for` générant statistiques (`describe()`) et histogrammes + KDE pour chacun des 4 piliers (distributions très asymétriques à droite pour le PIB/habitant et la population ; bimodale à `6` et `7` ans pour la durée du secondaire ; pic dominant à `3` ans pour le lycée).
2. **Imputation médiane :** `df_matrice_clean.fillna(df_matrice_clean.median())` pour ne pas pénaliser les pays ayant quelques valeurs manquantes sans subir l'effet des valeurs extrêmes.
3. **Normalisation Min-Max `[0, 100]` :** ramène chaque pilier sur une échelle comparable de `0` à `100`.
4. **Score d'Attractivité :** moyenne arithmétique des 4 scores normalisés, puis tri décroissant et export de :
   - [`data/processed/Recommandations_Expansion_Academy.csv`](data/processed/Recommandations_Expansion_Academy.csv) (Top 10)
   - [`data/processed/Matrice_Pays_Indicateurs_Clean.csv`](data/processed/Matrice_Pays_Indicateurs_Clean.csv) (212 pays × 4 piliers)
   - `Distribution_Indicateur_Exemple.png` (sauvegardé localement dans `docs/figures/` si `docs/` existe, sinon à la racine du projet)

---

## 3. Résultats clés et recommandations (Top 10)

### Les 4 piliers retenus pour le modèle de scoring

| Pilier métier | Indicateur EdStats retenu | Médiane mondiale | Rôle dans la décision |
| :--- | :--- | :---: | :--- |
| **Pouvoir d'achat** | `GDP per capita (constant 2005 US$)` | `5 759,44 $` | Solvabilité financière des foyers |
| **Taille du marché** | `Population of the official age for secondary education, both sexes (number)` | `749 368,50` | Volume potentiel d'élèves cibles |
| **Durée secondaire** | `Theoretical duration of secondary education (years)` | `6,00` ans | Durée globale du cycle secondaire |
| **Durée lycée** | `Theoretical duration of upper secondary education (years)` | `3,00` ans | Adéquation avec le parcours second cycle / lycée |

Ces 4 critères indépendants (corrélation de Spearman ≤ `0,90`) sont imputés par la **médiane mondiale**, normalisés sur `[0, 100]` (Min-Max) puis agrégés par moyenne arithmétique équipondérée pour obtenir le `Score_Attractivite`.

### Classement Top 10 des pays recommandés

Résultats issus de [`data/processed/Recommandations_Expansion_Academy.csv`](data/processed/Recommandations_Expansion_Academy.csv) :

| Rang | Pays | Score d'Attractivité (/ 100) |
| :---: | :--- | :---: |
| **1** | **Inde** (`India`) | **58,98** |
| **2** | **Saint-Marin** (`San Marino`) | **54,95** |
| **3** | **Monaco** (`Monaco`) | **52,61** |
| **4** | **Luxembourg** (`Luxembourg`) | **51,98** |
| **5** | **Liechtenstein** (`Liechtenstein`) | **51,97** |
| **6** | **Italie** (`Italy`) | **51,63** |
| **7** | **Bermudes** (`Bermuda`) | **48,25** |
| **8** | **Autriche** (`Austria`) | **47,11** |
| **9** | **Suisse** (`Switzerland`) | **46,91** |
| **10** | **République Slovaque** (`Slovak Republic`) | **46,83** |

### Lecture stratégique des résultats

- **Un géant démographique en tête (`India`, score `58,98`) :** avec environ `172,7` millions de jeunes en âge d'être au secondaire, l'Inde obtient le score maximal sur le pilier *Taille du marché*, malgré un PIB par habitant modeste (`1 532,02 $` constants 2005).
- **Des micro-États et territoires à très haut pouvoir d'achat (`San Marino`, `Monaco`, `Luxembourg`, `Liechtenstein`, `Bermuda`) :** leurs PIB par habitant très élevés (`57 551 $` à `144 246 $`) et des durées de scolarité secondaire de `7` à `8` ans les propulsent dans le haut du classement, mais sur des viviers démographiques très réduits (et une population secondaire manquante pour Monaco, imputée par la médiane).
- **Des marchés européens de taille exploitable à fort potentiel (`Italy`, `Austria`, `Switzerland`, `Slovak Republic`) :** l'**Italie** (6e, ~`4,5` millions de jeunes, `8` ans de secondaire dont `5` ans de lycée, `34 702,69 $`/hab.) ainsi que l'**Autriche**, la **Suisse** et la **République Slovaque** offrent un compromis opérationnel concret entre volume d'apprenants et capacité à payer.

---

## 4. Processus complet d'installation et d'exécution

### Étape 1 — Prérequis

1. **Git** installé ([git-scm.com](https://git-scm.com/)).
2. **`uv`** installé (gestionnaire d'environnements et de paquets Python) :
   - **Windows (PowerShell) :**
     ```powershell
     powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
     ```
   - **macOS / Linux :**
     ```bash
     curl -LsSf https://astral.sh/uv/install.sh | sh
     ```
   - Vérification :
     ```bash
     uv --version
     ```

### Étape 2 — Récupération du dépôt et installation de l'environnement (`uv`)

1. Cloner le dépôt et se placer dans le dossier du projet :
   ```bash
   git clone https://github.com/GodiForge/p02-analyse-donnees-systemes-educatifs.git
   cd p02-analyse-donnees-systemes-educatifs
   ```
2. Créer l'environnement virtuel `.venv/` (Python 3.12) et installer les dépendances verrouillées dans `uv.lock` :
   ```bash
   uv sync
   ```
   *(Pour regénérer `uv.lock` après une mise à jour de `pyproject.toml` : `uv lock` puis `uv sync`.)*

### Étape 3 — Mise en place des données sources (`data/raw/`)

Les 5 fichiers CSV bruts étant exclus de GitHub (en raison de `EdStatsData.csv` qui pèse ~326 Mo), téléchargez l'archive du jeu de données mise à disposition pour ce projet :

- **Archive ZIP (AWS / OpenClassrooms) :** [Projet+Python_Dataset_Edstats_csv.zip](https://s3-eu-west-1.amazonaws.com/static.oc-static.com/prod/courses/files/Parcours_data_scientist/Projet+-+Donn%C3%A9es+%C3%A9ducatives/Projet+Python_Dataset_Edstats_csv.zip)
- Extrayez les 5 fichiers CSV directement dans `data/raw/` :
  - `data/raw/EdStatsData.csv`
  - `data/raw/EdStatsCountry.csv`
  - `data/raw/EdStatsSeries.csv`
  - `data/raw/EdStatsCountry-Series.csv`
  - `data/raw/EdStatsFootNote.csv`

*(Les consignes détaillées sont également rappelées dans [`data/raw/README.md`](data/raw/README.md).)*

### Étape 4 — Exécution du Notebook Jupyter

1. Enregistrer le noyau Jupyter de l'environnement `.venv` (optionnel si votre IDE sélectionne déjà `.venv` automatiquement) :
   ```bash
   uv run python -m ipykernel install --user --name academy-expansion-data --display-name "Python (EdTech Academy P02)"
   ```
2. Ouvrir [`notebooks/analyse_exploratoire_edstats.ipynb`](notebooks/analyse_exploratoire_edstats.ipynb) dans VS Code ou via Jupyter (`uv run --with jupyter jupyter lab`), sélectionner le noyau `.venv` et exécuter toutes les cellules (**Run All**).
   - Les fichiers CSV de sortie sont écrits dans `data/processed/`.
   - La figure exemple `Distribution_Indicateur_Exemple.png` est générée localement (dans `docs/figures/` si `docs/` existe, sinon à la racine du projet).
