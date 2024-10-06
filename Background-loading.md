
This feature of the engine allow us to load a game level and, at the same time, give some feedback to the user.

The game state that represent the level of the game should inherit from **RunnableAbstractGameState**, and the splash screen should inherit from **BackgroundLoadingSplashScreenGameState**.

The splash screen can update the UI to give some feedback to the user, for example show a text telling the user to wait while the stuff is loaded.

The game level load it's resources, and can communicate with the splash screen to update it (using the pair of methods **acquireDisplayBackground** and **releaseDisplayBackground**). And when it's done loading resources tell the splash screen it's done using the method **finalReleaseDisplayBackground**.

ie)

```
...
acquireDisplayBackground();
loadingGameState.setTextoLibre("Loading static solid objects");
loadSolidStatic();
releaseDisplayBackground();
...
acquireDisplayBackground();
loadingGameState.setTextoLibre("Loading animations");```
loadAnimations();
releaseDisplayBackground();
...
finalReleaseDisplayBackground() ;
```

![backgound-loading](https://github.com/user-attachments/assets/3cb3d5c7-d12a-4750-971b-1dfdbeb455c6)
