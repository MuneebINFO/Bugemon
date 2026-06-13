# Package : `ulb.repository`

## 1. Responsabilité du package

Ce package encapsule tout l'accès aux données persistées : catalogue de Bugemons, étages du donjon, équipes, classement et état de déverrouillage. Il expose une interface composite unique (`IGameRepository`) que le reste de l'application utilise sans connaître les détails de la base de données. Il ne contient aucune logique métier de combat ni aucune classe JavaFX.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `IGameRepository` | Interface composite : regroupe `IBugemonCatalogRepository`, `IFloorRepository`, `IUnlockRepository` + équipes et classement. | — |
| `GameRepository` | Façade qui implémente `IGameRepository` en déléguant à des sous-repositories spécialisés. | `DatabaseBugemon`, `BugemonCatalogRepository`, `FloorRepository`, `UnlockRepository`, `LeaderboardRepository`, `UserDao`. |
| `BugemonCatalogRepository` | Charge le catalogue de Bugemons et leurs compétences depuis la base. | `DatabaseBugemon`. |
| `FloorRepository` | Charge les définitions d'étages et les équipes ennemies associées. | `DatabaseBugemon`, `BugemonCatalogRepository`. |
| `TeamRepository` | Implémentation base de données de `ITeamRepository` : charge et sauvegarde les équipes d'un utilisateur. | `TeamLoader`, `TeamSaver`, `DatabaseBugemon`. |
| `TeamLoader` | Contient uniquement la logique SELECT pour charger les équipes. | `IBugemonCatalogRepository`. |
| `TeamSaver` | Contient uniquement la logique INSERT/DELETE pour persister les équipes dans une transaction. | — |
| `LeaderboardRepository` | Persiste et récupère les entrées du classement. | `DatabaseBugemon`. |
| `UnlockRepository` | Lit et met à jour les Bugemons débloqués pour un utilisateur. | `DatabaseBugemon`. |
| `IBugemonCatalogRepository` | Interface : accès au catalogue et aux copies de Bugemons à un niveau donné. | — |
| `IFloorRepository` | Interface : accès aux définitions d'étages. | — |
| `ITeamRepository` | Interface : chargement et sauvegarde d'équipes. | — |
| `ILeaderboardRepository` | Interface : sauvegarde des entrées de classement. | — |
| `IUnlockRepository` | Interface : gestion des Bugemons débloqués. | — |

## 3. Position dans l'architecture

### Couche

Infrastructure — accès aux données. Isolée derrière des interfaces pour faciliter les tests et l'évolution du schéma.

### Communication avec les autres packages

`GameRepository` est instancié par `GameDataInitializer` (package `controller/session`) au démarrage de l'application. Il est ensuite injecté dans `BattleSystem`, `BattleOutcomeHandler`, et `ApplicationController` via l'interface `IGameRepository`. `TeamRepository` est instancié ponctuellement lors des sauvegardes d'équipe. Aucun package service ou vue n'importe directement les classes concrètes : tous dépendent des interfaces `I*`.

### Données manipulées

- `Bugemon`, `Skill`, `Effect`, `Item`
- `Team`, `FloorDefinition`
- `LeaderboardEntry`, `TowerRunStat`
- `User`

## 4. Analyse MVC

Le package est strictement infrastructure : aucune classe JavaFX, aucune règle métier. Les interfaces `I*` découplent la logique métier des implémentations concrètes, ce qui permet de substituer une implémentation en mémoire pour les tests. `GameRepository` agit comme une façade pour éviter que le reste de l'application n'ait à connaître la décomposition interne.

## 5. Résumé pour lecteur

Commencer par `IGameRepository` pour comprendre le contrat global d'accès aux données. Ensuite, `GameRepository` montre comment cette interface est satisfaite par délégation. `BugemonCatalogRepository` et `FloorRepository` gèrent les données en lecture seule du jeu ; `TeamRepository` (avec `TeamLoader`/`TeamSaver`) gère les données mutables de l'utilisateur. Ne jamais importer les classes concrètes directement depuis la couche service : utiliser toujours les interfaces `I*`.
