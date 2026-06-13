# Package : controller/battle

## 1. Responsabilité du package

Ce package est responsable de la coordination entre la logique de combat et l'interface utilisateur.
Il intervient lorsqu'un combat démarre, pendant chaque tour (sélection d'attaque, d'objet, changement de Bugemon) et à la fin du combat.
Il ne doit pas gérer les règles métier du combat (calcul de dégâts, effets, ordre des tours), qui appartiennent au package `service/battle`.

Ce package contient quatre sous-packages : `freeMode/`, `towerMode/`, `inventory/` et `party/`, qui encapsulent les comportements spécifiques à chaque contexte.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `BattleController` | Reçoit les inputs joueur, gère les menus UI et coordonne les sous-composants du combat. | `BattleSystem`, `BattleTurnHandler`, `BattleUiBuilder` |
| `BattleNavigator` | Centralise la navigation post-combat (level-up, fin de combat, retour menu). | `ApplicationController`, `BattleSystem` |
| `BattleTurnHandler` | Gère la machine à états du tour (messages, attente d'input, navigation pendante). | `BattleSystem`, `BattleNavigator`, `BattleView` |
| `BattleUiBuilder` | Construit tous les objets UI state nécessaires au rendu (stats, compétences, jauge spéciale, messages colorés). | `BattleSystem` |
| `EndBattleController` | Gère l'écran de fin de combat : affiche le résultat, les Bugemons gagnants et sauvegarde le score. | `BattleSystem`, `ScoreRepository` |

### Sous-packages

| Sous-package | Classe principale | Rôle |
| --- | --- | --- |
| `inventory/` | `InventorySelectionController` | Gère l'écran de sélection d'objet pendant le combat. |
| `party/` | `PartySelectionController` | Contrôle l'écran de changement de Bugemon durant un combat. |
| `freeMode/` | `FreeBattleController` | Comportement spécifique au mode combat libre. |
| `towerMode/` | `NoController`, `NoLevelupController`, `NoRewardsController`… | Comportement spécifique au mode tower. |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Contrôleur**. Il orchestre les interactions entre la vue et les services de combat, sans contenir de logique métier propre.

### Communication avec les autres packages

Le package reçoit les actions du joueur (attaque, objet, abandon) depuis `BattleView` via l'interface `BattleView.Listener` implémentée par `BattleController`.
Il lit et modifie l'état du combat à travers `BattleSystem` (service/battle).
Il renvoie les états UI construits par `BattleUiBuilder` à la vue, et délègue la navigation post-combat à `ApplicationController`.

### Données manipulées

Les principaux objets manipulés sont :

- `Bugemon`
- `Skill`
- `Team`
- `Item`
- `BattleState`
- `GameMode`
- `BattleIntroUiState`

## 4. Analyse MVC

Le package ne dépend pas de JavaFX pour sa logique, seuls les builders et le contrôleur principal détiennent une référence à `BattleView`.
La logique de calcul des dégâts, des effets et de l'ordre des tours est isolée dans `service/battle`.
Les classes de vue appellent ce package uniquement via les listeners définis dans les interfaces de vue.
