# ml_supervised_learning

Dépôt de mes exercices et mini-projets en **apprentissage supervisé** (classification et régression), menés de bout en bout avec **scikit-learn**.

Chaque projet est autonome : données, notebooks et README propre.

## Organisation

- [`classification/`](./classification) : projets où la cible est une catégorie
- [`regression/`](./regression) : projets où la cible est une valeur numérique

La liste des projets est détaillée dans le README de chaque dossier.

## Méthode générale

Chaque projet suit, autant que possible, la même démarche :

1. Cadrage : objectif, cible, contrainte métier, métrique prioritaire
2. Nettoyage des données
3. Analyse exploratoire (EDA)
4. Séparation train / test (stratifiée si les classes sont déséquilibrées)
5. Préprocesseur + pipeline, pour éviter toute fuite de données
6. Baseline, puis comparaison de modèles en validation croisée
7. Optimisation des hyperparamètres
8. Évaluation finale sur le test avec les métriques adaptées, puis diagnostic des erreurs

## Stack

Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter

## Lancer un projet

```bash
git clone https://github.com/wilfriedx20/ml-exercises.git
cd ml-exercises
pip install pandas numpy scikit-learn matplotlib seaborn pyarrow jupyter
jupyter notebook
```

Les notebooks d'un projet sont numérotés et s'exécutent dans l'ordre.


## Contexte

Ce dépôt reflète ma progression en machine learning. Les retours sont les bienvenus.
