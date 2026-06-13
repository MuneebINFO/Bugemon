# Package Login
## 1. Responsabilité du package

Le package `LoginService` gère l’authentification et l’inscription des utilisateurs.
Il valide les identifiants, vérifie la configuration de la base de données et délègue les opérations de connexion et de création de compte au système de persistance.

Le service garantit également que les informations fournies respectent les contraintes minimales avant toute opération sur la base de données.

## 2. Inventaire des classes

| Classe | Rôle principal                                                                                                          | Dépendance critique                                                                                                     |
| --- |-------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| `LoginService` | Gère la connexion et l’inscription des utilisateurs, valide les identifiants et contrôle l’accès à la base de données.  | `UserDao` (authentification et création d’utilisateur), `DatabaseBugemon` (vérification de la configuration de la base) |

   		
## 3. Position dans l’architecture
### Couche

Ce package appartient à la couche Service.
Il centralise toute la logique métier liée à l’authentification des utilisateurs.

### Communication avec les autres packages

Le package est utilisé par les contrôleurs d’authentification ou d’accueil.

Le contrôleur appelle :

login(username, password)

pour authentifier un utilisateur existant.

Ou :

register(username, password)

pour créer un nouveau compte.

Le service valide ensuite les informations fournies, vérifie la configuration de la base de données via DatabaseBugemon, puis délègue les opérations de recherche, d’authentification ou de création à UserDao.

Enfin, le service retourne un objet User représentant l’utilisateur connecté ou nouvellement créé.

### Données manipulées

Le package manipule uniquement :

les identifiants utilisateurs (username, password)
les objets User


Le package se limite à la gestion des comptes et de l’authentification.

## 4. Analyse MVC

Le package ne dépend pas de JavaFX.
Il ne contient aucune logique graphique ni composant d’interface utilisateur.

Toute la logique de validation, d’authentification et d’inscription est isolée dans le service LoginService.

Les vues passent indirectement par les contrôleurs d’authentification, qui utilisent ce package pour effectuer les opérations de connexion et d’inscription.