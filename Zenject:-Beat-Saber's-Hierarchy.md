This page goes over the general flow of Beat Saber's Zenject setup. I recommend you read it.

If the game versions listed aren't the latest game version, please DM Auros#0001 on Discord or make an issue.

**Applies For**: v1.12.1, v1.12.2

# Global Context: App Scenes
The `GlobalContext` for Beat Saber is handled through the app scenes.

Beat Saber will load the PCInit scene which installs the global bindings for the game.

Anything installed `OnApp` can be accessible in any other base game `Container` from here.

# Menu Context
Beat Saber will load multiple scenes in a stack in order to create the full menu. The `MenuViewControllers` scene is responsible for storing all the view controllers the base game uses, the `MenuEnvironment` scene contains the actual environment of the menu, and `MenuCore` contains all the menu specific management objects. These three scenes all share the same `SceneContext`, thus anything installed into one of these scenes will be available in all of them.

# Game Context
Beat Saber will load multiple scenes in a stack on order to create the full game scene. It will load `Environment`, which is responsible for housing the physical parts of the level. Then it will load `GameplayCore`, which is responsible for housing the management objects for the level. Some examples include the AudioTimeSyncController and ScoreController. Finally, the `GameCore` scene is loaded, which contains stuff like the actual notes, effects, and sabers. They all share the same `SceneContext`, thus anything injected into any of these three scenes are accessible in the one container.