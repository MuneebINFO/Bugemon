# Package : `ulb.controller`

## 1. Responsabilité du package

Ce package coordonne la navigation globale de l'application, le cycle de vie de la session utilisateur et les transitions entre les modes de jeu. Il fait le lien entre la couche JavaFX (chargement FXML, transitions de scènes) et les services métier. Il ne contient pas de logique de combat ni de règles métier — ces responsabilités appartiennent aux sous-packages `battle`, `menu` et au package `service`.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `ApplicationController` | Racine de toute la navigation : gère les transitions de mode de jeu, la session utilisateur et la coordination entre contrôleurs. | Utilise `ScreenManager`, `BattleController`, `SessionManager`, `LoginService`, `GameRepository`. |
| `ScreenManager` | Traduit les états de navigation (`MenuState`) en transitions de scènes JavaFX. Gère les raccourcis clavier globaux. | Utilise `ViewLoader`, `ControllerFactory`, `BattleController`. |
| `ControllerFactory` | Instancie et câble chaque contrôleur de fonctionnalité à sa vue FXML. | Utilise `ApplicationController`, `BattleController` et toutes les vues de menu. |
| `ViewLoader` | Charge les fichiers FXML et gère les transitions de scènes sur le `Stage`. | `FXMLLoader` JavaFX. |
| `SoundController` | Singleton qui centralise la lecture de tous les sons UI et combat. | `JLayerSoundPlayer`, `LoopingSoundPlayer`. |

## 3. Position dans l'architecture

### Couche

Contrôleur — point de coordination entre la vue, les services et la navigation. Fait partie de la couche intermédiaire MVC.

### Communication avec les autres packages

`ApplicationController` reçoit les demandes de navigation depuis les contrôleurs enfants (`controller/menu`, `controller/battle`). Il délègue les transitions d'écran à `ScreenManager` et le câblage des vues à `ControllerFactory`. `ViewLoader` charge les FXML depuis les ressources. `SoundController` est appelé par les vues directement via `getInstance()`.

Les services utilisés : `LoginService`, `Leaderboard`, `BattleSystem` (via `BattleController`), `GameRepository`.

### Données manipulées

- `Stage` JavaFX
- `Team`, `User`, `GameMode`
- `BattleIntroUiState` (pour initialiser la vue de combat)
- `List<Bugemon>` (Bugemons débloqués en post-combat)

## 4. Analyse MVC

`ApplicationController` respecte le rôle de contrôleur : il délègue l'affichage aux vues via `ScreenManager` et la logique métier aux services. `ControllerFactory` centralise le câblage au lieu de le disperser. `ViewLoader` isole toute la mécanique FXML. `SoundController` est un singleton technique qui pourrait bénéficier d'une injection de dépendances pour faciliter les tests.

## 5. Résumé pour lecteur

Commencer par `ApplicationController` pour comprendre quels services sont instanciés et comment la navigation est organisée. `ScreenManager` explique comment chaque `MenuState` correspond à une scène FXML. `ControllerFactory` montre comment chaque vue est câblée à son contrôleur. `ViewLoader` est un utilitaire interne — il n'est pas nécessaire de le modifier sauf pour ajouter une nouvelle scène.
