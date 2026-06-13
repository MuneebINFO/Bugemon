# Package : ulb.configuration

## 1. Responsabilité du package

Ce package est responsable de la configuration transverse de l’application : chemins de ressources, accès SQL centralisé et chargement des requêtes.
Il intervient lorsque d’autres packages doivent résoudre un chemin, récupérer une requête SQL ou accéder à une constante partagée.
Il ne doit pas implémenter de logique métier de jeu ni d’accès JDBC direct.

## 2. Inventaire des classes

| Classe | Rôle principal | Dépendance critique |
| --- | --- | --- |
| `Configuration` | Centralise les constantes de ressources (assets, vues, sons, seeds, messages). | Utilisé dans tout le projet, notamment infrastructure et vue. |
| `SQLQueries` | Expose des constantes SQL chargées depuis les fichiers `.sql` de ressources. | Utilise `SQLResourceLoader`. |
| `SQLResourceLoader` | Charge et normalise les fichiers SQL du classpath. | Utilise `Configuration.SQL_QUERY_RESOURCE_PATH` et l’I/O Java. |

## 3. Position dans l’architecture

### Couche

Ce package appartient à la couche Utilitaire / Configuration transversale.

### Communication avec les autres packages

`ulb.model.infrastructure` et les repositories utilisent `SQLQueries` pour éviter les requêtes inline.
Les couches vue/contrôleur utilisent `Configuration` pour localiser FXML, images, icônes et sons.
Le package ne dépend pas de la couche métier, mais il est consommé par presque tout le projet.

### Données manipulées

Les principaux objets manipulés sont :

- Chemins de ressources (`String`)
- Requêtes SQL chargées (`String`)
- Noms de ressources seed SQL
- Messages de configuration BD

## 4. Analyse MVC

Le package respecte MVC : il ne contient ni état de vue dynamique, ni logique de contrôleur, ni règle métier.
Il joue le rôle d’infrastructure passive (constantes et chargement de ressources).
Point d’attention : son usage global impose de garder des constantes stables et bien nommées.

## 5. Audit de qualité

### Méthodes dépassant 15 lignes

Aucune méthode ne dépasse la limite recommandée de 15 lignes.

### Refactorings principaux effectués

1. Externalisation des requêtes SQL dans des fichiers dédiés puis chargement centralisé.
2. Remplacement des chemins dispersés par une classe `Configuration` unique.
3. Normalisation de la résolution des paths de ressources pour limiter les incohérences de slash/format.

## 6. Points de vigilance restants

- `Configuration` est volumineuse et très centrale : une segmentation thématique (assets, vues, audio, DB) peut améliorer la lisibilité.
- Toute rupture de chemin de ressource impacte plusieurs couches ; une convention de nommage stricte doit être maintenue.

## 7. Résumé pour un nouveau développeur

Lis `Configuration` pour comprendre où sont les ressources et quelles constantes sont disponibles. Ensuite consulte `SQLQueries` et `SQLResourceLoader` pour voir comment les requêtes SQL sont injectées dans le code. Ce package sert de base commune de configuration au reste de l’application.
