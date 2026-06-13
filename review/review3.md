# Remarques groupe 2

- Readme pas à jour ?
  - "La base Neon n'est pas configurée ..."
- Vous avez bcp de classes très grandes.

## SQLQueries.java

- Vous avez de nouveau du sql dans des strings Java. Stockez-les dans des fichiers sql séparés comme vous avez déjà pour p.e. attaques.sql dans ressources

## InventorySelectionView.java

```Java
    private Optional<Image> loadObjectSprite(String spriteName) {
        if (spriteName == null || spriteName.isBlank()) {
            return Optional.empty();
        }

        try {
            Optional<Image> primary = loadImage("/ulb/assets/png/objectsSprites/" + spriteName);
            if (primary.isPresent()) return primary;

            Optional<Image> fallback = loadImage("/ulb/assets/png/" + spriteName);
            if (fallback.isPresent()) return fallback;
        } catch (Exception e) {
            // Ignore missing sprites
        }
        return Optional.empty();
    }
```

- Vous avez votre classe Configuration qui devrait avoir tous les chemins d'accès aux ressources, donc pas de "/ulb/assets/png/objectsSprites/" ici
- Même remarque pour SoundView.java

## SoundView.java

- Mauvais choix de nom, n'a rien à voir avec la "View", elle devrait probablement s'appeler SoundManager ou qqch du genre.
- Classe entièrement statique, le prof aime pas ça et ça a effectivement pas mal de défauts. C'est acceptable pour des classes purement utilitaires (p.e. Math), mais pas pour une classe qui gère des ressources.
  - Pas de polymorphisme : pas d'héritage, pas d'interface possibles.
  - Tests plus difficiles à faire : Une classe qui appelle `SoundManager.play()` jouera forcément le son. Impossible (ou bcp plus difficile) de remplacer ça (ex : désactiver le son en test) sans modifier le code ou utiliser des outils spécifiques.

```Java
    static void playPhyqueAttack() {
        play(PHYSIQUE_SOUND);
    }
```

- Faites attention au nommage

- Votre classe a trop de responsabilités, elle définit tout en ce qui concerne le son : accès au fichiers, chargement, lecture, le choix du player (AudioClip, MediaPlayer ou JLayer), création de thread.

```Java
    static void install(Node root) {
        // Kept for backward compatibility with existing views.
    }
```

- A éviter idéalement

```Java
    private static SoundPlayer loadSound(String resourcePath) {
        URL resource = SoundView.class.getResource(resourcePath);
        if (resource == null) {
            System.err.println("Sound not found: " + resourcePath);
            return null;
        }

        String resourceUrl = resource.toExternalForm();
        if (resourcePath.toLowerCase().endsWith(".mp3")) {
            SoundPlayer mp3Player = createJLayerPlayer(resourcePath);
            if (mp3Player != null) {
                return mp3Player;
            }
            SoundPlayer mediaPlayer = createMediaPlayer(resourceUrl);
            if (mediaPlayer != null) {
                return mediaPlayer;
            }
            return null;
        }

        try {
            AudioClip clip = new AudioClip(resourceUrl);
            return new AudioClipSoundPlayer(clip);
        } catch (RuntimeException exception) {
            System.err.println("Unable to load sound with AudioClip: " + exception.getMessage());
        }

        return createMediaPlayer(resourceUrl);
    }
```

- Pas de println.
- A nouveau le fait d'avoir des `if ( != null)` un peu partout n'est pas une bonne solution. Vous pouvez lever des exceptions pour éviter qu'un code soit appelé lorsqu'un objet est null ou réellement besoin utiliser des Optional.
- Faire comme vous avez en haut un `getResource()` et ensuite un `if (resource == null) {return null;}` est une très mauvaise approche.

- Je sais pas pourquoi vous utilisez trois payers audio différents mais ça me parait très bizarre.

## ApplicationController.java

```Java
    public void startGameWithTeam(Team playerTeam) {
        if (currentGameMode == GameMode.NO_TOWER) {
            startNoTowerWithTeam(playerTeam);
            return;
        }
        startFreeBattleWithTeam(playerTeam);
    }
```

- Vous avez deux modes de jeu différents, mais vous les gérez dans la même classe. Vous pourriez idéalement avoir une classe par mode de jeu, avec une interface commune, ce qui vous permettrait p.e. d'appeler `currentGameMode.startGameWithTeam(playerTeam)` peu importe le mode de jeu.

- La classe de manière générale gère beaucoup de choses : session (login / logout), initialisation de bdd, redirections UI, l'état global du jeu. Vous devriez idéalement séparer tout ça en plusieurs classes, chacune avec une responsabilité claire.

- La variable `private String teamEditorTargetName;` ne devrait pas être ici. Vous l'utilisez juste comme variable temporaire pour stocker le nom de l'équipe à éditer parce que `navigateTo()` ne vous permet pas de passer des paramètres. C'est pas une bonne solution.

## BattleController.java

