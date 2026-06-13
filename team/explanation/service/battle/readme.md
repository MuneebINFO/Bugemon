# Package : `ulb.service.battle`

## 1. Responsabilité du package

Ce package gère toute la logique métier d'un combat au tour par tour entre l'équipe du joueur et une équipe ennemie. Il applique les règles de dégâts, de type, de domaine, d'IA ennemie et de récompenses post-combat. Il ne gère pas l'affichage JavaFX ni les transitions d'écran, qui appartiennent respectivement à `view/battle` et `controller`.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `BattleSystem` | API publique du sous-système : orchestre l'initialisation, l'exécution des tours et la fin du combat. | Délègue à `BattleTurnExecutor`, `BattleOutcomeHandler`, `BattleDomainState`. |
| `BattleTurnExecutor` | Exécute chaque tour : action joueur (skill, item, domaine), réponse IA, gestion des KO et des messages. | Utilise `TurnResolver`, `EnemyBattleAi`, `BattleDomainState`. |
| `BattleDomainState` | État mutable du domaine pour une session : domaine actif, lanceur, jauges spéciales des deux côtés. | Aucune dépendance métier externe — pur état. |
| `BattleOutcomeHandler` | Séquence post-victoire : distribution d'XP, pagination des level-ups, persistance d'équipe, notification de fin. | Utilise `IGameRepository` pour la sauvegarde. |
| `TurnResolver` | Utilitaire sans état : résout un seul mouvement (dégâts, effets, messages) et retourne un résultat. | Utilise `DamageCalculator`. |
| `DamageCalculator` | Calcule et applique les dégâts d'une attaque selon la formule officielle. | Utilise `TypeChart` et les statistiques de `Bugemon`. |
| `TypeChart` | Table d'efficacité des types (6×6). | Utilise `Element`. |
| `EnemyBattleAi` | Décide si l'ennemi utilise un domaine ou choisit une compétence aléatoire. | Utilise `Bugemon` et `Skill`. |
| `MoveResult` | Record immuable : liste de messages + indicateur de KO d'une action. | — |
| `DamageDetails` | Record immuable : dégâts, critique, efficacité de type, indicateur de raté. | — |
| `PlannedMove` | Record immuable : source, cible et compétence planifiées pour un tour. | — |

## 3. Position dans l'architecture

### Couche

Service — contient la logique métier du combat. Ne dépend pas de JavaFX.

### Communication avec les autres packages

Le package reçoit les actions du joueur depuis `BattleController` via des appels directs à `BattleSystem`. Il lit les données statiques (Bugemons, compétences, domaines) via `IGameRepository`. Il notifie les contrôleurs des événements via trois interfaces listener : `MessageListener` (messages de tour), `LevelUpListener` (level-up après victoire), `BattleEndListener` (fin du combat). `BattleOutcomeHandler` persiste l'équipe en fin de combat.

### Données manipulées

- `Bugemon`, `Skill`, `Effect`
- `Team`, `BattleState`
- `DomainExpansion`, `DomainBonus`
- `Item`
- `BattleMessage`, `BattleEndEvent`, `LevelUpEvent`

## 4. Analyse MVC

Le package ne contient aucune classe JavaFX. Toute communication vers la vue passe par les interfaces listener injectées depuis le contrôleur. La logique de calcul est isolée dans `DamageCalculator` et `TurnResolver`. `BattleSystem` est le seul point d'entrée public ; les autres classes sont package-private ou internes.

## 5. Résumé pour lecteur

Commencer par `BattleSystem` pour comprendre l'API publique et le cycle de vie d'un combat. Ensuite, `BattleTurnExecutor` explique comment chaque tour se déroule côté joueur et côté ennemi. `DamageCalculator` documente la formule exacte de dégâts, et `TypeChart` contient la table des types. `BattleOutcomeHandler` gère tout ce qui se passe après la victoire. Les records (`MoveResult`, `DamageDetails`, `PlannedMove`) sont de simples conteneurs de données sans logique.
