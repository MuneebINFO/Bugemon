# Package : `ulb.view.battle.towerMode`

## 1. Responsabilité du package

Ce package est responsable de l'affichage JavaFX de la NO Tower (progression du run, rooms, état courant, boutons d'action, liste des Bugemons débloqués) ainsi que des écrans liés à la progression des Bugemons (level-up, récompenses de compétences).

Il intervient lorsque le joueur est dans l'écran de la tour, lance ou quitte un combat, ou consulte les bonus et récompenses obtenus.

Il ne gère pas les règles métier de progression du run : la génération des bonus et l'application des récompenses restent dans les services et contrôleurs.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `NOView` | Orchestre l'écran NO Tower : états affichés, événements clavier/boutons, callbacks vers le contrôleur. | JavaFX (`FXML`, `Button`, `Label`, `FlowPane`), `Room`, `NOProgressionResult`, `SoundController`. |
| `NORoomCardFactory` | Construit les cartes visuelles des rooms/boss (sprite, labels, style). | JavaFX (`VBox`, `StackPane`, `ImageView`), `Room`, `SpriteLoader`, `Configuration`. |
| `LevelupView` | Affiche l'écran de choix de bonus lors d'un level-up. Affiche les bonus, la preview des statistiques et transmet les actions au listener. | Utilise `LevelupDisplayData`, `BonusDisplayData`, `SpriteLoader`, `SoundController`. |
| `RewardsView` | Affiche les compétences débloquées sous forme de cartes. Transmet l'action retour au listener. | Utilise `LevelRewardDisplay`. |
| `BonusDisplayData` | Record : représente un bonus sous forme adaptée à l'affichage. Contient les valeurs numériques et le texte affiché. | Aucune dépendance métier directe. |
| `LevelupDisplayData` | Record : contient les données prêtes à afficher pour l'écran de level-up. | Utilise `Element` et `BonusDisplayData`. |
| `LevelRewardDisplay` | Record : contient les informations affichées pour une récompense de compétence et convertit les effets en texte lisible. | Utilise `Skill` et `Effect`. |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche **Vue**. Il affiche les informations de progression et de la tour, et transmet les actions utilisateur aux contrôleurs via des listeners.

### Communication avec les autres packages

Le package reçoit les données de progression depuis la couche de coordination (contrôleur/service) via les méthodes publiques de `NOView`, `LevelupView` et `RewardsView`.

- Il lit les objets `Room`/`NOProgressionResult` pour produire un rendu UI de la tour.
- Il reçoit des données déjà préparées (`LevelupDisplayData`, `BonusDisplayData`, `LevelRewardDisplay`) pour les écrans de progression.
- Il remonte les intentions utilisateur via `NOView.Listener`, `LevelupView.Listener` et `RewardsView.Listener`.
- Il ne décide pas quelle récompense appliquer : il transmet seulement les choix au contrôleur.

### Données manipulées

Les principaux objets manipulés sont :

- `Room`, `Bugemon`, `NOProgressionResult`, `NOBattleOutcome`
- `LevelupDisplayData`, `BonusDisplayData`, `LevelRewardDisplay`
- `Element`, `Skill`, `Effect`
- Composants JavaFX (`Button`, `Label`, `VBox`, `FlowPane`, `ImageView`)

## 4. Analyse MVC

La séparation MVC est respectée : le package reste purement orienté présentation.

- `NOView` coordonne l'interface de la tour et `NORoomCardFactory` encapsule la construction visuelle des cartes.
- `LevelupView` ne reçoit pas directement de `Bugemon`, ce qui évite de mélanger vue et modèle.
- Les actions utilisateur sont envoyées au contrôleur via des interfaces `Listener`.
- Les données d'affichage sont préparées avant d'arriver dans la vue.

Aucune logique métier de progression n'est implémentée ici.