```Java
    private String getSkillName(List<Skill> skills, int index) {
        if (skills == null || index < 0 || index >= skills.size() || skills.get(index) == null) {
            throw new MissingSkillException("Missing skill");
        }

        return skills.get(index).getName();
    }

    private String getSkillNameOrDefault(List<Skill> skills, int index) {
        try {
            return getSkillName(skills, index);
        } catch (IllegalArgumentException | IllegalStateException | IndexOutOfBoundsException e) {
            return "-";
        }
    }
```

- Horrible gestion d'exceptions.

```Java
    private boolean battleInitialized;
    private boolean waitingForTurnMessages;
    private boolean pendingBattleEnd;
    private boolean pendingLevelUpScreen;
    private boolean shouldAutoDisplayNextMessage;
```

- Pourquoi autant de booléens, est-ce que je pourrais avoir p.e. pendingBattleEnd et pendingLevelUpScreen à true en même temps ? Est-ce qu'une seule variable `BattleState` serait pas mieux ?

```Java
    private GameMenuView requireGameMenuView() {
        if (gameMenuView == null) {
            throw new IllegalStateException("BattleController requires a GameMenuView before handling battle UI actions.");
        }
        return gameMenuView;
    }

    private void showAttackMenu() {
        GameMenuView gameMenuView = requireGameMenuView();
        gameMenuView.showMainButtons(false);
        gameMenuView.showAttackButtons(true);
        gameMenuView.setBattleControlsDisabled(false);
    }
```

- A nouveau gestion des exceptions catastrophique, autant ne rien faire ici, la seule chose que vous faites est de changer la raison du crash qui devrait être NullPointerException par une IllegalStateException.

```Java
        long currentXp = level.getCurrentXp();
        long xpForNextLevel = level.xpForNextLevel();
        double progress = Math.min(1.0, (double) currentXp / xpForNextLevel);
```

- C'est pas au controller de calculer le progrès, le modèle a toutes les infos donc c'est à lui de calculer tout sur base de ses infos.

```Java
    private void processItemTurn(int itemIndex) {
        GameMenuView gameMenuView = requireGameMenuView();
        Team team = battleSystem.getPlayerTeam();
        if (team == null || team.getInventory() == null) {
            throw new IllegalStateException("Cannot use an item without an initialized player inventory.");
        }

        List<Item> items = team.getInventoryItems();
        if (itemIndex < 0 || itemIndex >= items.size()) {
            throw new IllegalArgumentException("Invalid item index: " + itemIndex);
        }

        Item item = items.get(itemIndex);
        beginTurnMessageSequence(gameMenuView);
        executeBattleActionWithBackgroundTransition(() -> battleSystem.executePlayerItem(item));
        if (gameMenuView.isMessageQueueEmpty()) {
            unlockBattleControlsIfReady();
        }
    }
```

- Demeter, ici vous faites `battleSystem.getPlayerTeam().getInventory()` et `battleSystem.getPlayerTeam().getInventoryItems().get(itemIndex)`. BattleController n'a aucune raison de connaitre tous ces détails et de faire des checks pour s'assurer que l'index existe.

## TeamSelectionView.java

- Vous pourriez créer un fichier css pour éviter d'avoir des styles dans votre code Java.

## EndBattleController.java

```Java
    private static void saveScore(ApplicationController appController, BattleSystem battleSystem, boolean won) {
        Integer userIdObj = appController.getGameRepository().getCurrentUserId();
        int userId = userIdObj != null ? userIdObj : 0;
        Team playerTeam = battleSystem.getPlayerTeam();
        String teamName = playerTeam != null ? playerTeam.getName() : null;
        String gameMode = battleSystem.isFreeBattleMode() ? "FREE_BATTLE" : "NO_TOWER";
        new ScoreRepository().saveResult(userId, teamName, gameMode, won);
    }

public enum GameMode {
    FREE_BATTLE,
    NO_TOWER
}
```

- Vous utilisez le résultat d'un booléen pour une enum de modes de jeux, s'il y a plus que 2 modes de jeu votre code casse.
- Deuxièmement ce n'est pas au controller de convertir le mode de jeu en string.

## LevelUpController.java

```Java
    @Override
    public void onBonusConfirmed(int bonusIndex) {
        int[] selectedBonus = (bonusOptions != null && bonusIndex >= 0 && bonusIndex < bonusOptions.size())
                ? bonusOptions.get(bonusIndex)
                : new int[]{0, 0, 0, 0};
        applyBonus(selectedBonus);
        battleSystem.continueHandleBattleOutcome();
        
        if (battleSystem.getBattleState() != BattleState.END) {
            applicationController.showGameScreen();
        }
    }
```

- Utiliser une array de int est pas une bonne pratique, créez un objet bonus.
- Et a nouveau vous faites des validations excessives de choses inutiles. Si `bonusIndex` est invalide c'est que le code qui l'appelle est buggé, laissez-le crasher et corrigez le bug au lieu de faire des checks partout pour éviter que ça crashe en masquant le bug.

## LoginController.java

```Java
    private boolean isCredentialPairAccepted(String username, String password) {
        return username == null
                || password == null
                || username.isBlank()
                || password.isBlank()
                || password.length() < 4;
    }
```

