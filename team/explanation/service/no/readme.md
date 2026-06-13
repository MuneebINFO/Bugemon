# Package : service/no

## 1. Responsabilite du package

Ce package applique les regles de progression du mode NO tower apres chaque combat.
Il determine si la run continue, si une salle ou un etage est valide, ou si la tour se termine.
Il ne gere pas l'affichage de la tour ni la navigation entre les ecrans.

## 2. Inventaire des classes

| Classe | Role principal | Dependance critique |
| --- | --- | --- |
| `NOProgressionService` | Applique les consequences d'un resultat de combat sur la tour active. | `NO`, `IGameRepository`, `Team` |
| `NOProgressionResult` | Transporte l'etat suivant, l'issue metier et les Bugemons debloques. | `NOBattleOutcome` |
| `NOBattleOutcome` | Enumere les issues possibles d'une bataille ou d'un debut de run NO.
| `NoTowerRunService` | Coordonne progression et statistiques de run pour une partie NO. | `NOProgressionService`, `NoRunStatsTracker` |

## 3. Position dans l'architecture

### Couche

Ce package appartient a la couche **Service**. Il contient la logique metier liee a la progression du mode tour.

### Communication avec les autres packages

Les strategies et controleurs du mode tour transmettent le resultat du combat a `NOProgressionService` ou `NoTowerRunService`.
Le service lit et modifie l'etat de `NO`, demande les deblocages a `IGameRepository`, puis retourne un `NOProgressionResult`.
Le controleur utilise ce resultat pour choisir l'ecran suivant.

### Donnees manipulees

- `NO`
- `Team`
- `Bugemon`
- `NOProgressionResult`
- `TowerRunStat`

## 4. Analyse MVC

Le package ne depend pas de JavaFX et ne contient aucune classe de vue.
La logique de progression est isolee des controleurs : les controleurs ne font que transmettre les donnees et interpreter le resultat.
Les mutations du modele NO sont regroupees dans le service.

## 5. Audit de qualite

### Methodes depassant 15 lignes

Aucune methode ne depasse la limite recommandee de 15 lignes.

### Refactorings principaux effectues

1. Mise en forme des retours conditionnels dans `NOProgressionService`.
2. Extraction de `isBlockedByAfo`, `isLastFloor` et `unlockCurrentEnemyTeam`.
3. Clarification de la Javadoc de `NOProgressionResult.NextState`.
4. Nettoyage de la documentation de `NOBattleOutcome`.

## 6. Points de vigilance restants

- `NOProgressionService` modifie directement `NO`; c'est acceptable pour ce service, mais les nouvelles regles de tour doivent rester centralisees ici.
- `NoTowerRunService` et certaines strategies de controleur peuvent encore coexister selon le chemin d'appel utilise.

## 7. Resume pour un nouveau developpeur

Lire d'abord `NOProgressionService`, car il contient la logique principale apres combat.
Ensuite, lire `NOProgressionResult` et `NOBattleOutcome` pour comprendre ce que le controleur recoit.
`NoTowerRunService` ajoute la couche de suivi statistique autour de cette progression.
