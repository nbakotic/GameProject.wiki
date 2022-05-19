# Problems and Bugs
This page is dedicated to documenting the most notable problems we encountered during development, how we solved them or why we decided not to solve them.

## Unity 
### Meta File Handling
The .meta files in Unity are used to tell the engine how folder structures are organized, where certain files are located etc.
These files are often a cause of conflicts if a contributor deletes or adds extra folders to their project. 
**These changes should be brought up during the development so everyone on the project can make appropriate changes to avoid conflicts.**

### Animator Version Bug
It appears that the version of Unity used for the project (2020.3.32f1) has a bug in the Animator which only allows developers to create a single transition from animation states. This is not the intended behavior of the animator. 

The suggested solution for this issue is to switch to a different Unity version, but this could interfere with functionality of the rest of the project and has to be tested before implementing the solution. 

## Player Controller 
Problems encountered during development and testing of the Player movement script.
### Unresponsive Jump Controls
The first version of jump function was checking whether the player is grounded to allow them to jump:
 
`private bool _canJump => Input.GetButtonDown("Jump") && _onGround;`

The problem with this approach is that the controls feel unresponsive when the player tries to jump from an edge of a platform or just after landing. The controller would register that input as invalid because the player pressed the jump button milliseconds too late after leaving the platform or too soon before landing, while the players themselves can't perceive such small time frames.  
The solution to this problem was implementing "hang" variables `_hangTime, hangTimeCounter` to fix edge jumps and "jump buffer" `_jumpBufferLength, _jumpBufferCounter` to fix jumping just after landing.
Variable `_hangTime` defines how long can a player still jump after leaving the ground and can be adjusted from within Unity for best experience. While the player is grounded, `_hangTimeCounter` is set to `_hangTime`, but as soon as the player leaves the ground, it starts decrementing. Once the player jumps, `_hangTimeCounter` is set to zero to prevent multiple jumps.
Variable `_jumpBufferLength` defines how early can a player press the jump button for it to be registered as a valid input when the player lands. When the jump button is pressed, `_jumpBufferCounter` is set to `_jumpBufferLength` and then begins to decrement. If the player lands within the length of jump buffer, the jump will be registered and the player will jump. When the player jumps, `_jumpBufferCounter` will be set to zero to prevent multiple jumps.
The condition for jumping had to be changed to look for these variables rather than whether the player is grounded.

`private bool _canJump => _jumpBufferCounter > 0 && (_hangTimeCounter > 0f || _onWall);`

### Slide Move Collider
The slide move requires changing the collision parameters. They have to be scaled down vertically, as well as moved down. With several raycast parameters and colliers, scaling each parameter separately is a time-consuming undertaking.
## Weapon System
### GameObject Multiplication
Since the approach used for creating the projectiles for the weapon system was spawning a GameObject with Rigodbody2D component, an issue that occurs is that the scene is quickly filled with many projectiles. This takes up unnecessary space in the scene, but also takes up memory. While this is not a problem during the testing phase, it can cause memory problems once the game grows in complexity.
### Player and Projectile Collision
Upon play-testing the weapon system, we noticed that when the player jumps on top of the projectile, they can no longer jump. This is because the player jump function checks for ground layer, and the projectiles make the player stand just enough above the ground for the colliders not to register it.

Both of these issues were fixed by making it so projectiles despawn when they collide with anything. A script was created which contains this function which is triggered by the engine whenever the projectile hits another collidable object. 
```
void OnCollisionEnter2D(Collision2D collision)
{
    Destroy(gameObject);
}
```

Instead of making it hardcoded, an option was added to toggle this behavior in case we don't want them to despawn on impact. A good example would a grenade launcher, whose projectile could then bounce and its explosion would be triggered by a timer instead.