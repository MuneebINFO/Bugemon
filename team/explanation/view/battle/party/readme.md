# Package : view/battle/party

## 1. Responsabilité du package

Ce package gère l'écran de sélection de Bugemon affiché pendant le combat, lorsque le joueur ouvre son équipe pour changer de combattant actif.
Il affiche les boutons de l'équipe et un panneau de détail à trois onglets (Stats / Attaques / Spécial) pour le Bugemon survolé ou sélectionné.
Il ne contient aucune logique métier, tout est délégué au contrôleur via l'interface `Listener`.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `PartySelectionView` | Point d'entrée FXML. Construit les boutons de l'équipe, gère la navigation clavier gauche/droite/Échap via un `EventFilter` sur la scène. | `Listener`, `PartyPreviewPanel`, `PartyCardBuilder` |
| `PartyPreviewPanel` | Gère le panneau de détail : sprite, barre de vie, badge d'état, stats et panneau à trois onglets (Stats / Attaques / Spécial). | `PartyCardBuilder`, `DomainExpansion` |
| `PartyCardBuilder` | Fabrique statique sans état : construit le contenu des boutons, les cartes d'attaque, les cartes spéciales, les cartes de transformation et les labels de remplacement. | `Bugemon`, `Skill`, `DomainExpansion` |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Vue** (sous-contexte combat). Il ne contient aucune logique métier ni d'accès aux données.

### Communication avec les autres packages

La vue reçoit ses données via des appels directs depuis `PartySelectionController`.
Elle renvoie les actions du joueur (sélection d'un Bugemon, retour) via l'interface `Listener` imbriquée dans `PartySelectionView`.
Le résolveur de `DomainExpansion` est injecté en tant que `Function<Bugemon, Optional<DomainExpansion>>` pour découpler la vue du modèle.

### Données manipulées

- `Team` (liste des membres)
- `Bugemon` (stats, sprite, compétences, état de santé)
- `DomainExpansion`, `DomainBonus` (capacités spéciales)
- `Skill`, `Effect` (attaques et effets)

## 4. Analyse MVC

Le package respecte le pattern Listener, aucune vue ne prend de décision métier.
`PartyCardBuilder` est une classe utilitaire final avec constructeur privé : toutes ses méthodes sont statiques, aucun état n'est conservé.
Le résolveur de `DomainExpansion` est injecté via `setDomainExpansionResolver()` plutôt que tiré directement depuis le modèle, le découplage est respecté.
