# Package : controller/menu/teamSelection

## 1. Responsabilité du package

Ce package gère l'écran de sélection d'équipe affiché avant le démarrage d'un combat.
Il permet au joueur de choisir, créer, renommer et supprimer des équipes, puis de lancer la partie avec l'équipe sélectionnée.
Les opérations de persistance et de rollback sont déléguées à `TeamSelectionDataManager`.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `TeamSelectionController` | Contrôle l'écran de sélection d'équipe avant un combat. Gère la sélection, création, suppression et renommage des équipes, délègue la persistance à `TeamSelectionDataManager` et navigue via `ApplicationController`. | `TeamSelectionDataManager`, `ApplicationController`, `TeamManagement` |
| `TeamSelectionDataManager` | Gère les opérations de persistance des équipes et les mécanismes de rollback en cas d'échec. Package-private. | `ITeamRepository`, `TeamManagement` |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Contrôleur** (sous-contexte menu). Il orchestre les interactions entre la vue et les repositories sans contenir de logique métier propre.

### Communication avec les autres packages

Le package reçoit les actions du joueur depuis `TeamSelectionView` via l'interface `TeamSelectionView.Listener` implémentée par `TeamSelectionController`.
Il lit et modifie les données des équipes via `ITeamRepository` (implémenté par `TeamRepository`) et `TeamManagement`.
Il navigue via `ApplicationController`.

### Données manipulées

- `Team`
- `GameMode`
- `GameRepository`

## 4. Analyse MVC

Les contrôleurs ne dépendent pas de JavaFX directement.
Les accès aux données sont délégués aux repositories via `ITeamRepository`.
La vue appelle ce package uniquement via l'interface `TeamSelectionView.Listener`.

`TeamSelectionController` reste responsable des interactions avec la vue tandis que `TeamSelectionDataManager` centralise la sauvegarde et les mécanismes de rollback.

## 5. Audit de qualité

### Refactorings effectués

`TeamSelectionController` délègue les opérations de persistance :

```
TeamSelectionController (coordination + navigation)
    │
    └── TeamSelectionDataManager   (persistance + rollback)
```

## 6. Points de vigilance restants

Aucun point de vigilance identifié.
