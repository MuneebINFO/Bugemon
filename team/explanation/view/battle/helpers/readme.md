# Package : `ulb.view.battle.helper`

## 1. Responsabilité du package

Ce package regroupe les classes d'aide internes à `BattleView`, chacune encapsulant une responsabilité visuelle précise de l'écran de combat. Ces classes sont instanciées et coordonnées directement dans `BattleView.initialize()` ; elles ne contiennent aucune logique métier de combat.

## 2. Inventaire des classes

| Classe | Rôle principal |
| --- | --- |
| `BackgroundAnimator` | Anime les transitions de fond (overlay sombre + flash blanc) lors d'un changement de fond de domaine. |
| `BattleBackgroundManager` | Gère les fonds de combat (transition fond normal / fond de domaine) : application immédiate ou avec animation selon le contexte. |
| `BattleButtonManager` | Gère les deux panneaux de boutons mutuellement exclusifs (menu principal / sous-menu attaques) et le bouton spécial Domain. |
| `BattleCardRenderer` | Rendu des cartes de combat : mise à jour des labels nom/élément/PV, animation des barres de PV et XP, chargement des sprites de Bugemon. |
| `BattleLayoutManager` | Positionne les sprites et panneaux d'info à leurs ratios de référence lors des redimensionnements de la fenêtre. |
| `BattleMessageEffects` | Effets de messages : animations élémentaires, sons d'attaque physique/magique, sons passifs (soin, mort, switch, boost). |
| `BattleUiSupport` | Support UI : gestion du panneau spécial (barre de progression, label, bouton Domain) et formatage du message d'introduction. |
| `DialogueManager` | File de messages typés révélés caractère par caractère. Pressing espace complète le message en cours ou passe au suivant. |
| `EvolutionHandler` | Orchestre la séquence d'évolution entre deux combats : déclenchement conditionnel, affichage du sprite évolué, gestion des callbacks. |
| `EvolutionPlayer` | Joue l'animation visuelle et sonore d'une évolution : fondu au noir puis lecture de la vidéo d'évolution dans la zone du sprite. |
| `SpriteAnimator` | Anime les sprites : flottement inactif en boucle, animation d'attaque physique ou magique, tremblement à l'impact avec flash de couleur. |

## 3. Position dans l'architecture

### Couche

Vue — décomposition visuelle de `BattleView`. Aucune règle métier.

### Communication avec les autres packages

Les classes de ce package sont utilisées exclusivement par `BattleView` (package `ulb.view.battle`). Elles n'exposent pas d'interface `Listener` propre : toutes les actions utilisateur remontent via `BattleView.Listener`.

`SoundController` est appelé directement depuis `BattleButtonManager`, `BattleMessageEffects` et `EvolutionPlayer` pour les effets sonores. Les records du sous-package `state/` (`BattleUiState`, `ColouredMessage`, etc.) leur sont transmis par `BattleView`.

### Données manipulées

- `BattleUiState`, `BattleUiState.BugemonCardState` (snapshot combat)
- `ColouredMessage` (dialogue + métadonnées de rendu)
- `SpecialUiState`, `BattleIntroUiState`, `BattleSkillsState`
- `Element` (pour les couleurs de compétences et les animations élémentaires)
- Composants JavaFX (`ImageView`, `Button`, `Label`, `ProgressBar`, `AnchorPane`)

## 4. Analyse MVC

Ces classes sont des décompositions purement visuelles de `BattleView` : elles n'ont pas de contrôleur associé. Leur rôle est d'alléger `BattleView` en encapsulant chaque responsabilité d'affichage dans une classe dédiée. Aucune décision métier n'est prise ici ; les données arrivent déjà préparées depuis `BattleController` via `BattleView`.
