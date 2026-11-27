# Analyse des ventes : Online Retail II

Analyse de plus d'1 million de transactions réelles d'un e-commerçant britannique (2009-2011).

## Données
Dataset : Online Retail II (UCI Machine Learning Repository).
Non inclus dans le repo : à télécharger et placer dans `data/`.

## Chiffres clés (après nettoyage)
- 1 007 913 lignes, du 01/12/2009 au 09/12/2011
- 40 077 factures, 5 878 clients, 4 917 produits, 43 pays
- 20,5 M£ de chiffre d'affaires

## Nettoyage
Notebook : `notebook/02_nettoyage.ipynb`

Les lignes supprimées (5,6 %) étaient invalides (doublons, annulations, prix nuls), et non incomplètes : aucune imputation n'avait de sens. Les ventes sans identifiant client (22,7 %) ont été conservées pour l'analyse du chiffre d'affaires, et exclues uniquement de la segmentation client, un identifiant ne pouvant pas être estimé.

## Structure
- `notebook/01_exploration.ipynb` : chargement et premier aperçu
- `notebook/02_nettoyage.ipynb` : nettoyage et bilan

## Avancement
- [x] Chargement des données
- [x] Nettoyage
- [ ] Analyse SQL
- [ ] Résultats