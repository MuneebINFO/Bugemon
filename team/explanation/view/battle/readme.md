# Package : `ulb.view.battle`

## 1. Responsabilité du package

Ce package gère l'affichage JavaFX de l'écran de combat et de ses écrans associés (fin de combat, évolution, animations). Il reçoit des données prêtes à l'emploi depuis le contrôleur et les traduit en composants visuels et sonores. Il ne contient aucune règle métier de combat.

Le sous-package `helpers/` regroupe les classes d'aide internes à `BattleView`, chacune encapsulant une responsabilité visuelle précise.

Le sous-package `state/` définit les records immuables qui transportent l'état du combat de la couche service vers la couche vue.

Le fichier de styles associé est `battle.css`.

## 2. Inventaire des classes

### Fichiers racine (`ulb.view.battle`)

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `BattleView` | Vue principale du combat : affiche les sprites, les barres de vie, les boutons et les dialogues. | Délègue à `DialogueManager`, `BattleLayoutManager`, `BattleButtonManager`, `SpriteAnimator`, `ElementAnimationPlayer` (tous dans `helpers/`). |
| `EndBattleView` | Affiche l'écran de fin de combat (victoire ou défaite). | — |

### Sous-package `helpers/`

| Classe | Rôle principal |
| --- | --- |
| `BackgroundAnimator` | Anime les transitions de fond (overlay sombre + flash blanc) lors d'un changement de fond de domaine. |
| `BattleBackgroundManager` | Gère les fonds de combat : application immédiate ou avec transition domaine selon le contexte. |
| `BattleButtonManager` | Gère les deux panneaux de boutons mutuellement exclusifs (menu principal / sous-menu attaques) et le bouton spécial. |
| `BattleCardRenderer` | Met à jour les cartes de combat (labels nom/élément/PV, barres de PV et XP, sprites des Bugemon). |
| `BattleLayoutManager` | Positionne les sprites et panneaux d'info à leurs ratios de référence lors des redimensionnements. |
| `BattleMessageEffects` | Joue les effets de messages (animations élémentaires, sons d'attaque, d'impact et passifs). |
| `BattleUiSupport` | Gère le panneau spécial (barre, label, bouton Domain) et formate le message d'introduction. |
| `DialogueManager` | File de messages typés révélés caractère par caractère. Avance à chaque appui sur espace. |
| `EvolutionHandler` | Orchestre la séquence d'évolution d'un Bugemon (déclenchement, sprite évoluée, callbacks). |
| `EvolutionPlayer` | Joue l'animation visuelle et sonore d'une évolution (vidéo dans la zone sprite). |
| `SpriteAnimator` | Anime les sprites (flottement inactif, attaque physique/magique, tremblement à l'impact). |

### Sous-package `state/`

| Classe | Rôle principal |
| --- | --- |
| `BattleUiState` | Snapshot immuable de l'état du combat (carte joueur, carte ennemi, fond, état spécial). |
| `BattleIntroUiState` | Contexte nécessaire pour le dialogue d'introduction (type de rencontre, salle boss, nom de salle). |
| `BattleSkillsState` | Noms des trois slots de compétences affichés sur le panneau d'action. |
| `SpecialUiState` | État du panneau de déplacement spécial (visible, prêt, progression de jauge). |
| `ColouredMessage` | Ligne de dialogue avec métadonnées de rendu : couleur, animations, sons associés. |

## 3. Position dans l'architecture

### Couche

Vue/affichage JavaFX pur. Aucune règle métier.

### Communication avec les autres packages

`BattleView` expose une interface `Listener` que `BattleController` implémente pour recevoir les actions utilisateur (attaque, item, domaine, abandon). Le contrôleur pousse les données vers la vue via des méthodes de mise à jour (`refreshBattle`, `updateMessage`, etc.). `SoundController` est appelé directement depuis `BattleButtonManager` et `EvolutionPlayer` pour les effets sonores. Les records du sous-package `state/` arrivent depuis `BattleController` et ne transitent jamais vers le service.

### Données manipulées

- `ColouredMessage` (dialogue + métadonnées)
- `BattleUiState` (snapshot combat)
- `BattleIntroUiState`, `BattleSkillsState`, `SpecialUiState`
- `Element` (pour les animations élémentaires)

## 4. Analyse MVC

Le package ne contient aucune logique métier de combat. `BattleView` ne connaît pas `Bugemon` ou `Skill` directement : il reçoit uniquement des records de présentation (`BattleUiState`, `ColouredMessage`). Les classes du sous-package `helpers/` sont des décompositions purement visuelles de `BattleView` et n'ont pas de contrôleur associé. Le seul couplage discutable est l'appel direct à `SoundController.getInstance()` depuis certaines vues, qui pourrait être injecté.

## 5. Résumé pour lecteur

Commencer par `BattleView`, qui est le point d'entrée FXML de l'écran de combat. Comprendre comment `DialogueManager` gère la file de messages, puis comment `BattleLayoutManager` et `BattleButtonManager` découplent le positionnement et les boutons. Les classes du sous-package `helpers/` encapsulent chacune une responsabilité visuelle précise — elles sont instanciées directement dans `BattleView.initialize()`. Les records du sous-package `state/` sont de simples conteneurs de données sans logique : ils arrivent du contrôleur et sont passés directement aux méthodes d'affichage.