# What is Zenject?
[Zenject](https://github.com/svermeulen/Extenject) is a dependency injection framework built for Unity. It is heavily used in Beat Saber.

You can find more information about it by viewing it's [GitHub repository](https://github.com/svermeulen/Extenject).

# Should I Use Zenject?
Like many decisions in programming... it depends!

* **Case 1**: I have little to no experience with any programming language and Unity.

- - Probably not. You probably shouldn't even be making a mod at your current skill level. You should probably learn more about C# and Unity. It will be incredibly painful trying to make something useful with no experience.

* **Case 2**: I have some experience with programming in C# and or Unity.

- - It ultimately depends on your skill level. If you want your workflow to be easily readable and you're up for a little learning, give Zenject a try!

* **Case 3**: I'm an experienced developer who has ample knowledge of Unity.

- - If you've worked with dependency injection in the past and understand it's benefits, this is a no brainer. If you haven't worked with dependency injection before, you should probably give it a try. It makes programming in object oriented languages robust, easily expandable, more reusable and easily refactorable.

* **Case 4**: I'm an experienced developer who has no experience with Unity.

- - Try to brush up on some Unity specific topics. Using Zenject requires some knowledge of how Unity's component system and behaviour life cycle works. However, you probably will like Zenject if you like the concept of dependency injection.

# Should I use Zenject in MY MOD?
In most circumstances, yes. There are some cases where Zenject would be overkill for extremely simple and small mods. That being said, if your mod is/are going to use/do at least two of the following:
* User Interface
* Changes/interactions in more than one scene
* Gameplay Additions
* Interfacing with an external source (website or program)

Overall, if you want to speed up development time and iteration of your mod, spend more time implementing features and less time with worrying about checks for null objects or if something isn't setup properly, then Zenject is for you.

# Learning Zenject
Learning the basics of Zenject doesn't take that long (I personally spent about an hour and a half in one sitting learning as much as I could and came out much more confident about making stuff with it).

If you don't know, learning how **dependency injection** works is highly recommended. Dependency Injection is a software engineering technique that allows objects to receive the objects it depends on (dependencies). This inverts the flow of control and instead of an object looking for the resources it needs, they're automatically given to them by the system managing those objects (injection).

Here is a quote by John Munsch which summarizes it in a way that almost anyone can understand.

 **Dependency injection for five-year-olds**
 > When you go and get things out of the refrigerator for yourself, you can cause problems. You might leave the door open, you might get something Mommy or Daddy don't want you to have. You might even be looking for something we don't even have or which has expired.


The best way to learn the basics of Zenject is through its own [README](https://github.com/svermeulen/Extenject#introduction) page.

Please keep in mind that this wiki does not contain a **Zenject** tutorial. It contains a tutorial on how to use Zenject with Beat Saber and SiraUtil! That being said... with some Zenject knowledge you can head over to the next part

[Beat Saber's Zenject Hierarchy](https://github.com/Auros/SiraUtil/wiki)