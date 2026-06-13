# Package : ulb.model.leaderboard

## 1. Responsabilité du package

Ce package est responsable de la structure des données de classement NO Tower.
Il intervient lorsqu’on construit, transporte ou affiche une entrée de leaderboard et ses statistiques de run.
Il ne doit pas gérer la persistance SQL ni le calcul métier du score.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `LeaderboardEntry` | Représente une ligne de classement (joueur, équipe, score, stats). | Utilise `User`, `Team`, `TowerRunStat`. |
| `TowerRunStat` | Porte les statistiques détaillées d’un run en tour (étage, victoires, pertes, etc.). | Utilisé par `LeaderboardEntry` et services de score/classement. |

## 3. Position dans l’architecture

### Couche

Ce package appartient à la couche Modèle. Il contient des DTO/objets métier immuables de classement.

### Communication avec les autres packages

Les services de leaderboard construisent ces objets à partir des données persistées.
Les contrôleurs et vues lisent ces objets pour l’affichage du classement.
Le package dépend du modèle utilisateur et équipe (`ulb.model.user`, `ulb.model.team`).

### Données manipulées

Les principaux objets manipulés sont :

- `LeaderboardEntry`
- `TowerRunStat`
- `User`
- `Team`
- `score` (entier)

## 4. Analyse MVC

Le package respecte très bien MVC : il ne contient aucune logique graphique ni accès infrastructure.
Il sert de contrat de données entre service, contrôleur et vue.
L’amélioration possible est d’ajouter des validations métier explicites si les contraintes de score/statistiques évoluent.

## 5. Audit de qualité

### Méthodes dépassant 15 lignes

Aucune méthode ne dépasse la limite recommandée de 15 lignes.

### Refactorings principaux effectués

1. Utilisation de `record` pour des objets de données immuables et compacts.
2. Séparation des statistiques de run (`TowerRunStat`) de l’entrée de classement (`LeaderboardEntry`).
3. Ajout d’un accès sécurisé au nom utilisateur (`getUsername`) avec valeur de repli.

## 6. Points de vigilance restants

- La valeur de repli `"Unknown"` dans `getUsername` masque potentiellement des données incomplètes côté source.
- Les contraintes métier (score négatif, bornes statistiques) ne sont pas validées dans ces records.

## 7. Résumé pour un nouveau développeur

Commence par `LeaderboardEntry` : c’est l’objet affiché dans le classement. Ensuite lis `TowerRunStat` pour comprendre le détail d’un run NO Tower. Ce package est volontairement minimal et sert de modèle de données immuable.
