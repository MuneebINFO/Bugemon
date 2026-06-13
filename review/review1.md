# Remarques groupe 2

- Burndown chart pas mis à jour
- Vous avez 2 Main `App.java` et `Main.java`

## DatabaseSeeder.java

```Java
    public void executeSeedFiles() {
        try (Connection conn = connect()) { // use the new connect() method
            if (conn == null) return;

            Path seedDir = Paths.get("src/main/resources/ulb/seed");
            if (Files.exists(seedDir) && Files.isDirectory(seedDir)) {
                try (java.util.stream.Stream<Path> stream = Files.list(seedDir)) {
                    stream.filter(p -> p.toString().endsWith(".sql"))
                            .sorted()
                            .forEach(sqlFile -> {
                                try {
                                    String sql = new String(Files.readAllBytes(sqlFile));
                                    try (Statement stmt = conn.createStatement()) {
                                        stmt.execute(sql);
                                    }
                                } catch (Exception e) {
                                    logger.log(Level.SEVERE, "Error on: " + sqlFile.getFileName(), e);
                                }
                            });
                }
            } else {
                logger.warning("seed folder not found");
            }
        } catch (Exception e) {
            logger.log(Level.SEVERE, "Error while executing SQL file", e);
        }
    }
```

- S'il y a une erreur avec le chargement des JSON, votre appli continue est-ce que c'est normal ?
  - Si c'est pas le cas et qu'il faudrait kill le programme car on peut pas recover est-ce que c'est à la DataBase de choisir de kill le programme ?
  - Ne catchez pas Exception qui est trop générique
  - Fix :

```Java
public void executeSeedFiles() throws CouldNotLoadJsonException {
    try{
        ...
    } catch(SQLException e) {
        throw new CouldNotLoadJsonException(e)
    }
}
```

- Et catchez l'exception dans le controller, ici vous devriez gérer le "flot" de l'application et savoir si vous voulez crash ou continuer.
- Créez idéalement vos propres exceptions, sinon vous pouvez simplement supprimer le try catch ou juste rethrow la même exception (`throw e`) si vous voulez p.e. log avant de rethrow.
- Vous devez vous trois questions lors d'une levée d'exception dans une méthode *m* appelée depuis une méthode *p* :
  - faut-il gérer quelque chose dans la méthode *m* par rapport à l'exception ? Si oui, mettez des catchs et gérez les erreurs.
  - faut-il prévenir la méthode *p* du problème ? Si non, ne pas faire de throw. Si oui, faire un throw correct (voir la 3e question)
  - de quel problème faut-il prévenir la méthode *p* ? Si la méthode *p* a besoin de savoir qu'il y a eu un problème, a-t-elle besoin d'avoir bcp de détails sur le problème rencontré ?
- Il faut aussi savoir qu'il y a deux types d'exceptions en Java; les Unchecked (p.e. RuntimeException et NullpointerException) que vous ne devez pas gérer, elles feront crash toutes seules. Et les Checked exceptions (SQLException IOException) que vous êtes obligés de gérer. Si vous faites une classe pour des exceptions custom faites `extends Exception` ou `extends Throwable` mais surtout pas `extends RuntimeException`, sinon Java ne vous forcera pas à gérer l'exception

## ScreenManager.java

```Java
import javafx.fxml.FXMLLoader;
import javafx.scene.Parent;
import javafx.scene.Scene;
import javafx.stage.Stage;
```

- Vous ne devriez idéalement avoir du javafx que dans votre vue.
- Ici c'est encore acceptable, mais idéalement vous pourriez avoir qqch du style:

```Java
            switch (state) {
                case MAIN:
                    MainMenuView.setup();
                    MainMenuView.show();
                    break;
                case TEAM_SELECT:
                    TeamSelectView.setup();
                    TeamSelectView.show();
                    break;
                case GAME:
                    GameMenuView.setup();
                    GameMenuView.show();
                    break;
                ...
            }
// Techniquement ceci n'est pas réellement possible car c'est le FXMLLoader qui instancie les classes XXXView, mais vous pourriez ajouter une classe utilitaire dans la vue pour se charger de l'affichage des écrans avec tous les loaders
```

