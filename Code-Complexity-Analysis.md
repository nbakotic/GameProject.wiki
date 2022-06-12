# Analysis of The Project Using Visual Studio Code Metrics
Date updated: June 12th 2022
The analysis is done using this [example](https://www.c-sharpcorner.com/article/measure-your-code-using-code-metrics/).

The result of Code Metrics analysis on Visual Studio:
![Screenshot (1153)](https://user-images.githubusercontent.com/77853617/173245028-b6a129df-e463-4de3-9e79-39318bbb0f73.png)

## Maintainability Index
![Screenshot (1154)](https://user-images.githubusercontent.com/77853617/173244611-63613904-1393-4113-af51-577ca5e32f07.png)

Looking at our code metrics results, it appears that our code is very maintainable, the lowest score being 54 in LevelGeneration script.

## Cyclomatic Complexity
![Screenshot (1155)](https://user-images.githubusercontent.com/77853617/173244715-f0d7f27f-0e93-4441-bbf6-9f80ea792241.png)

When it comes to cyclomatic complexity, most of the scripts are simple. A few scripts have moderate risk (HealthSystem, LevelGeneration, PlayerWSwitch and Sniper), however the most critical one is PlayerController with cyclomatic complextiy score of 76. This is because the player class checks for many conditions to determine what code should be executed. The image below shows complexity of the methods withing PlayerController script. 

![Screenshot (1156)](https://user-images.githubusercontent.com/77853617/173245343-8a78211e-331e-42d8-8b73-7995e18e3508.png)

It can be seen that most of the complexity is within Update and FixedUpdate where many conditions are being checked and therefore there are many ways code execution can flow.
One possible solution would be to refactor the code of these two methods by creating separate methods that would handle decision logic.

## Depth of Inheritance
Looking at our analysis, it appears that most of our scripts have very deep inheritance. This is because all of these scripts (apart from HealthSystem and HealthSystemTests) inherit from MonoBehaviour, which is a complex base Unity class required for game projects to work. There isn't much that can be done except creating generic classes (in our project Health System is an example), but they will still need to be attached to scripts with MonoBehaviour to be usable in the game.

## Class Coupling
![Screenshot (1158)](https://user-images.githubusercontent.com/77853617/173246156-98a0357c-05d0-4b65-812b-c5f2edaf3409.png)

Although a few of our scripts have moderate dependencies, they are still on the lower side, apart from the PlayerController script, but they are still not critical.

## Lines of Code
![Screenshot (1161)](https://user-images.githubusercontent.com/77853617/173246403-61b78e7d-0f79-4374-b44d-a74f781a0500.png)

When it comes to lines of code, several scripts have moderate complexity, but a few are very complex, most notably PlayerController and LevelGeneration, just as it was anticipated. 
The image below shows methods of PlayerController script, which is the most complex according to the analysis.
![Screenshot (1156)](https://user-images.githubusercontent.com/77853617/173246579-98b8630c-b100-4e58-9d90-fae944595252.png)

It appears that most of the code is within FixedUpdate method and OnDrawGizmos method (used to check collisions). As previously mentioned, the only solution is to extract the logic from these methods into separate methods. However, OnDrawGizmos has a specific job (collision checking) and we believe it is easy to understand as it is and extracting the logic would make it less intuitive.

The image below shows the entire LevelGeneration script.
![Screenshot (1159)](https://user-images.githubusercontent.com/77853617/173246748-97de821b-24ec-41a4-ad40-6502b613c318.png)

It appears that all of the complexity of this script is caused inside the Move method. This method is extremely complex, with many branching options. Maintainability also appears to be significantly lower and cyclomatic complexity higher than the rest of the project. This method should be refactored, for example the logic for checking how many times the generation moved down could be it's own method.

## Conclusion
While majority of the project is fairly maintainable and simple, the scripts we anticipated would be complex (see Issue #54) really turned out to have problems, most notably LevelGeneration with extremely complex Move method and PlayerController with a lot of logic inside FixedUpdate method. These methods should be refactored to make them less complex, which could also make them easier to understand.
