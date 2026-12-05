# P02 — Analyse des Données de Systèmes Éducatifs (EdTech Academy)

[![Python](https://img.shields.io/badge/Python-%3E%3D3.9%20(test%C3%A9%203.12)-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![uv](https://img.shields.io/badge/Package%20Manager-uv-DE5FE9?logo=astral&logoColor=white)](https://docs.astral.sh/uv/)
[![Pandas](https://img.shields.io/badge/Pandas-3.x-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)

Projet d'analyse exploratoire des données ouvertes de la Banque Mondiale (**Education Statistics — EdStats**) visant à déterminer les pays à plus fort potentiel pour l'expansion internationale de la start-up **EdTech Academy** (formation en ligne à destination des **lycéens** et **étudiants universitaires**).

---

## Sommaire

1. [Arborescence du projet & périmètre GitHub](#1-arborescence-du-projet--périmètre-github)
2. [Détail complet de la démarche analytique (Notebook)](#2-détail-complet-de-la-démarche-analytique-notebook)
3. [Contenu complet et explications de la présentation finale (PPTX)](#3-contenu-complet-et-explications-de-la-présentation-finale-pptx)
4. [Processus complet de déploiement et d'exécution](#4-processus-complet-de-déploiement-et-dexécution)

---

## 1. Arborescence du projet & périmètre GitHub

Ce dépôt est structuré pour séparer clairement le code et les livrables légers versionnés sur GitHub des fichiers bruts volumineux et documents locaux exclus par `.gitignore` :

```text
p02-analyse-donnees-systemes-educatifs/
├── .gitignore                                       # Exclut .venv/, data/raw/*.csv (> 100 Mo) et docs/
├── .python-version                                  # Version Python cible (3.12)
├── pyproject.toml                                   # Configuration du projet et dépendances Python (uv)
├── uv.lock                                          # Verrouillage déterministe des dépendances résolues
├── README.md                                        # Documentation complète (méthodologie, PPTX, déploiement)
│
├── notebooks/
│   └── Godinho_Mikael_1_notebook_072026.ipynb       # Notebook complet d'analyse exploratoire et de scoring
│
├── data/
│   ├── raw/
│   │   ├── README.md                                # Source Banque Mondiale et consignes de téléchargement
│   │   └── (EdStats*.csv en local uniquement)       # Ignoré par Git via .gitignore (EdStatsData.csv ≈ 326 Mo)
│   └── processed/
│       ├── Matrice_Pays_Indicateurs_Clean.csv       # Matrice nettoyée finale (212 pays × 4 piliers)
│       └── Recommandations_Expansion_Academy.csv    # Palmarès final Top 10 avec Score_Attractivite (/100)
│
└── docs/                                            # [Ignoré par Git] Support PPTX et graphiques locaux
    ├── Godinho_Mikael_2_presentation_072026.pptx    # Présentation finale (11 slides)
    └── figures/                                     # Visuels exportés (PNG haute définition)
```

> **Note sur `.gitignore` :**
> - `data/raw/*.csv` est exclu car `EdStatsData.csv` pèse ~326 Mo et dépasse la limite stricte de **100 Mo par fichier** imposée par GitHub.
> - `docs/` (qui regroupe la présentation `.pptx` et les images générées) ainsi que `.venv/` sont également ignorés afin de garder le dépôt GitHub léger, propre et centré sur le code, la configuration `uv` et les résultats CSV exploitables.

---

## 2. Détail complet de la démarche analytique (Notebook)

L'intégralité du pipeline est implémentée dans [`notebooks/Godinho_Mikael_1_notebook_072026.ipynb`](notebooks/Godinho_Mikael_1_notebook_072026.ipynb) et se décompose en **5 grandes phases** :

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
   - `Distribution_Indicateur_Exemple.png` (sauvegardé dans `docs/figures/`)

---

## 3. Contenu complet et explications de la présentation finale (PPTX)

Cette section restitue et explique l'ensemble des **11 diapositives** du support final `Godinho_Mikael_2_presentation_072026.pptx` (stocké localement dans `docs/`).

---

### Slide 1 — Page de titre
- **Titre :** *Expansion Stratégique Internationale — Analyse Exploratoire des Données de la Banque Mondiale*
- **Auteur :** Mikael Godinho • Data Team • EdTech Academy
- **Message clé :** Cadrage exécutif de l'étude destinée à la direction pour éclairer les choix d'implantation internationale à partir de données macroéconomiques et éducatives fiables.

---

### Slide 2 — Contexte & Objectifs
- **Le Défi :** *EdTech Academy*, start-up spécialisée dans la formation en ligne, souhaite s'implanter à l'international.
- **La Cible :** Les lycéens et les étudiants universitaires à travers le monde.
- **L'Objectif :** Mener une analyse de données macroéconomiques et éducatives pour identifier les pays à plus fort potentiel de ROI.
- **La Source :** Open Data de la Banque Mondiale (*Education Statistics*).
- **Explication :** Dès le départ, toute la sélection des données est guidée par un besoin business précis : exclure l'enseignement primaire/collège pour cibler le public lycée et supérieur, tout en vérifiant la solvabilité des marchés.

---

### Slide 3 — Méthodologie d'Audit & Nettoyage
- **Audit Initial :** Analyse de la matrice principale de plus de **886 900 lignes et 70 colonnes** (`886 930 × 70`). Détection et suppression des colonnes vides (et contrôle des doublons).
- **Filtre Géographique :** Élimination des zones agrégées (ex. *"Arab World"*) pour ne conserver que les **214 pays souverains** pertinents.
- **Filtre Temporel :** Suppression des données prévisionnelles instables (`> 2017`) et de l'historique obsolète pré-numérique (`< 2005`).
- **Explication :** Sans ce double nettoyage, un pays comme la France serait compté plusieurs fois (seul et dans les totaux régionaux européens/mondiaux) et les indicateurs seraient faussés par des prévisions non observées ou des chiffres antérieurs à la généralisation d'Internet.

---

### Slide 4 — Réduction du Périmètre Métier
- **Chiffre clé :** **`17` Indicateurs Stratégiques Validés**
- **Approche en Entonnoir :** À partir des **`3 600` séries initiales** (`3 665` séries exactement), application d'un double filtrage :
  - **Ciblage sémantique :** Isolement des mots-clés liés au public cible (`Secondary`, `Tertiary`, `Higher`, `15-24`) et exclusion stricte du collège (`Lower Secondary`).
  - **Ciblage de qualité :** Analyse de complétude pour chaque indicateur ; seuls les indicateurs les plus documentés sur la période **2010–2015** ont été retenus.
- **Explication :** Un indicateur pertinent sur le papier est inutilisable s'il n'est renseigné que par 20 pays. Croiser pertinence métier et densité de remplissage garantit une base de comparaison équitable entre pays.

---

### Slide 5 — La Chasse aux Doublons Statistiques
- **Problème posé :** Éviter qu'un pays marque deux fois des points sur le même critère en cas de données redondantes.
- **Corrélations :** Confrontation des méthodes de **Pearson** et **Spearman**.
- **Choix du rang (Spearman) :** Plus adapté et robuste pour lisser les écarts colossaux de volumes entre les géants mondiaux (Inde, Chine) et les petits États.
- **Filtrage :** Tout indicateur avec une corrélation supérieure à **90 %** a été supprimé.
- **Résultat :** **`13` indicateurs écartés** → **`4` piliers totalement indépendants** isolés pour le modèle final.
- **Explication :** Par exemple, le PIB/habitant en dollars constants, en dollars courants et en PPA, ou encore le nombre de jeunes secondaires total, filles et garçons, mesurent la même réalité : les conserver tous surpondérerait artificiellement la richesse ou la démographie dans le score final.

---

### Slide 6 — Les 4 Piliers d'Analyse Finaux
1. **Le Pouvoir d'Achat** — *`GDP per capita (en $ US constants)`* : Mesure essentielle de la capacité financière des foyers.
2. **La Taille du Marché** — *`Population of the official age for secondary education`* : Nombre total de jeunes cibles en âge d'être dans l'enseignement secondaire.
3. **La Durée Secondaire** — *`Theoretical duration of secondary education`* : Combien d'années un élève reste globalement dans le système secondaire.
4. **La Durée Lycée** — *`Theoretical duration of upper secondary education`* : Un standard fort pour modéliser notre parcours de second cycle.
- **Explication :** Ces 4 piliers couvrent de façon orthogonale deux dimensions business complémentaires : la **demande potentielle & durée d'engagement** (taille de cohorte + durée d'études) et la **capacité à payer** (PIB par habitant).

---

### Slide 7 — Construction de l'Algorithme de Notation
- **Imputation :** Pour ne pas pénaliser un pays sur un simple « oubli » déclaratif, les valeurs manquantes sont remplacées par la **valeur médiane mondiale** du critère.
- **Normalisation :** Les millions de dollars et les volumes démographiques ne se comparent pas directement. Tous les critères ont été mis à l'échelle pour s'exprimer sous forme de **note de `0` à `100`** (normalisation Min-Max).
- **Score d'Attractivité :** La moyenne des quatre scores normalisés donne une note finale d'attractivité, créant un palmarès clair, transparent et fiable.
- **Explication :** Le recours à la médiane (plutôt qu'à la moyenne) protège les imputations contre la distorsion causée par les extrêmes mondiaux, et la règle de calcul équipondérée sur 100 est immédiatement auditée par des décideurs non techniques.

---

### Slide 8 — Le Top 10 Mondial Recommandé

| Rang | Pays | Score / 100 |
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

---

### Slide 9 — Top 5 : La Dominance Démographique et Économique
- **Visuel :** Graphique en barres horizontales mettant en avant le Top 5 :
  - **Inde :** `59,0`
  - **Saint-Marin :** `55,0`
  - **Monaco :** `52,6`
  - **Luxembourg :** `52,0`
  - **Liechtenstein :** `52,0`
- **Conclusion présentée sur la slide :**
  > *« L'Inde s'impose largement à la première place grâce à son immense volume démographique, suivie par un quatuor de micro-États et nations européennes à très fort pouvoir d'achat (Saint-Marin, Monaco, Luxembourg, Liechtenstein). »*
- **Lecture stratégique / prise de recul :** Ce palmarès révèle deux profils de marchés très distincts :
  - Un **géant démographique** (**Inde**, ~172,7 millions de jeunes en âge d'être au secondaire) qui capture la note maximale sur le pilier *Taille du marché*.
  - Des **marchés européens à très fort pouvoir d'achat et longue scolarité** : si les micro-États (Saint-Marin, Monaco, Liechtenstein) obtiennent des scores élevés par leur PIB/habitant extrême et leur durée de scolarité, des pays de taille plus exploitable présents dans le Top 10 comme **l'Italie** (6e, ~4,5 M de jeunes et lycée de 5 ans), **l'Autriche** (8e), **la Suisse** (9e) ou la **République Slovaque** (10e) offrent un équilibre opérationnel concret entre volume d'élèves et solvabilité.

---

### Slide 10 — Reproductibilité & DevOps : Industrialisation du Process
- **Message clé :** Les résultats de cette étude ne sont pas statiques ; ils ont été conçus pour être partagés, audités et mis à jour.
- **Export des données :** La matrice finale normalisée et les recommandations ont été exportées en **CSV** (`data/processed/`) pour que les équipes business puissent opérer leurs propres projections.
- **Garantie technique :** L'environnement de travail a été figé via le gestionnaire de paquets **`uv`** et un fichier **`pyproject.toml`** (complété par `uv.lock`). Tout collaborateur peut relancer le notebook sans conflit de dépendances.

---

### Slide 11 — Clôture
- **Message :** *Des questions ? Merci pour votre attention !* — **Mikael Godinho | Data Team | EdTech Academy**

---

## 4. Processus complet de déploiement et d'exécution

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

### Étape 2 — Récupération du dépôt & installation de l'environnement (`uv`)

1. Cloner le dépôt (ou se placer dans le dossier `p02-analyse-donnees-systemes-educatifs`) :
   ```bash
   git clone https://github.com/<votre-utilisateur>/p02-analyse-donnees-systemes-educatifs.git
   cd p02-analyse-donnees-systemes-educatifs
   ```
2. Créer l'environnement virtuel `.venv/` (Python 3.12) et installer les dépendances exactes verrouillées dans `uv.lock` :
   ```bash
   uv sync
   ```
   *(Pour regénérer `uv.lock` après une mise à jour de `pyproject.toml` : `uv lock` puis `uv sync`.)*

### Étape 3 — Mise en place des données sources (`data/raw/`)

Les 5 fichiers CSV bruts de la Banque Mondiale étant exclus de GitHub (en raison de `EdStatsData.csv` qui pèse ~326 Mo), téléchargez-les depuis le portail officiel :

- Source : [Education Statistics (EdStats) — World Bank Data Catalog](https://datacatalog.worldbank.org/search/dataset/0038480/education-statistics)
- Placez ces 5 fichiers directement dans `data/raw/` :
  - `data/raw/EdStatsData.csv`
  - `data/raw/EdStatsCountry.csv`
  - `data/raw/EdStatsSeries.csv`
  - `data/raw/EdStatsCountry-Series.csv`
  - `data/raw/EdStatsFootNote.csv`

*(En local dans cet espace de travail, les 5 fichiers sont déjà présents dans `data/raw/`.)*

### Étape 4 — Exécution du Notebook Jupyter

1. Enregistrer le noyau Jupyter de l'environnement `.venv` (optionnel si votre IDE sélectionne déjà `.venv` automatiquement) :
   ```bash
   uv run python -m ipykernel install --user --name academy-expansion-data --display-name "Python (EdTech Academy P02)"
   ```
2. Ouvrir [`notebooks/Godinho_Mikael_1_notebook_072026.ipynb`](notebooks/Godinho_Mikael_1_notebook_072026.ipynb) dans VS Code ou via Jupyter (`uv run --with jupyter jupyter lab`), sélectionner le noyau `.venv` et exécuter toutes les cellules (**Run All**).
   - Les fichiers CSV de sortie sont écrits dans `data/processed/`.
   - La figure exemple `Distribution_Indicateur_Exemple.png` est générée dans `docs/figures/`.

### Étape 5 — Déploiement du projet sur GitHub

1. Créer un nouveau dépôt vide sur GitHub nommé **`p02-analyse-donnees-systemes-educatifs`** (sans cocher *Add a README* ni *.gitignore*).
2. Depuis le dossier `p02-analyse-donnees-systemes-educatifs/`, initialiser Git et contrôler ce qui sera suivi :
   ```bash
   git init
   git branch -M main
   git status
   ```
   > **Contrôle obligatoire avant commit :** vérifiez que `data/raw/EdStatsData.csv`, `docs/` et `.venv/` n'apparaissent **pas** dans `git status` (ils sont bloqués par `.gitignore`).
3. Créer le premier commit et pousser sur GitHub :
   ```bash
   git add .
   git commit -m "feat: initialisation du depot P02 EdTech Academy"
   git remote add origin https://github.com/<votre-utilisateur>/p02-analyse-donnees-systemes-educatifs.git
   git push -u origin main
   ```
