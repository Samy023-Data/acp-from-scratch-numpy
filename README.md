# ACP *from scratch* avec NumPy — Analyse pluviométrique

<!-- PORTFOLIO-HIGHLIGHTS:START -->
![Python](https://img.shields.io/badge/Python-NumPy%20Pur-013243?logo=numpy&logoColor=white) ![Math](https://img.shields.io/badge/Alg%C3%A8bre%20Lin%C3%A9aire-ACP%20from%20scratch-2563EB)

## Chiffres clés (30 stations climatiques × 12 mois)

| Axe principal | Inertie expliquée | Inertie cumulée |
|---|---|---|
| **PC1** *(niveau pluviométrique global)* | **64,3 %** | **64,3 %** |
| **PC2** *(contraste saisonnier hiver/été)* | **27,3 %** | **91,6 %** |

> Les **2 premiers axes factoriels** calculés manuellement via `np.linalg.eigh` restituent **91,6 % de la variance totale** des précipitations mensuelles.

## Aperçu visuel (Éboulis des valeurs propres & Plan factoriel)

![Éboulis des valeurs propres et plan factoriel PC1 x PC2](images/acp_pluviometrie.png)

> **Ce que ce graphique prouve :** L'implémentation manuelle en NumPy pur (`np.linalg.eigh`) compresse 12 variables mensuelles corrélées en 2 axes orthogonaux tout en conservant **91,6 %** de l'information totale (`PC1 = 64,3 %`, `PC2 = 27,3 %`). **Conclusion :** Le plan factoriel distingue clairement les stations à forte pluviométrie annuelle (axe PC1) de celles marquées par un contraste saisonnier hiver/été (axe PC2), et isole visuellement les profils atypiques.
<!-- PORTFOLIO-HIGHLIGHTS:END -->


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
