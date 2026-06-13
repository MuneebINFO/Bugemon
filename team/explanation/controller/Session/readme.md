# Package Session
## 1. Responsabilité du package
Le seul but de ce package est de débarasser de l'ApplicationController de trois responsibilités qui n'ont rien à voir avec la navigation entre écrans.

## 2. Inventaire des classes

| Classe | Rôle principal                                 | Dépendance critique                 |
| -- |------------------------------------------------|-------------------------------------|
| `GameModeStrategy` | 	Définit le contrat que tout mode de jeu doit respecter (démarrer, réagir à une fin de combat).         | -                                   |
| `SessionManager` | Enregistre ou efface l'utilisateur connecté dans le GameRepository.              | `GameRepository` (stocke l'état)              |
| `GameDataInitializer` | Charger la database à partir des fichiers SQL. | `DatabaseBugemon` |


## 3. Communication avec les autres packages

Le package reçoit les données de démarrage depuis ApplicationController (login, choix du mode de jeu, sélection d'équipe). 
Il lit et modifie l'état de la session à travers GameRepository. 
Il renvoie soit un GameRepository initialisé (GameDataInitializer), 
soit un utilisateur actif mis à jour (SessionManager), soit le comportement du mode courant (GameModeStrategy), que l'ApplicationController utilise pour piloter la navigation.

## 4. Données manipulées

Le package session ne manipule aucune donnée métier, il ne crée pas de Bugemons, ne calcule pas de stats, 
ne modifie pas d'équipes. Il délègue entièrement à GameRepository et DatabaseBugemon. 
Son seul rôle est d'orchestrer : qui est connecté, quel mode est actif, et est-ce que les données sont chargées.

## 5. Analyse MVC

Oui, le package respecte bien la séparation MVC : 
- Il appartient à la couche Controller, il n'affiche rien (pas de Vue) et n'a de logique métier.
- il délége la persistance au `GameRepository`.
 


