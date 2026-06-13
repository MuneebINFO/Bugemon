# Package : controller/battle/inventory

## 1. Responsabilité du package

Ce package gère l'écran de sélection d'objet accessible pendant un combat.
Il reçoit le choix du joueur et délègue l'utilisation de l'objet à `BattleController`.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `InventorySelectionController` | Affiche les objets disponibles, valide le choix et déclenche l'utilisation via `BattleController`. | `BattleSystem`, `BattleController` |

## 3. Position dans l'architecture

### Couche

Contrôleur — aucune logique métier, délègue à `BattleSystem` via `BattleController`.

### Communication avec les autres packages

Reçoit les actions depuis `InventorySelectionView` via son interface `Listener`.
Délègue l'exécution du tour à `BattleController.processItemTurn()`.
Navigue via `ApplicationController`.

## 4. Analyse MVC

Pas de dépendance JavaFX directe. Toute logique d'utilisation d'objet reste dans `BattleSystem`.
