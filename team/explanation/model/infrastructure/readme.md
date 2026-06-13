# Package : ulb.model.infrastructure

## 1. Responsabilité du package

Ce package est responsable de l’accès technique à la base PostgreSQL pour les besoins du modèle utilisateur.
Il intervient lorsque l’application doit ouvrir une connexion JDBC, exécuter les seeds SQL, authentifier un utilisateur ou en créer un nouveau.
Il ne doit pas gérer la logique métier de combat, l’interface JavaFX ni l’orchestration applicative.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `DatabaseBugemon` | Configure et ouvre les connexions JDBC, puis exécute les scripts de seed SQL. | Utilise `Configuration`, `DbNotConfiguredException`, `SeedFileException`, JDBC. |
| `UserDAO` | Réalise les opérations SQL liées à l’utilisateur (recherche, authentification, création). | Utilise `DatabaseBugemon`, `SQLQueries`, `User`. |

## 3. Position dans l’architecture

### Couche

Ce package appartient à la couche Infrastructure. Il fournit des mécanismes techniques de persistance utilisés par des couches plus hautes.

### Communication avec les autres packages

Le package est appelé par les services ayant besoin d’accéder aux utilisateurs persistés.
`UserDAO` lit des requêtes SQL centralisées dans `ulb.configuration.SQLQueries`.
`DatabaseBugemon` lit la configuration et les ressources SQL puis expose des connexions JDBC.

### Données manipulées

Les principaux objets manipulés sont :

- `User`
- `Connection`
- `PreparedStatement`
- `ResultSet`
- Messages d’erreur de configuration BD

## 4. Analyse MVC

Le package respecte globalement MVC : il ne contient pas de code de vue ni de contrôleur, uniquement de l’infrastructure technique.
L’amélioration principale possible est de formaliser une interface de repository pour découpler davantage l’appelant de `UserDAO`.

## 5. Audit de qualité

### Méthodes dépassant 15 lignes

Aucune méthode ne dépasse la limite recommandée de 15 lignes.

### Refactorings principaux effectués

1. Centralisation de la connexion PostgreSQL et des seeds dans `DatabaseBugemon`.
2. Encapsulation des accès utilisateurs dans `UserDAO` avec requêtes paramétrées.
3. Protection de l’exécution des seeds pour éviter des exécutions répétées dans le même cycle JVM.

## 6. Points de vigilance restants

- `UserDAO` gère encore l’authentification via mot de passe brut côté SQL : la stratégie de hash et de sécurité doit rester sous contrôle.
- L’usage de `IllegalStateException` en sortie DAO peut être affiné avec des exceptions métier/infrastructure plus ciblées.

## 7. Résumé pour un nouveau développeur

Commence par `DatabaseBugemon` pour comprendre comment la base est configurée et initialisée. Ensuite lis `UserDAO`, qui expose les opérations utilisateur utilisées par le reste du projet. Retenir que ce package est purement technique : il sert à lire/écrire en base, pas à implémenter des règles métier.

## 8. Intéressé par le hash ? C'est ici que ça se passe :
PBKDF2 est une méthode qui transforme un mot de passe en hash sécurisé.  
Le mot de passe n’est donc jamais stocké directement dans la base de données.

Le mot de passe est stocké comme ceci :

pbkdf2:Iteration:Salt:Hash

- Iteration : le nombre de fois que le calcul est répété. Dans notre cas, 65536. Cela permet de ralentir les attaques sans perte de performance visible pour le joueur.

- Salt : une valeur aléatoire générée pour chaque mot de passe. Elle sert à différencier deux utilisateurs qui ont entré le même mot de passe.

- Hash : le résultat final obtenu avec PBKDF2 à partir du mot de passe, du Salt et du nombre d’Iteration.

Exemple :
MDP1 = secret123  
MDP2 = secret123

Hash1 = pbkdf2:65536:a82ks...:Pq91s...  
Hash2 = pbkdf2:65536:s21sw...:Kx74b...

Même si MDP1 et MDP2 sont identiques, les deux hashes sont différents, car le Salt est différent.

Lors de la connexion, on ne récupère pas le mot de passe original.  
On reprend le mot de passe entré par le joueur, le Salt stocké et le nombre d’Iteration, puis on recalcule le Hash.  
Si le Hash recalculé est le même que le Hash stocké, alors le mot de passe est correct.