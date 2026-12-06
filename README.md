# Inférence variationnelle pour l'ACP probabiliste de Poisson (Chiquet et al.)

Ce dépôt contient une reproduction des résultats de l'article de Chiquet et al., ainsi que ma propre implémentation du modèle d'intéret (PLN-PCA).

Projet réalisé dans le cadre du Master 2 MIA, module « Apprentissage Non Supervisé ».

## Référence

Chiquet, J., Mariadassou, M., Robin, S. *Variational inference for probabilistic poisson
PCA*, 2018. 

## Contenu du dépôt

- `pln_verif.ipynb` : reproduction des résultats de l'article avec le package `pyPLNmodels`
- `implementation_perso.ipynb` : ma propre implémentation du modèle
- `src/pln_test/` : initialisation du projet
- `counts.tsv`, `offsets.tsv`, `metadata.tsv` : données (Oak powdery mildew pathobiome, partie 7.2 de l'article)
- `pyproject.toml`, `uv.lock`, `.python-version` : environnement Python

## Installation

Le projet utilise [uv](https://docs.astral.sh/uv/) pour gérer l'environnement Python et les dépendances.

1. Installer uv (si ce n'est pas déjà fait) :

```bash
pip install uv
```

2. Cloner le dépôt :

```bash
git clone https://github.com/justinelesecq/PLN-PCA-implementation.git
cd PLN-PCA-implementation
```

3. Créer l'environnement et installer les dépendances (versions exactes de `uv.lock`, et version de Python de `.python-version`) :

```bash
uv sync
```

4. Lancer Jupyter avec cet environnement :

```bash
uv run jupyter notebook
```

## Données

Les données sont incluses dans le dépôt. Elles correspondent au dataset utilisé par les auteurs dans la partie 7.2 de l'article (Oak powdery mildew pathobiome)

## Auteur

- Justine LESECQ