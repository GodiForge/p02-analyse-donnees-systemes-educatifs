# Données brutes — World Bank Education Statistics (EdStats)

Ce dossier doit contenir les 5 fichiers CSV sources de la Banque Mondiale utilisés par les scripts et le notebook :

- `EdStatsData.csv` (~326 Mo) — Table de faits principale (pays × indicateurs × années)
- `EdStatsCountry.csv` (~140 Ko) — Référentiel des pays et agrégats géographiques
- `EdStatsSeries.csv` (~3,7 Mo) — Dictionnaire des indicateurs éducatifs et macroéconomiques
- `EdStatsCountry-Series.csv` (~49 Ko) — Métadonnées des sources par pays et indicateur
- `EdStatsFootNote.csv` (~40 Mo) — Notes méthodologiques annuelles

> **Pourquoi ces fichiers ne sont-ils pas versionnés sur GitHub ?**
> GitHub impose une limite stricte de **100 Mo par fichier** (`EdStatsData.csv` pèse ~326 Mo). Les fichiers `.csv` de `data/raw/` sont donc exclus via `.gitignore`.

## Téléchargement des données

1. Rendez-vous sur le portail officiel de la Banque Mondiale :
   [Education Statistics (EdStats) — World Bank Data Catalog](https://datacatalog.worldbank.org/search/dataset/0038480/education-statistics)
2. Téléchargez l'archive CSV complète et extrayez les 5 fichiers `EdStats*.csv` directement dans ce dossier `data/raw/`.

