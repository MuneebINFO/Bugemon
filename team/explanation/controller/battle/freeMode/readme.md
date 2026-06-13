# Package : controller/battle/freeMode

## 1. Responsabilité du package

Ce package est responsable du comportement du mode combat libre (Free Battle).
Il intervient lorsque le joueur choisit de lancer un combat sans progression, contre un adversaire aléatoire.
Il ne doit pas gérer la logique du combat elle-même, qui appartient à `service/battle`.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `FreeBattleController` | Implémente `GameModeStrategy` pour le mode libre : met les Bugemons au niveau max, prépare le combat et navigue vers l'écran de jeu. | `ApplicationController` |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Contrôleur**. Il encapsule le comportement spécifique au mode libre via le pattern Strategy.

### Communication avec les autres packages

Le package reçoit l'équipe sélectionnée depuis `ApplicationController` via `startGameWithTeam()`.
Il configure le combat en appelant `app.setGameMode()`, `app.setPlayerTeam()` et `app.prepareBattle()`.
Il renvoie le résultat de fin de combat en naviguant vers `END_BATTLE` via `app.navigateTo()`.

### Données manipulées

- `Team`
- `Bugemon`
- `GameMode`
- `BattleIntroUiState`

## 4. Analyse MVC

Le package ne contient aucune classe graphique et ne dépend pas de JavaFX directement.
Il délègue toute navigation et tout accès aux données à `ApplicationController`.
Les classes de vue n'interagissent jamais directement avec ce package.