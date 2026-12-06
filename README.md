# Projet d'Apprentissage Non Supervisé - Inférence variationnelle pour l'ACP probabiliste de Poisson, Chiquet et al.
Ce dépôt contient une reproduction des résultats de l'article de Chiquet et al., ainsi que ma propre implémentation du modèle d'interet. 

Projet réalisé dans le cadre du Master 2 MIA, module « Apprentissage Non Supervisé ».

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

Par exemple, pour exécuter un script Python :

```bash
uv run python implementation_perso.py
```

## Données

Les données sont incluses dans le dépôt. Elles correspondent au dataset utilisé par les auteurs dans la partie 7.2 de l'article (Oak powdery mildew pathobiome)

## Auteur

- Justine LESECQ