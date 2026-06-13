# Package LevelUp
## 1. Responsabilité du package

Le package `LevelUpBonusService` génère les bonus proposés au joueur lorsqu’il gagne un niveau.
Il crée plusieurs choix de statistiques aléatoires que le joueur pourra sélectionner pour améliorer son personnage.
Le service répartit un nombre fixe de points entre différentes statistiques (HP, Attack, Defense, Initiative) afin de produire des bonus variés à chaque montée de niveau.


## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| -- | --- | -- |
| `LevelUpBonusService` | Génère plusieurs bonus aléatoires de montée de niveau et répartit les points entre les statistiques. | `Bonus` (contient les statistiques générées)|

  
 
## 3. Position dans l’architecture
 ### Couche

Ce package appartient à la couche Service.
Il contient uniquement la logique métier liée à la génération des bonus de level-up.

### Communication avec les autres packages

Le package est utilisé par les contrôleurs ou systèmes de progression du jeu lorsqu’un joueur monte de niveau.

Le contrôleur appelle :

generateBonuses()

pour obtenir une liste de bonus disponibles.

Le service crée ensuite plusieurs objets Bonus contenant les statistiques générées aléatoirement, puis les renvoie au contrôleur, qui les transmet à la vue ou au système de progression.

### Données manipulées

Le package manipule uniquement des données de statistiques :

HP
Attack
Defense
Initiative

Il génère simplement de nouveaux objets Bonus destinés à être appliqués plus tard au personnage ou à l’équipe du joueur.



## 4. Analyse MVC

Le package ne dépend pas de JavaFX.
Il ne contient aucune logique graphique ni interaction utilisateur.

Toute la logique de génération aléatoire des bonus est isolée dans un service dédié (LevelUpBonusService).

Les vues et contrôleurs accèdent à ce package indirectement via les systèmes de progression ou les contrôleurs de montée de niveau.