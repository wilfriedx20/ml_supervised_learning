# Classification

Projets où la cible est une **catégorie** (binaire ou multi-classes).

## Projets

| Projet | Objectif | Métrique prioritaire |
|---|---|---|
| [Churn](./churn) | Prédire les clients qui résilient | Recall |
| [Viral Songs](./viral_songs) | Détecter les chansons virales | Recall |

## Démarche type

- **Cible** : vérifier sa répartition. Si les classes sont déséquilibrées, utiliser un split **stratifié** et une validation croisée `StratifiedKFold`
- **Métrique** : la choisir selon le coût des erreurs (faux négatifs vs faux positifs), pas l'accuracy seule
- **Pipeline** : `ColumnTransformer` + modèle, pour éviter toute fuite de données
- **Comparaison** : modèles simples d'abord (régression logistique), puis modèles plus complexes si nécessaire
- **Optimisation** : `GridSearchCV` avec le critère aligné sur la métrique prioritaire
- **Évaluation finale** : `classification_report` et matrice de confusion sur le jeu de test

## Métriques usuelles

| Métrique | À privilégier quand… |
|---|---|
| Recall | rater un cas positif coûte cher |
| Precision | une fausse alerte coûte cher |
| F1 | on cherche un compromis precision / recall |
| Accuracy | les classes sont équilibrées |
