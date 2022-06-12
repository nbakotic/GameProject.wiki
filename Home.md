# Welcome to the Game Project wiki!
# WBS
![GameProjectWBS](https://user-images.githubusercontent.com/77853617/164281853-b6b379f2-5759-461d-b3c0-a79b71ae336b.png)
# PERT
![PERTFULL](https://user-images.githubusercontent.com/77853617/164521628-76a2a49d-b6c4-49e0-9d6f-de70ec1fbb83.png)

It is important to note that the duration of tasks is only assumed as we aren't sure how long they will actually take.

# Programming Patterns in Unity
Some useful design patterns for Unity project can be found here: [Unity Programming Patterns](https://github.com/Habrador/Unity-Programming-Patterns).

## Used Patterns
### Singleton
This means that only one instance of a class with this pattern can exist at a time. As the Unity Programming Pattern guide suggests, it should only be used for manager classes. This is the case with out project and the GameManager class which is responsible for loading the level and setting global variables such as connecting the UI to the player (health system).

### Game Loop
This pattern is implemented in Unity as it is used in physics calculations. What it means is that infinite "game loops" should run at the same speed regardless of how fast the machine the game runs on is. This pattern can be seen in Controllers (PlayerController, BatEnemyController, GuardEnemyController) as they use physics to move. 

### Update
Another pattern already implemented by Unity. Handles updating the frames of the game.

### Subclass Sandbox
When there are multiple objects that are similar, but have a different behaviour, it's useful to derive subclasses that inherit from one main class. An example of this is the Weapon script, from which all other weapon types inherit the main shooting functionality but have specific features.

### Component
This pattern is already built-in in Unity. This is one of it's main features - attaching components to a GameObject (such as Colliders, Scripts, Renderers...)

## Patterns that would be useful to implement
### State
In the code complexity analysis, one of the problems was in PlayerController class which checked for many states of the player so it quickly became very complex. The solution to this problem would be using the State pattern, which means that the logic for switching states should be written as a finite state machine.  

### Object Pool
This pattern is useful when many objects in the game are repeatedly being created and destroyed, which has an impact on the performance of the game. An example of this happening in our project can be seen with the Projectile objects, which are created when the player shoots and destroyed upon impact.