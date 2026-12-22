# Étude de la pollution de l'air en Occitanie

Analyse du lien entre la **pollution de l'air (NOx)**, les **conditions géo-climatiques** et les **caractéristiques socio-économiques** des communes d'Occitanie.

Projet Info-Stat (UE MI0A403T), Université Toulouse Jean-Jaurès, réalisé en équipe de quatre (avril 2026).

## Démarche
1. **Base de données SQLite** construite en Python à partir de trois jeux de données (mesures de pollution, données géo-climatiques, données socio-économiques), avec clés primaires et étrangères (`connect.py`, `insert.py`, `clear.py`).
2. **Requêtes SQL d'analyse** croisant les trois tables, exportées en CSV (`extract.py`, fichiers `P1` à `P5`).
3. **Analyse statistique et rapport** sous R avec RMarkdown (`rapport_Rmd/Rapport_G15.Rmd`).

Le rapport complet se lit directement dans `rapport_Rmd/Rapport_G15.html` (à télécharger puis ouvrir dans un navigateur).

## Technologies
Python, SQLite, SQL, R, RMarkdown.

## Lancer le projet
```
python index.py      # crée BD_Project.db, insère les données et exporte les analyses
```
⚠️ Le fichier brut `mesures_occitanie_journaliere_pollution.csv` (26 Mo) n'est pas inclus : il dépasse la taille autorisée par GitHub. Les résultats d'analyse (`P1` à `P5`) et le rapport sont fournis.
