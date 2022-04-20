# Problems and Bugs
This page is dedicated to documenting the most notable problems we encountered during development, how we solved, or why we decided not to solve them.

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

## Weapon System
### GameObject Multiplication
### Player and Bullet Collision