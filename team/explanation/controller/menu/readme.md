# Package : `ulb.controller.menu`

## 1. Responsabilité du package

Ce package gère les interactions utilisateur sur les écrans de menus principaux : connexion, menu principal, classement et paramètres. Chaque contrôleur reçoit un événement depuis la vue, le valide si nécessaire, puis délègue la navigation ou la logique métier à `ApplicationController` ou à un service dédié. Ces classes ne contiennent aucun affichage JavaFX ni aucune règle de combat.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `LoginController` | Authentification et inscription : valide les credentials via `LoginService`, notifie la vue en cas d'erreur, navigue en cas de succès. | `LoginService`, `ApplicationController`, `LoginView`. |
| `MainMenuController` | Dispatche les actions du menu principal (mode libre, NO Tower, classement, récompenses, paramètres, déconnexion) vers `ApplicationController`. | `ApplicationController`, `MainMenuView`. |
| `LeaderboardController` | Récupère et pousse les entrées de classement vers la vue. Enregistre les runs NO Tower terminées. | `Leaderboard`, `ApplicationController`, `LeaderboardView`. |
| `SettingsController` | Gère le retour au menu principal depuis l'écran des paramètres. | `ApplicationController`, `SettingsView`. |

## 3. Position dans l'architecture

### Couche

Contrôleur — couche intermédiaire entre les vues de menu et `ApplicationController`. Aucune logique métier propre.

### Communication avec les autres packages

Chaque contrôleur implémente l'interface `Listener` de sa vue (ex : `LoginView.LoginListener`). La vue émet un événement → le contrôleur reçoit l'appel → il délègue à `ApplicationController` pour la navigation ou à un service (`LoginService`, `Leaderboard`) pour la logique. `LeaderboardController` est la seule classe du package à conserver un état : la liste des entrées et la référence à la vue courante.

Les contrôleurs sont instanciés et câblés par `ControllerFactory` dans le package `controller`.

### Données manipulées

- `User` (login, inscription)
- `LeaderboardEntry`, `TowerRunStat` (classement)
- `Team` (associée à une entrée de classement)

## 4. Analyse MVC

Le package respecte strictement la séparation MVC. Aucune classe ne contient de logique d'affichage : toutes les mises à jour de vue passent par les méthodes exposées par les vues (`view.showError(...)`, `view.displayEntries(...)`). La navigation ne passe jamais par des appels directs à `ScreenManager` : elle transite toujours par `ApplicationController`. `LoginController` est la seule classe qui touche à une logique métier (délégation à `LoginService`), ce qui est le comportement attendu d'un contrôleur de formulaire.

## 5. Résumé pour lecteur

Chaque classe de ce package suit le même pattern : implémenter l'interface `Listener` de la vue correspondante, déléguer la navigation à `ApplicationController`, et déléguer la logique métier à un service (si besoin). `LoginController` est le plus complet à lire en premier car il illustre les trois cas : navigation en succès, affichage d'erreur en échec, et délégation à `LoginService`. Les autres contrôleurs sont des variantes plus simples du même schéma.
