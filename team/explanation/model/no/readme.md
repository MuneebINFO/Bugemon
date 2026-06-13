# Package : model/no

## 1. Responsabilite
Ce package est responsable de la logique metier du mode NO: il crée les etages, gere les rooms de chaque etage.
Il intervient lorsque l'utilisateur appuie sur le bouton "NO TOWER".

## 2. Inventaire des classes


| Classe | Rôle principal                                                                                                                      | Dépendance critique                      |
| --- |-------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------|
| `Floor` | Permet d'instancier un étage au sein de la tour NO                                                                                  | `Room` ,`Team`                           |
| `FloorDefinition` | Permet de récupérer une description immuable d'un étage du NO depuis `GameRepository` (c'est un DTO)                                | `Team`,`IGameRepository` ,`Room`,`Floor` |
| `NO` | Gere l'etat de progression d'un run de la tour NO. Il orchestre l'ensemble des classes du dossier                                   | `IGameRepository`, `Floor`, `Team`       |
| `Room` | Représente une salle individuelle dans un étage de la tour NO | `Team`                                   |

## 3. Position dans l'architecture

### Couche

Ce package appartient à la couche Modèle. Il contient la logique métier de la tour du NO.

### Communication avec les autres packages

Le package `ulb.model.no` ne parle pas a la vue et ne contient pas de JavaFX. Il est pilote par le controleur / service :

- `NoTowerStrategy` (controleur/strategie) demarre une session NO (`new NO(...)`) quand le joueur choisit "NO TOWER", puis navigue vers l'ecran NO.
- `NOProgressionService` (service) applique les regles de progression apres chaque combat: il fait avancer la room ou l'etage via l'objet `NO`, et declenche les effets "metier" (unlock de bugemons via `IGameRepository`, heal de l'equipe quand un etage est clear).
- `IGameRepository` fournit la definition des etages (`FloorDefinition`) et gere les effets persistants (unlocks, clauses de fin d'etage, etc).

### Données manipulées

Les principaux objets manipulés sont :

- `NO` : l'etat d'un run (etage courant, room courante).
- `Floor` / `Room` : la structure d'un etage (sequence de rooms ennemies + 1 boss).
- `Team` : equipe du joueur et equipes ennemies / boss.
- `FloorDefinition` : description immuable d'un etage chargee depuis le repository.

## 4. Analyse MVC

Globalement, la separation MVC est respectee :

- aucune dependance a JavaFX dans `model/no`.
- la progression "apres combat" est dans `NOProgressionService` (couche service), et pas dans la vue.
- les ecrans passent par `ApplicationController` / strategies et lisent simplement l'etat (room courante, boss ou pas, etc).

Point a ameliorer (si on veut aller plus loin) : `NO` depend directement de `IGameRepository` pour charger les floors. Ca reste ok, mais on pourrait aussi construire `NO` avec une `FloorDefinition` deja chargee (ou un `FloorFactory`) pour garder le modele encore plus "pur".

## 5. Audit de qualité

| Classe | Rôle principal                                                                                                                      | Dépendance critique |
| --- |-------------------------------------------------------------------------------------------------------------------------------------| --- |
| `Floor` | Permet d'instancier un étage au sein de la tour NO                                                                                  | `Room`, `Team` |
| `FloorDefinition` | DTO immuable d'un etage tel que stocke dans le repository                                                                     | `Team`, `IGameRepository` |
| `NO` | Gere l'etat de progression d'un run de la tour NO (etage/room courant + chargement du floor)                                        | `IGameRepository`, `Floor`, `Team` |
| `Room` | Représente une salle individuelle dans un étage de la tour NO                                                                       | `Team` |


Aucune méthode ne dépasse la limite recommandée de 15 lignes.


## 6. Points de vigilance restants

- Les strings "Enemy"/"Boss" pour le fallback de displayName sont hardcodees. Si on internationalise, il faudra passer par des resources ou une couche de presentation.
- `NO` charge le floor via `IGameRepository` (couplage modele <-> repository). C'est acceptable, mais a surveiller si on veut des tests unitaires plus "secs".
- Les valeurs par defaut de `displaySpritePath` (actuellement `""`) doivent rester coherentes avec ce que la vue attend (vide vs `null`).

## 7. Résumé pour un nouveau développeur

Pour comprendre ce package, commence par `NO` : c'est l'objet qui represente un run complet (etage courant + room courante). Ensuite lis `Floor` (construction d'un etage, rooms ennemies + boss) et `Room` (infos d'une salle: equipe ennemie, type ENEMY/BOSS, nom/sprite d'affichage). Enfin, `FloorDefinition` te montre le format des donnees qui arrivent depuis le repository.
