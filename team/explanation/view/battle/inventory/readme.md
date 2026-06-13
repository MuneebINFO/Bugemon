# Package : view/battle/inventory

## 1. Responsabilité du package

Ce package gère l'écran de sélection d'objet affiché pendant le combat, lorsque le joueur choisit d'utiliser un consommable.
Il affiche la liste des objets disponibles dans l'inventaire et notifie le contrôleur lors de la sélection.
Il ne contient aucune logique métier, tout est délégué au contrôleur via l'interface `Listener`.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `InventorySelectionView` | Point d'entrée FXML unique. Affiche la liste des objets et notifie le listener lors de la sélection ou du retour. | `Listener`, `Item` |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Vue** (sous-contexte combat). Il ne contient aucune logique métier ni d'accès aux données.

### Communication avec les autres packages

La vue reçoit ses données via des appels directs depuis `InventorySelectionController`.
Elle renvoie les actions du joueur (sélection d'un objet, retour) via l'interface `Listener` imbriquée dans `InventorySelectionView`.

### Données manipulées

- `Item` (type, nom, description, quantité)

## 4. Analyse MVC

Le package respecte le pattern Listener, aucune vue ne prend de décision métier.