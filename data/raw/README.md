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

1. Téléchargez l'archive du jeu de données mise à disposition pour ce projet (OpenClassrooms / AWS) :
   [Projet+Python_Dataset_Edstats_csv.zip](https://s3-eu-west-1.amazonaws.com/static.oc-static.com/prod/courses/files/Parcours_data_scientist/Projet+-+Donn%C3%A9es+%C3%A9ducatives/Projet+Python_Dataset_Edstats_csv.zip)
2. Extrayez les 5 fichiers `EdStats*.csv` directement dans ce dossier `data/raw/`.