- return true quand pas accepté et false quand accepté.
- Le fait que vous forciez un password d'au moins 4 caractères est une règle métier, c'est à mettre dans le modèle.

```Java
    public void onRegisterRequested(String username, String password) {
        if (isCredentialPairAccepted(username, password)) {
            view.showError("Impossible de creer le compte. Verifie les informations.");
            return;
        }

        if (!databaseBugemon.isConfigured()) {
            view.showError("La base Neon n'est pas configuree. Verifie db_url, db_user et db_password.");
            return;
        }

        try {
            if (userDao.findByUsername(username).isPresent()) {
                view.showError("Ce nom d'utilisateur existe deja.");
                return;
            }
            User createdUser = userDao.create(username, password);
            view.showSuccess("Compte cree avec succes. Bienvenue " + username + " !");
            applicationController.completeLogin(createdUser);
        } catch (IllegalStateException e) {
            view.showError("Impossible de creer le compte dans la base de donnees.");
        }
    }
```

- Le contreoller devrait pas avoir autant de logique, il devrait juste dire à votre service bdd que qqn veut s'inscrire avec userame et password, et le service devrait faire tous les checks et retourner un résultat (ou mieux throw une exception).

## BattleEndEvent.java

```Java
public record BattleEndEvent(boolean won) {}

// BattleController.java
    public void handleBattleEnd(boolean won) {
        battleInitialized = false;
        pendingBattleEnd = false;
        pendingLevelUpScreen = false;
        pendingBattleSession = null;
        requireApplicationController().handleBattleFinished(won);
    }
```

## DataLoadingException.java

```Java
public class DataLoadingException extends RuntimeException {
```

- N'extendez pas RunTimeException.

## UserDao.java

- Vous avez même du sql ici.

Essayez d'être constants :

```Java
    public List<Bugemon> getMembers() {
        return Collections.unmodifiableList(members);
    }

    public List<Skill> getSkills() {
        return List.copyOf(skills);
    }
```

## ListTeams.java

```Java
            } catch (IOException e) {
        throw new RuntimeException(e);
            }
                    System.out.println("ListTeams END");
        } catch (SQLException e) {
        e.printStackTrace();
            System.exit(1);
        }
```

## BattleSystem.java

- Vous mettez des messages destinés à la vue dans le controller + il y a même des couleurs définies ici.
- `getActiveBackgroundPath()` devrait pas ête ici non plus.
- Duplication de code `gainPlayerSpecialCharge` et `gainEnemySpecialCharge`.
- L'IA des ennemis ne devrait pas être ici, même si c'est un simple générateur de nombres aléatoires (elle peut se trouver dans un service ou modèle mais faites une classe à part).

```Java
    /**
     * Initializes a new battle session between two teams.
     *
     * @throws IllegalArgumentException if either team is null
     */
    public void setUpBattle(Team playerTeam, Team enemyTeam) throws RuntimeException {
        if (playerTeam == null) {
            throw new IllegalArgumentException("Player team cannot be null");
        }
        if (enemyTeam == null) {
            throw new IllegalArgumentException("Enemy team cannot be null");
        }

        try {
            setupBattleInstances(playerTeam, enemyTeam);

            playerTeam.clearUsedBugemons();
            enemyTeam.clearUsedBugemons();

            activePlayerBugemon = playerTeam.getHealthyBugemon().orElse(null);
            activeEnemyBugemon  = enemyTeam.getHealthyBugemon().orElse(null);

            if (activePlayerBugemon == null) {
                battleOver(false);
                return;
            }
            if (activeEnemyBugemon == null) {
                battleOver(true);
                return;
            }

            playerTeam.addUsedBugemon(activePlayerBugemon);
            enemyTeam.addUsedBugemon(activeEnemyBugemon);
            enterSelectionState();
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }
```

- Le commentaire est pas correct vous throwez une runtimeexception.

## Qualité du code /45 -> 6.5/10

- Architecture MVC 8/10
  - Ok, souvent controllers un peu trop de responsabilités. P.e. accès direct au repository.
- Orienté Objet (encapsulation, responsabilités, ...) 6/10
  - Quelques classes gigantesques
- Qualité du code (exceptions, noms de variables, ) 4/10
  - Gestion d'exceptions pour la plupart toujours mauvaise
  - Check partout si objets null et check des indices pour masquer des potntiels bugs sans les résoudre.
- Commentaires (pertinence, documentation, abondance) 3.5/5
  - Documentez bien toutes les méthodes / classes qui ne sont pas triviales
  - Certains # dans le commentaires n'existent plus (pas mis à jour)
  - Commentaires pas toujours corrects
- Tests 8/10
  - 9 tests failed, 93 passed, 2 ignored. Réglez ça, je vous laisse 8/10 pcq c'est la branche dev et que j'ai pas test sur main.

## Méthodologie /20 -> 7.75/10

- Application XP (temps pris, réévaluation des histoires, démo correcte, discussion avec le client, ...) (8)/10
- Organisation du travail 7.5/10
  - Les tests devraient marcher peu importe la branche
  - J'ai l'impression que vous comminiquez pas assez parce qu'il y a des incohérences dans votre code.

## Total 14.5/20
