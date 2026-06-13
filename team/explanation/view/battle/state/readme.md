# Package : `ulb.view.battle.state`

## 1. Responsabilité du package

Ce package définit les objets de transfert immuables qui transportent l'état du combat depuis le contrôleur (`BattleController`) vers la vue (`GameMenuView`). Chaque record représente un snapshot ou un message prêt à être consommé par la couche d'affichage. Ce package ne contient aucune logique métier, aucune règle de combat et aucun composant JavaFX.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `BattleUiState` | Snapshot complet de l'état du combat pour une frame de rendu : cartes joueur/ennemi, fond, état spécial. Expose une factory `of(...)` qui clamp les HP et remplace un `special` null par `SpecialUiState.hidden()`. | `SpecialUiState`, `BugemonCardState` (classe interne). |
| `ColouredMessage` | Ligne de dialogue avec toutes les métadonnées de rendu : couleur, animations élémentaires, sons associés, priorité d'affichage (`mustAppearAlone`). | `BattleUiState`, `Element`, `BattleMessageType`. |
| `BattleIntroUiState` | Contexte pour le dialogue d'introduction du combat : type de rencontre (`DEFAULT` ou `NO_TOWER`), salle boss, nom de salle. Expose deux factories statiques (`defaultIntro()`, `noTowerRoom(...)`). | — |
| `BattleSkillsState` | Noms des trois slots de compétences affichés sur le panneau d'action. Les slots sans compétence sont remplis avec `"-"`. | — |
| `SpecialUiState` | État du panneau de déplacement spécial : visibilité, état prêt, progression de jauge (`charge / cost`). Expose `hidden()` quand le Bugemon actif n'a pas de spécial. | — |

## 3. Position dans l'architecture

### Couche

Utilitaire de transfert — entre la couche Contrôleur et la couche Vue. Les records circulent dans le sens Contrôleur → Vue uniquement.

### Communication avec les autres packages

`BattleController` construit ces records à partir des données du service (`BattleSystem`, `BattleDomainState`) et les pousse vers `GameMenuView`. `GameMenuView` les consomme directement dans ses méthodes de mise à jour (`updateBattleState(BattleUiState)`, `addColouredMessage(ColouredMessage)`). Ces objets ne remontent jamais vers la couche service.

### Données manipulées

- `Bugemon` (converti en `BugemonCardState` interne à `BattleUiState`, jamais exposé directement à la vue)
- `Element` (pour déclencher l'animation élémentaire correcte)
- `BattleMessageType` (pour la coloration du texte selon le camp avantagé)

## 4. Analyse MVC

Ce package respecte parfaitement la séparation MVC : il constitue la frontière entre le contrôleur et la vue. `GameMenuView` ne connaît jamais `Bugemon` directement — il reçoit uniquement `BattleUiState`, qui expose des projections de présentation (`id`, `name`, `hp`, `maxHp`). La classe interne `BattleUiState.BugemonCardState` matérialise cette frontière.

## 5. Résumé pour lecteur

Ce package ne contient que des conteneurs de données — pas de logique. `BattleUiState` est le plus important : comprendre comment `BattleController` le construit à partir de `Bugemon` suffit pour suivre tout le pipeline de rendu. `ColouredMessage` est le type qui traverse `DialogueManager` : chaque champ booléen déclenche un effet spécifique dans `GameMenuView`. Les autres records (`BattleIntroUiState`, `BattleSkillsState`, `SpecialUiState`) sont utilisés ponctuellement pour des moments précis du combat (intro, panel de compétences, jauge spéciale).
