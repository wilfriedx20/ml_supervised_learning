# Régression

Projets où la cible est une **valeur numérique**.

## Projets

| Projet | Objectif |
|---|---|
| [House Price](./HousePrice) | Estimer le prix d'une maison |
| [Energy Consumption](./EnergyConsumption) | Prédire la consommation énergétique de bâtiments |

## Démarche type

- **Baseline** : `DummyRegressor` pour situer les autres modèles
- **Pipeline** : `ColumnTransformer` + modèle, pour éviter toute fuite de données
- **Comparaison** : modèles simples d'abord (régression linéaire), puis modèles plus complexes si nécessaire
- **Validation croisée** : `KFold`, avec plusieurs métriques
- **Évaluation finale** sur le jeu de test
- **Diagnostic** : réel vs prédit, résidus, distribution des résidus, courbe d'apprentissage

## Métriques usuelles

| Métrique | Lecture |
|---|---|
| MAE | erreur moyenne, dans l'unité de la cible |
| RMSE | comme la MAE, mais pénalise davantage les grosses erreurs |
| R² | part de la variance expliquée (1 = parfait) |
