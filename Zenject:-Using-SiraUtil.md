So, you finally know everything you need to know. Now it's time to learn about SiraUtil's Zenjector system.

Before moving on, you should have a decent understanding of Dependency Injection and Zenject.

If you get lost at any point, DM Auros#0001 (I will gladly assist you)


***
# The Zenjector

The `Zenjector` is a system in SiraUtil which allows modders to easily hook into Beat Saber's Zenject contexts. It simplifies plugin logic and allows you to ensure that your objects are being created when they're supposed to (compared to you manually having to detect scene changes, different environment variables, creating the objects yourself, then shadily fetching any objects that you might depend on). It also automatically handles object cleanup.

An instance of the `Zenjector` is accessible through BSIPA's [PluginInitInjector](https://bsmg.github.io/BeatSaber-IPA-Reloaded/api/IPA.Loader.PluginInitInjector.html). Similar to how you would get an instance of a BSIPA `Config` or a BSIPA `Logger`, you can request a `Zenjector`.

```cs
using IPA.Loader;
using SiraUtil.Zenject;
using IPALogger = IPA.Logging.Logger;

[Plugin(RuntimeOptions.DynamicInit)]
public class Plugin
{
    [Init]
    public Plugin(IPALogger logger, Zenjector zenjector)
    {
        // Do stuff
    }
}
```
If SiraUtil is installed, you will receive a zenjector instance for you to manipulate. 99% of the time you don't even need to store this in a variable, you can do all the work inside your `Init` plugin.

# The InstallBuilder
Let's talk about the `InstallBuilder`, a flexible and extensible part of the `Zenjector` system. It allows you to configure your `Installer`s and manipulate more properties in Zenject.

Suppose you want to install your `Installer` into the Project/App context. This is how.

```cs
[Init]
public Plugin(..., Zenjector zenjector)
{
    zenjector.OnApp<YourModsAppInstaller>();
}
```
That's it. Everything else will be handled by SiraUtil. If your plugin is disabled, SiraUtil won't install anything registered in your instance of the `Zenjector` unless explicitly specified.

## Installers With Parameters
One of the main things that Dependency Injection fixes is the need for static references. Zenject has a [parameter system for installers](https://github.com/svermeulen/Extenject#runtime-parameters-for-installers) so you don't have to create a static reference to install stuff in your initial installer. This is how you can use it in SiraUtil.

```cs
using SiraUtil.Zenject;
using IPA.Config.Stores;
using Conf = IPA.Config.Config;

[Init]
public Plugin(Conf conf, Zenjector zenjector)
{
    // You create your BSIPA config, and now you want to give it to your initial installer for it to be binded in the container.
    var config = conf.Generated<Config>();

    zenjector.OnApp<YourModsAppInstaller>().WithParameters(config);
}
```

```cs
using Zenject;

// You can add more parameters by adding more types to the inherited Installer (if you wanted a logger to be a parameter too, you can do <Config, Logger, YourModsAppInstaller>
internal class YourModsAppInstaller : Installer<Config, YourModsAppInstaller>
{
    private readonly Config _config;

    internal YourModsAppInstaller(Config config)
    {
        _config = config;
    }

    public void InstallBindings()
    {
        Container.BindInstance(_config).AsSingle();
    }
}
```

```cs
public class Config
{
    public virtual string YourSetting { get; set; }
}
```

## Short Circuits

Short Circuiting allows you to prevent your installer from being installed if something else is being installed at the same time. You can use this to prevent your mod from doing anything in Multiplayer or the Tutorial, or whatever! (You might want your mod to not be active in a specific mode or that mode does not have a dependency injected that you need.
```cs
[Init]
public Plugin(..., Zenjector zenjector)
{
    zenjector.OnApp<YourModsAppInstaller>().ShortCircuitForMultiplayer();
    // OR
    // -> The short circuiter will scan the context for anything other installers being installed and transition setup data.
    zenjector.OnApp<YourModsAppInstaller>().ShortCircuitFor<MultiplayerLevelScenesTransitionSetupDataSO>();
    // OR
    zenjector.OnApp<YourModsAppInstaller>().ShortCircuitFor<MultiplayerCoreInstaller>();
}
```

## Exposers
Some objects in Beat Saber have their dependencies injected but aren't available in the container and not installed in any of the base game's installers. This means that the object is an injectable monobehaviour. If you want an object in this injectable pool, SiraUtil has a built in method for that.

First off, in order to find if something is an injectable monobehaviour, you can use a tool like the RuntimeUnityEditor to analyze the `SceneDecoratorContext`s of a scene and look through the injectable list. Another way you can detect if something is an injectable monobehaviour is using a tool like `dnSpy` and finding a class which receives injection through the `Inject` attribute but is also not `Used By` any other object.

The Exposer system will only work if injectable monobehaviour is unique.

```cs
[Init]
public Plugin(..., Zenjector zenjector)
{
    zenjector.OnGame<YourModsGameInstaller>().Expose<SaberClashEffect>();
    // Now the SaberClashEffect is accessible in the container
}
```