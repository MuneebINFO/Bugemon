# Package : controller/menu/teamEdition

## 1. Responsabilité du package

Ce package orchestre l'écran "team builder" : création et édition d'équipes, ajout et retrait de Bugemon, équipement des compétences.
Il reçoit les actions de l'utilisateur depuis `TeamEditionView`, délègue les traitements spécialisés à des helpers package-private, et navigue via `ApplicationController`.
Il ne contient aucune logique métier directe — les règles d'équipe sont dans `service/team` et les accès aux données dans les repositories.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `TeamEditionController` | Orchestre le "team builder" : création, édition, ajout/retrait de Bugemon, gestion de l'état (équipe sélectionnée, Bugemon courant). Délègue les sous-responsabilités à `TeamDataLoader`, `TeamSlotRefresher` et `TeamSkillManager`. | `BugemonPreviewBuilder`, `GameRepository`, `TeamRepository`, `TeamManagement` |
| `BugemonPreviewBuilder` | Construit les objets de présentation pour les Bugemon. Centralise la logique d'accessibilité (starter ou débloqué selon le `GameMode`). | `GameRepository`, `GameMode` |
| `TeamDataLoader` | Gère le chargement et la sauvegarde des équipes. Isole tout le code de persistance et de rapport d'erreur. Package-private. | `ITeamRepository`, `GameRepository`, `TeamManagement` |
| `TeamSlotRefresher` | Traduit l'état de sélection du contrôleur en appels sur la vue : refresh des slots, highlights, preview. Ne détient aucun état mutable propre. Package-private. | `TeamEditionView`, `BugemonPreviewBuilder` |
| `TeamSkillManager` | Applique les actions d'équipement/déséquipement de compétences et maintient la vue cohérente avec le résultat. Package-private. | `TeamEditionView`, `BugemonPreviewBuilder` |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Contrôleur** (sous-contexte menu). Il orchestre les interactions entre la vue et les services sans contenir de logique métier propre.

### Communication avec les autres packages

Le package reçoit les actions du joueur depuis `TeamEditionView` via l'interface `TeamEditionView.Listener` implémentée par `TeamEditionController`.
Il lit et modifie les données des équipes via `ITeamRepository` (implémenté par `TeamRepository`) et `TeamManagement`.
Il navigue via `ApplicationController` et construit les données de présentation via `BugemonPreviewBuilder`.

### Données manipulées

- `Team`
- `Bugemon`
- `Skill`
- `GameMode`
- `GameRepository`
- `TeamEditionView.BugemonPreviewData` (DTO de présentation)

## 4. Analyse MVC

Les contrôleurs ne dépendent pas de JavaFX directement.
Les traitements métier et les accès aux données sont délégués aux services, repositories et helpers spécialisés.
La vue appelle ce package uniquement via l'interface `TeamEditionView.Listener`.

`BugemonPreviewBuilder` est partagé entre ce package et `controller/menu/teamSelection` — il est positionné ici car il est majoritairement utilisé dans le contexte d'édition.

## 5. Audit de qualité

### Refactorings effectués

`TeamEditionController` délègue à plusieurs classes package-private à responsabilité unique :

```
TeamEditionController (état + coordination)
    │
    ├── TeamDataLoader      (persistance)
    ├── TeamSlotRefresher   (mise à jour vue)
    └── TeamSkillManager    (équipement compétences)
```

Le contrôleur conserve l'état mutable (`selectedTeam`, `selectedTeamBugemon`, `selectedAvailableBugemon`) et délègue les traitements spécialisés.

## 6. Points de vigilance restants

Aucun point de vigilance identifié.
