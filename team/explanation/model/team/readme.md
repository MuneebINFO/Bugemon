# Package : model/team

## 1. Responsabilité du package

Ce package est responsable de la gestion d'une équipe (Team) : liste de Bugemons, contraintes de taille, et inventaire d'objets utilisables en combat.
Il intervient quand on crée/modifie une équipe (team-management) et pendant les combats (heal/reset, lecture du lead sprite, suivi des bugemons utilisés).
Il ne doit pas gérer l'affichage JavaFX, ni la persistance directement (c'est le rôle des repositories / infrastructure).

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `Team` | Modèle d'une équipe (nom, membres, inventaire, état battle-only). | `Bugemon`, `Inventory`, `Item` |

## 3. Position dans l’architecture

### Couche

Ce package appartient à la couche Modèle. Il porte l'état d'une équipe et des opérations métier simples.

### Communication avec les autres packages

Le package `ulb.model.team` est consommé par :

- les contrôleurs/écrans de gestion d'équipe pour ajouter/retirer des Bugemons, renommer l'équipe, lire la taille, etc.
- la partie combat pour :
  - trouver un Bugemon encore "healthy" (`getHealthyBugemon`)
  - soigner l'équipe (`restoreAllHp`)
  - reset l'état temporaire de combat (`resetBattleState`)
  - gérer l'inventaire (`fillInventory`, `removeObjectFromInventory`, etc.)
- certains modes de jeu (NO tower, free battle, etc.) réutilisent `Team` pour représenter équipe joueur et ennemis.

### Données manipulées

Les principaux objets manipulés sont :

- `Bugemon` (membres de l'équipe)
- `Inventory` / `Item` (objets de l'équipe)
- `String` (nom de l'équipe)

## 4. Analyse MVC

La séparation MVC est respectée.

## 5. Audit de qualité

### Méthodes dépassant 15 lignes

| Classe | Méthode | Justification |
| --- | --- | --- |
| - | - | - |

Si aucune méthode ne dépasse 15 lignes :

Aucune méthode ne dépasse la limite recommandée de 15 lignes.

### Refactorings principaux effectués

1. Les membres sont exposés via `List.copyOf(...)` pour éviter la mutation externe.
2. `Team` garde des invariants simples : taille max (6) + pas de doublons (vérifié dans `add`).
3Suppression du constructeur Team() : inutile

## 6. Résumé pour un nouveau développeur

Pour comprendre ce package, lis `Team` : tu y trouveras les invariants (max 6, pas de doublons), l'inventaire de l'équipe, et les helpers utilisés en combat (`getHealthyBugemon`, `restoreAllHp`, `resetBattleState`). Si tu modifies les règles d'ajout/suppression de Bugemons, vérifie aussi l'impact sur l'inventaire et sur `usedBugemons`.
