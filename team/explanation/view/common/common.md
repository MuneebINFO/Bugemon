# Package : ulb.view.common

## 1. Responsabilité du package

Ce package fournit des utilitaires réutilisables pour la couche Vue. Il centralise les comportements généraux de l'interface graphique : mise en évidence des boutons, gestion du défilement, styles de sélection, chargement de sprites et affichage d'erreurs de navigation.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `FocusHighlight` | Ajoute un contour de focus doré autour du bouton selectionné. | |
| `NavigationFailureView` | Affiche une alerte pour signaler un échec de navigation vers une fenêtre. | |
| `ScrollUtils` | Assure qu'un node reste visible et centrée dans un `ScrollPane`. ||
| `SelectionStyle` | Représente un triplet de classes CSS pour un élément de liste pouvant être sélectionné ou mis en évidence. ||
| `SelectionStyleSupport` | Permet d'appliquer des classes de style CSS mutuellement exclusives à des éléments de type liste en fonction de leur sélection et de leur état de focus.| |
| `SpriteLoader` | Charge des images de sprites `Bugemon` depuis les ressources avec cache et fallback. | Dépend de `Configuration` et `Element`|

## 3. Position dans l’architecture

### Couche

Ce package appartient à la couche Vue. Il contient des composants qui facilitent la construction et le rendu des écrans. Des composants en communs pour les différents fichiers de la view.

### Communication avec les autres packages

- Il est utilisé par les vues et les chargeurs d'écrans pour appliquer des styles et des comportements communs.

### Données manipulées

Les principaux objets manipulés sont :

- Différents outils JavaFx
- `SelectionStyle`
- `ulb.model.domain.Element`
- Chemins de ressources de sprites

## 4. Analyse MVC

Le package respecte la séparation MVC en restant dans la Vue. Ses classes sont des utilitaires de présentation et d'affichage.

## 5. Audit de qualité

### Méthodes dépassant 15 lignes

| Classe | Méthode | Justification |
| --- | --- | --- |
| `FocusHighlight` | `apply(Button)` | Gestion d'événements de souris et de focus, plus stockage temporaire de style. |
| `SpriteLoader` | `tryLoadSprite(String, boolean)` | Logique de fallback multi-étapes pour le chargement de ressources. |

### Refactorings principaux effectués

1. `FocusHighlight` pour normaliser le style de focus sur tous les boutons.
2. Centralisation du comportement de sélection/focus dans `SelectionStyle` et `SelectionStyleSupport` pour éviter des styles dispersés.
3. Mise en place d'une stratégie de fallback et de cache dans `SpriteLoader` pour rendre le chargement des images robuste.
4. Isolation du feedback de navigation défaillante dans `NavigationFailureView`.

## 6. Points de vigilance restants

- Un point d'amélioration possible est d'éviter de mélanger la configuration de ressources (`SpriteLoader`) avec logique de chargement d'images.

## 7. Résumé pour un nouveau développeur

Pour comprendre ce package, commence par `FocusHighlight` et `SelectionStyleSupport` qui gèrent l'interaction visuelle des éléments de la vue. Ensuite, regarde `ScrollUtils` pour le comportement de défilement et `SpriteLoader` pour la logique de chargement d'images. `NavigationFailureView` encapsule l'affichage d'une erreur de navigation JavaFX.