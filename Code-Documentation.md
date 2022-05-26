# How Level Generation Works
The basic idea of the level generation is to create a level that consists of 16 smaller rooms in a 4x4 grid. These rooms will be randomly picked out from an array of objects. The level will begin in the first room that is generated in the first row and end in the first room generated in the last row, thus the script will ensure that there is always a critical path from the starting position to the end of the level. Then the rest of the level will be filled out with random rooms. Because the code is documented within the scripts themselves, this wiki will focus on how this was achieved from a problem-solving perspective. 

## Prefabs
### Spawn Point
This is the most fundamental game object of random generation. This is an empty object, but has `SpawnObject` script is attached to it, which provides it with an array that can be filled out with random objects you wish to spawn. Each spawn point in the scene is unique, apart from the script itself, which means different spawn points can spawn different objects.
### Room
Rooms are empty objects with a box collider that consist of Spawn Points. Spawn Points are children of the Room object. The rooms in this project are 10 units wide and high.
`RoomType` script is attached to all room prefabs. There are four main room types, named by sides where they have an opening: 
* Left-Right (0)
* Left-Right-Down (1)
* Left-Right-Up (2)
* Left-Right-Down-Up (3)
Pay attention to the numbers in the brackets as they are used to identify the room type in the `RoomType` script. When you are creating new room object to be placed into a room template, make sure to assign the correct type to it.
### Border
An empty object that consists of square sprites with a box collider (to prevent the player from leaving the border). The sprites are children of the object. This object is used as a template or guide for building scenes and keeping the player in a limited area.
### Level Generation
This is an empty object that has `LevelGeneration` attached to it.
### Room Spawn Points
This is an empty object that consists of 16 'Pose' game objects laid out in a 4x4 grid. They fit inside the 'Border' object. `SpawnRooms` script is attached to all 'Pose' game objects. They are used as positions the level generation will reference for spawning rooms. 
### XRoomTemplate
X refers to the room type. Check 'Room' prefab for what types there are. There are four room templates. They have the `SpawnObject` script attached to them (like 'Spawn Points'), which provides them with an array for several variations of the same room type.


## Scripts
### SpawnObject
This script has an array of GameObjects. When the game starts, the script will choose a random number from 0 to the length of the array inside it, take object of that index from the array and turn it into a GameObject instance. This instance will be spawned in the current position as a child of a parent object. This is done to keep the scene clean and have single generated objects associated with the whole sections, for example all spawnable objects are considered a part of a room.
### Room Type
This script is placed onto all room prefabs. It will destroy room objects when the detected type is incorrect.
### SpawnRooms
This script is attached to all 'Pose' game objects. It detects whether a room exists on the current position. If it does, it won't do anything, but if it doesn't, it will spawn a room in the current position. After that is done, the GameObject (Pose) will be destroyed to prevent infinite room spawning.

### Level Generation
This script is attached to the Level Generation object and it is used for spawning rooms into the level.
To begin level generation, four of the 'Pose' game objects, the ones in the top row, have to be placed into the Starting Positions array that is a part of this script. Also, four room templates (look at 'Room' and 'XRoomTemplate' prefabs) will be placed into the Rooms Array. They have to be placed in the order they're written for 'Room' prefab because it determines their type.
When the game starts, a random number from 0 to the number of starting positions will be generated. A room with left and right openings will be instantiated in the current position.
 
A random number from 1 to 5 will be generated and stored in an int variable "Generation Direction". Generation can move left, right or down, left and right directions are favored so they are assigned to 1-2 and 3-4 respectively, while down is assigned only to 5. This is done to increase the chance of longer levels rather than having purely vertical levels that could be easily beaten. Update function in this script will only move the generation and decrement the time between movements.

The Move function first checks for the direction to move the Level Generation object in, but also checks whether Level Generation object reached the borders (aka. maxX or minX values). If it did, generation will move down. If right or left directions are chosen, it will move in the respective direction (via a vector transform of current position and move amount, this project uses move amount 10 because rooms are 10x10 units big). To prevent rooms from spawning over each other, the script will assign new value to "Generation Direction" within the condition. If generation is moving right, another if statement will eliminate options 3 and 4 which are to move left, and it it is moving left, "Generation Direction" will be assigned numbers from 3 to 5. Also, these functions will reset the counter for how many times the generation moved down.
If generation is moving down, first the down counter variable will be incremented. The script will check whether the lower bound (minY) was reached. If it was, the generation will stop. Otherwise, a collider will be created that will check what kind of room was generated. If down counter is equal or greater than 2, the current room will be destroyed and replaced with one that has openings on all sides. Else, the room will also be destroyed, but replaced with one that has an opening on bottom. After that, generation will move down and a new room that has a top opening (types 3 or 4) will be generated. From there, generation will be able to move in all 3 directions again.

# How to Create Levels
## New rooms
Because room types are placed inside their respective room templates, make sure to place newly created rooms of type X into the XRoomTemplate.
Steps:
1. drag the prefab of the room type you want to edit into the scene
2. select the spawn points from inside the room and duplicate them (Ctrl + D), move them where you desire (for snappy movement, hold Ctrl)
3. because each spawn point is unique, you can add any object you want inside the array for spawning objects (it can be anything, from empty object to custom made objects)
4. when you are satisfied with the new room, turn it into a prefab and name it XNumber, where X is the room type and Number is the number of the rooms that currently exist (example: LR01, LRDU02...), so they're easier to organise

## Chunks
Chunks are a group of objects treated as a whole, usually referring to a larger section of the terrain, but it can include anything else.
Steps:
1. create new empty object
2. put desired number of spawn points as children of the object and fill the arrays with objects you want to spawn
3. turn the parent object (empty) into a prefab and name it appropriately
4. delete the original object from the scene
5. if you want to spawn the chunk object, you only need one spawn point and you can put the chunk object inside it's array