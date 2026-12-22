# RL-VLM-F — Open Drawer

**Auteur : Mohamed Naseur KABOUDI**

Master 2 Automatique et Robotique — Sorbonne Université

Projet AIHM — Version 1

## Objectif

Reproduction simplifiée et extension de l'article RL-VLM-F
(Wang et al., ICML 2024) sur l'environnement Open Drawer
de MetaWorld.

## Travaux réalisés

- Apprentissage de récompenses à partir de préférences visuelles.
- Comparaison des préférences Gemini et Ground Truth.
- Entraînement de modèles CNN et d'agents SAC.
- Comparaison de VLM locaux gratuits.
- Étude de robustesse et Domain Randomization.
- Analyse des résultats par rapport à l'article original.

## Résultats principaux

| Agent | Pas d'entraînement | Taux de réussite |
|---|---:|---:|
| SAC Gemini - 3 CNN | 15 000 | 100 % |
| SAC Ground Truth - 3 CNN | 15 000 | 0 % |

Résultats obtenus sur 10 épisodes d'évaluation,
avec une seule graine d'entraînement SAC.

## Statut

Première version expérimentale fonctionnelle.
Reproduction partielle de l'article avec un budget de calcul réduit.
