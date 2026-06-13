# Package : special

## 1. Responsabilité du package

Ce package est responsable de l'implémentation d'une mécanique de boost pour les bugemons d'un certain type.
Il intervient pendant le combat quand on veut afficher / appliquer une Domain Expansion d'un Bugemon.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `DomainExpansion` | Décrit une Domain Expansion (id, nom, description, sprite de fond, élément boosté, coût, bonus). | `Element`, `DomainBonus` |
| `DomainBonus` | DTO immuable qui représente un bonus (stat -> modifier) accordé par la Domain Expansion. | `Stat` |

Note : je m'abstiens d'inclure `DomainChargeStat` car il n'était pas utilisé.

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche Modèle. Il contient surtout des records/DTO et une logique simple (ex: multiplicateur de dégâts selon l'élément).

### Communication avec les autres packages

Le package ne parle pas directement aux contrôleurs. En pratique :

- Le mode combat (contrôleur/service) lit un `DomainExpansion` et applique ses effets (bonus, multiplicateur, coût).
- La vue peut afficher `name`, `description`, `backgroundSpritePath` et un "progress" de charge (mais la logique d'affichage reste hors du modèle).

Actuellement, certaines méthodes liées à la charge sont mises en commentaire dans `DomainExpansion` (`getChargeState` et `getProgress`) et le record `DomainChargeState` est lui aussi commenté.

### Données manipulées

Les principaux objets manipulés sont :

- `DomainExpansion`
- `DomainBonus`
- `Element`
- `Stat`

## 4. Analyse MVC

La séparation MVC est respectée :

- Pas de JavaFX ici.
- `DomainExpansion` expose des données/DTO et des méthodes simples (`getDamageMultiplier`, `getBoostedElementDisplayName`).

## 5. Audit de qualité

### Méthodes dépassant 15 lignes

| Classe | Méthode | Justification |
| --- | --- | --- |
| - | - | - |

Si aucune méthode ne dépasse 15 lignes :

Aucune méthode ne dépasse la limite recommandée de 15 lignes.

### Refactorings principaux effectués

1. Suppression de `DomainChargeStat` (besoin d'autorisation).
2. Désactivation temporaire de la partie "charge state" : record `DomainChargeState` commenté + méthodes `getChargeState` / `getProgress` commentées dans `DomainExpansion`.
3. `DomainExpansion` défensif sur `bonuses` (`null` -> `List.of()` et copie immuable) pour éviter les effets de bord.

## 6. Points de vigilance restants

- Décider si on garde la partie charge (et donc si on décommente `DomainChargeState` + méthodes associées) ou si on la supprime complètement.

## 7. Résumé pour un nouveau développeur

Pour comprendre ce package, commence par `DomainExpansion` : c'est la classe centrale (data + petits helpers comme `getDamageMultiplier`). Ensuite regarde `DomainBonus` pour voir comment les bonus de stats sont représentés. La partie "charge" est en pause pour l'instant (fichiers/méthodes commentés).