# Package : view/menu/teamSelection

## 1. Responsabilité du package

Ce package gère l'écran de sélection d'équipe affiché avant le lancement d'une partie.
Le joueur peut créer, renommer et supprimer des équipes via des interactions inline, sélectionner l'équipe avec laquelle jouer, puis accéder à l'éditeur d'équipe ou lancer la partie.
Il ne contient aucune logique métier, tout est délégué au contrôleur via l'interface `Listener`.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `TeamSelectionView` | Point d'entrée FXML. Orchestre les trois helpers et expose les méthodes publiques utilisées par le contrôleur. | `Listener`, `Status`, `TeamRowNodes` |
| `TeamRowFactory` | Construit les HBox de chaque ligne d'équipe (champ nom, bouton renommer, bouton supprimer) et le bouton "+" d'ajout. | `TeamSelectionView.TeamRowNodes`, `TeamSelectionView.TEAM_ROW_STYLE` |
| `TeamInlineEditHandler` | Gère les états d'édition inline : remplacement du bouton "+" par un champ de saisie lors de la création, et passage en mode renommage du champ existant. | `TeamSelectionView.Listener` |
| `TeamSelectionKeyNav` | Navigation clavier complète : flèches entre lignes, colonnes et boutons d'action du bas. | `TeamSelectionView.TeamRowNodes`, `TeamSelectionView.TEAM_COLUMN_*` |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Vue**. Il ne contient aucune logique métier ni d'accès aux données.

### Communication avec les autres packages

La vue reçoit ses données via des appels directs depuis `TeamSelectionController`.
Elle renvoie les actions du joueur (sélection, création, renommage, suppression, lancement) via l'interface `Listener` imbriquée dans `TeamSelectionView`.

### Données manipulées

- `Team` (nom, liste des membres)

## 4. Analyse MVC

Le package respecte le pattern Listener, aucune vue ne prend de décision métier.
`TeamSelectionView` définit un record `TeamRowNodes` (ligne, bouton renommer, bouton supprimer) partagé avec ses helpers : c'est de l'état UI pur, sans impact sur le modèle.
Les helpers communiquent avec `TeamSelectionView` uniquement via des callbacks injectés au constructeur (`Supplier`, `IntConsumer`, interfaces fonctionnelles), sans référence directe à la vue.

