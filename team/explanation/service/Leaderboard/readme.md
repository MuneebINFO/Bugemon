# Package Leaderboard

## 1. Responsabilité du package
Le package reçoit les statistiques de fin de run depuis `NoTowerStrategy`. 
Il calcule le score et accumule les données de combat à travers `NoRunStatsTracker`. 
Il persiste et expose les entrées du classement via `IGameRepository`, que `LeaderboardController` utilise ensuite pour alimenter la vue.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| -- | --- | -- |
| `Leaderboard` | Calcule le score d'une run, crée une entrée et la persiste dans le repository. | `IGameRepository` (sauvegarde et charge les entrées) |
| `NoRunStatsTracker` | Accumule les statistiques d'une run NO tower (victoires, étages, Bugemons perdus) et les expose en RunStat. | `NOProgressionResult` (interprète l'issue de chaque combat) |

## 3. Position dans l’architecture

### Couche

Ce package appartient à la couche Service. Il contient la logique de scoring et d'accumulation des statistiques de run, et est utilisé exclusivement par les contrôleurs.

### Communication avec les autres packages
Le package reçoit les données de combat depuis NoTowerSession (controller/tower), qui appelle `NoRunStatsTracker.recordBattle()` après chaque combat et `toRunStat()` en fin de run.
Il reçoit ensuite le `RunStat` produit via `LeaderboardController`, qui appelle `Leaderboard.addEntry()` pour calculer le score et créer l'entrée.
Il persiste et charge les entrées du classement à travers `IGameRepository`, et renvoie la liste des entrées au `LeaderboardController`, qui les transmet à `LeaderboardView` pour l'affichage.

### Données manipulées

Non. Le package ne modifie aucun objet métier existant, 
il ne touche pas aux Bugemon, Team, ou User. Il se contente de lire leurs données pour produire des statistiques et des scores, sans jamais les altérer.

## 4. Analyse MVC

Le package ne dépend pas de JavaFX. Il ne contient aucune classe graphique.
La logique de scoring et d'accumulation des statistiques est isolée dans des services dédiés.
Les classes de vue appellent ce package indirectement via `LeaderboardController`.