- En plus des explications du prof, i.e. évitez de recopier le même code pour le loader plein de fois.
- De manière générale évitez aussi d'avoir plusieurs responsabilités dans une méthode / classe. Ici votre méthode fait le dispatching sur base du state et en plus elle définit aussi comment le code va être exécuté sur base du state. C'est pour ça que le code ci-dessus est mieux, la fonction fait uniquement du dispatching et appelle ensuite délègue le comportement exact à d'autres méthodes.

## Bugemon.java

- Vous avez des getter / setter pour tout avec certains inutilisés, ca revient à mettre des attributs publics et est prône aux erreurs.
- ligne 127 `power` n'est pas utilisé.

## MainMenuView.java

```Java
public class MainMenuView {

    private ScreenManager screenManager;

    public void setScreenManager(ScreenManager screenManager) {
        this.screenManager = screenManager;
    }

    @FXML
    private void handleNewGame() {
        screenManager.menuHandler(ScreenManager.MenuState.TEAM_SELECT);
    }

    @FXML
    private void handleTeamManager() {
        screenManager.menuHandler(ScreenManager.MenuState.TEAMMANAGER);
    }

    @FXML
    private void handleQuit() {
        System.exit(0);
    }
}
```

- La vue doit **uniquement s'occuper de l'affichage** et notifier le controller des inputs utilisateur. Elle ne doit jamais choisir ce qu'il se passe (quand p.e. un bouton est appuyé), c'est le rôle du controller.
- Ici c'est votre vue qui décide ce qu'il se passe.
- De manière générale le plus simpl est d'avoir 1 controller pour chaque vue.
  - Vous auriez p.e. `MainMenuView` et `MainMenuController` (le prof parle de Viewcontroller pour la vue, mais ça reste bien de la vue uniquement et n'est pas à confondre avec les Controllers.)
  - Pour avoir moins de couplage entre le controller et la vue on va alors passer par des interfaces.
  - Exemple :

```Java
// MainMenuView.java
public class MainMenuView {

    private MainMenuListener listener;

    public void setListener(MainMenuListener listener) {
        this.listener = listener;
    }

    @FXML
    private void handleNewGame() {
        listener.onNewGameClicked();
    }

    @FXML
    private void handleTeamManager() {
        listener.onTeamManagerClicked();
    }

    @FXML
    private void handleQuit() {
        listener.onQuitClicked();
    }

    private void handleQKeyPressed() {
        listener.onQKeyPressed();
    }

    public interface MainMenuListener {
        void onNewGameClicked();
        void onTeamManagerClicked();
        void onQuitClicked();
        void onQKeyPressed(); // Exemple si vous voulez gérer des inputs clavier
    }
}

// MainMenuController.java
public class MainMenuController implements MainMenuView.MainMenuListener {
    
    private MainMenuView view;
    // Si vous voulez vous pouvez ici avoir une référence à votre ScreenManager ou à d'autres controllers / services dont vous avez besoin pour gérer les événements de la vue
    
    public MainMenuController(MainMenuView view) {
        this.view = view;
        this.view.setListener(this);
    }

    @Override
    public void onNewGameClicked() {
        // code pour gérer le clic sur new game
    }

    @Override
    public void onTeamManagerClicked() {
        // code pour gérer le clic sur team manager
    }

    @Override
    public void onQuitClicked() {
        // code pour gérer le clic sur quit
    }

    @Override
    public void onQKeyPressed() {
        // code pour gérer la pression de la touche Q
    }
}
```

- Avec ce code, votre vue est totalement découplée de votre controller, elle ne sait même pas que le controller existe, elle sait juste qu'elle a un "listener" qu'elle peut appeler quand un événement se produit.
- En général si vous avez une vue:
  - Créez un controller pour cette vue
  - Créez une interface avec tous les inputs que la vue peut recevoir
  - Faites implémenter cette interface par le controller
  - Settez le listener de la vue quand vous la créez dans le controller
- Ca rend votre code aussi assez flexible, si vous décidez de changer votre vue pour une autre librairie que JavaFX, vous devrez uniquement changer la vue et aucun controller / modèle

## GameMenuView.java

```Java
    @FXML
    public void handleSpell1(Runnable action) {
        btnSort1.setOnAction(e -> action.run());
    }

    @FXML
    public void handleSpell2(Runnable action) {
        btnSort2.setOnAction(e -> action.run());
    }

    @FXML
    public void handleSpell3(Runnable action) {
        btnSort3.setOnAction(e -> action.run());
    }

    @FXML
    public void handleReturn(Runnable action) {
        btnReturn.setOnAction(e -> action.run());
    }

    @FXML
    public void handleTeam(Runnable action) {
        btnTeam.setOnAction(e -> action.run());
    }

    @FXML
    public void handleGiveUp(Runnable action) {
        btnGiveUp.setOnAction(e -> action.run());
    }

    @FXML
    public void handleItems(Runnable action) {
        btnObjects.setOnAction(e -> action.run());
    }

    @FXML
    public void handleAttack(Runnable action) {
        btnAttack.setOnAction(e -> action.run());
    }
```

- C'est le même problème que MainView.java
- L'idée est meilleure ici, vous le controller qui dit à la vue quelle méthode appeler, mais l'implémentation est trop peu flexible.
- Premièrement c'est la vue qui doit décider des actions (inputs) qui sont possibles. Dans votre cas c'est le controller qui force la vue à avoir certaines fonctionnalités (un bouton pour les sorts, un bouton pour l'attaque, etc.)
- Vous ne pouvez pas non plus utiliser une interface qui force le controller à avoir une action pour tous les inputs possibles.
- Globalement ce n'est pas du bon MVC car ça reste la vue qui exécute le code là où la vue devrait juste notifier et c'est le controller qui devrait exécuter le code.

## BattleMaster.java / TeamCreationController.java

- Contrairement à ScreenManager, le javaFX présent dans ces controllers est réellement problématique.

## Modèles / tests

- Vous avez relativement peu de tests.
- Normalement vous devriez avoir presque toute la logique dans le modèles et très peu dans les controllers.
  - Je vois que vous n'avez p.e. pas de modèle pour un combat, car probablement que toute la logique d'un combat est dans le controller.
- Les dégâts infligés à chaque attaque sont toujours égaux à 1. Vos modèles sont déjà très légers, mais là pour la classe Bugemon, vous n'avez qu'une seule méthode testable et vous la testez même pas sinon vous auriez vu le problème.
- Idéalement vos vues ne devraient pas avoir accès directement à vos modèles. Vous devriez passer par des DTO (Data Transfer Object) qui sont des objets simples qui contiennent uniquement les données nécessaires à la vue pour s'afficher.

## Qualité du code /35 -> /15

- Architecture MVC 2.5/10
  - La vue fait du contrôle
  - Modèles très légers, une partie de la logique est dans les controllers
  - Parfois du JavaFX dans les controllers
- Orienté Objet (encapsulation, responsabilités, ...) 3/10
  - Manque d'interface pour la communication vue / controller
  - Duplication de code
- Qualité du code (exceptions, noms de variables, ) 3/10
  - Absence de gestion des exceptions (utilisation généralisée de e.printStackTrace() / stdout)
  - Code inutilisé
  - Légère incohérences noms de variables (TEAM_SELECT vs TEAMMANAGER et ENDBATTLE)
- Commentaires (pertinence, documentation, abondance) 3.5/5
  - Documentez bien toutes les méthodes / classes qui ne sont pas triviales
  - Bon readme
- Tests /10 (pas évalué pour la première itération)

## Méthodologie /20 -> /5

- Application XP (temps pris, réévaluation des histoires, démo correcte, discussion avec le client, ...) /10
- Organisation du travail /10
  - Burndown chart pas rempli

## Total /20
