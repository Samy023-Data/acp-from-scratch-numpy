# ACP *from scratch* avec NumPy — Analyse pluviométrique

Implémentation mathématique complète d'une **Analyse en Composantes Principales (ACP)** en Python uniquement avec **NumPy** (sans `scikit-learn`), illustrée d'abord sur une matrice d'exemple puis appliquée à un jeu de données pluviométriques de 30 stations en climat tempéré.

## Objectifs du projet

- Comprendre et coder chaque étape d'une ACP : centrage, matrice de variance-covariance, calcul et tri des valeurs/vecteurs propres, inertie expliquée et projection factorielle.
- Appliquer la méthode à des données climatiques réelles (précipitations mensuelles et annuelles en mm) pour identifier des regroupements de stations et détecter les valeurs aberrantes.

## Structure du dépôt

```text
acp-from-scratch-numpy/
├── acp_from_scratch.ipynb      # Notebook principal (Partie 1 : théorie, Partie 2 : données climatiques)
├── data/
│   └── climat_pluie_tempere.csv # Relevés pluviométriques (30 stations x 13 variables)
├── requirements.txt            # Dépendances Python
├── .gitignore
└── README.md
```

## Principaux résultats

- Les **2 premiers axes principaux** expliquent **98,98 %** de l'inertie totale (95,57 % pour l'axe 1 et 3,41 % pour l'axe 2).
- La projection sur le premier plan factoriel met clairement en évidence une station atypique (**ligne 24 — Valdivia, Chili**, avec 2 666 mm de précipitations annuelles).

## Installation et exécution

```bash
git clone <url-du-depot>
cd acp-from-scratch-numpy
python -m venv .venv
source .venv/bin/activate  # Sous Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook acp_from_scratch.ipynb
```

## Technologies utilisées

- **Python 3**
- **NumPy** (algèbre linéaire et décomposition spectrale)
- **Pandas** (chargement CSV)
- **Matplotlib** (éboulis des valeurs propres et plan factoriel)
