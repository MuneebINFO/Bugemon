# Package : `ulb.controller.battle.towerMode`

## 1. Responsabilité du package

Ce package pilote les flux **contrôleur** liés à la progression: tour NO, récompenses de niveau, et écran de level-up.  
Il orchestre les transitions entre vue, services métier et `ApplicationController`.

## 2. Inventaire des classes

| Classe                | Rôle principal | Dépendance critique |
|-----------------------| --- | --- |
| `NoTowerStrategy`     | Définit le mode de jeu NO Tower et la navigation post-combat. | Utilise `NOProgressionService` et `ApplicationController`. |
| `NoController`        | Contrôleur de l’écran hub de la tour NO (état courant, actions joueur). | Utilise `NOView` et `ApplicationController`. |
| `NoTowerSession`      | Stocke l’état d’un run NO (aventure active, outcome en attente, stats run). | Utilise `NOProgressionResult`, `NoRunStatsTracker`, `TowerRunStat`. |
| `NoLevelupController` | Gère le choix et l’application des bonus de level-up. | Utilise `BattleSystem`, `LevelUpBonusService`, `LevelupView`. |
| `NoRewardsController` | Prépare et affiche la liste des récompenses par niveau. | Utilise `IGameRepository` et `RewardsView`. |
| `LevelupDisplayBuilder` | Construit les données d'affichage pour l'écran de level-up à partir des objets métier. | Utilise `Bugemon`, `Bonus`, `LevelupDisplayData` et `BonusDisplayData`. |

## 3. Position dans l’architecture

### Couche

Ce package appartient à la couche **Contrôleur**.  
Il coordonne les interactions utilisateur et délègue la logique métier aux services/modèles.

### Communication avec les autres packages

Il reçoit les événements UI via `NOView`, `LevelupView`, `RewardsView` puis appelle `ApplicationController` pour naviguer/lancer les actions globales.  
Il délègue la progression NO à `NOProgressionService`, l’état de run à `NoTowerSession`, et lit/écrit les données via `BattleSystem`, `IGameRepository`, `NO`, `Team`, `Room`.

## 4. Données manipulées

Les principaux objets manipulés sont :

- `NO`
- `Room`
- `Team`
- `NOProgressionResult`
- `TowerRunStat`
- `Bugemon`
- `Bonus`
- `LevelRewardDisplay`

## 5. Analyse MVC

Le package respecte globalement MVC : les contrôleurs dépendent d’interfaces/objets de vue, et la logique métier est majoritairement poussée vers des services (`NOProgressionService`, `LevelUpBonusService`) ou l’état domaine (`NoTowerSession`, `NO`).  
Aucune classe de ce package ne construit directement des composants JavaFX.  