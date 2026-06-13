# Package : ulb.model.inventory

## 1. Responsabilité du package

Ce package est responsable de la modélisation des objets consommables et de l’inventaire d’une équipe pendant un combat.
Il intervient lorsque le jeu doit ajouter, retirer, lister ou compter des objets utilisables.
Il ne doit pas gérer la persistance SQL ni le rendu graphique de l’inventaire.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `Inventory` | Gère le stock courant d’objets (ajout, retrait, quantité, vidage). | Utilise `Item`, `Map`, et les données initiales via `GameRepository`. |
| `Item` | Représente un objet consommable immutable avec effet de combat associé. | Utilise `Effect` et interagit avec `Bugemon` lors de l’application d’effet. |

## 3. Position dans l’architecture

### Couche

Ce package appartient principalement à la couche Modèle. Il contient des objets métier manipulés en combat.

### Communication avec les autres packages

Le contrôleur de combat initialise l’inventaire à partir des données de départ du repository.
Les services/contrôleurs de combat lisent et modifient `Inventory` pendant les tours.
`Item` délègue la description d’effet au module d’effets du domaine.

### Données manipulées

Les principaux objets manipulés sont :

- `Item`
- `Map<Item, Integer>`
- `Effect`
- `Bugemon`

## 4. Analyse MVC

Le package est bien séparé de la vue : aucun lien direct avec JavaFX.
La logique est concentrée sur l’état métier (stock et effets), ce qui respecte MVC.
Une amélioration possible serait d’uniformiser les validations d’entrée (`null`) via utilitaire ou contrat commun.

## 5. Audit de qualité

### Méthodes dépassant 15 lignes

Aucune méthode ne dépasse la limite recommandée de 15 lignes.

### Refactorings principaux effectués

1. Utilisation d’une structure interne simple (`HashMap<Item, Integer>`) avec invariants clairs.
2. Encapsulation des mutations via `addItem`/`removeItem` plutôt qu’exposition directe de la map.
3. Modélisation des objets en `record` (`Item`) pour garantir l’immutabilité des définitions d’objets.

## 6. Points de vigilance restants

- La méthode `addAll` peut devenir coûteuse si des quantités très élevées sont injectées (boucle unitaire).
- Le nom de la méthode `getItemsName` est ambigu (elle retourne des objets, pas des noms).

## 7. Résumé pour un nouveau développeur

Lis d’abord `Inventory` pour comprendre la gestion du stock et les invariants (quantité positive, suppression à zéro). Puis regarde `Item` pour voir comment un objet encapsule son effet. Ce package représente l’état et les objets du sac, indépendamment de l’affichage.
