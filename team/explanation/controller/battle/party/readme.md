# Package : controller/battle/party

## 1. Responsabilité du package

Ce package gère l'écran de changement de Bugemon accessible pendant un combat.
Il valide que le Bugemon ciblé est en état de combattre et applique le changement.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `PartySelectionController` | Contrôle l'écran de sélection de Bugemon : filtre les Bugemons KO et applique le changement via `BattleController`. | `BattleController`, `ApplicationController` |

## 3. Position dans l'architecture

### Couche

Contrôleur — aucune logique métier, délègue à `BattleController`.

### Communication avec les autres packages

Reçoit les actions depuis `PartySelectionView` via son interface `Listener`.
Délègue le changement de Bugemon à `BattleController.onBugemonSelected()`.
Navigue via `ApplicationController`.

## 4. Analyse MVC

Pas de dépendance JavaFX directe. La validation (Bugemon vivant ou non) est faite via `BattleSystem`.
