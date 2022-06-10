## Guard
Guard is a simple enemy patrolling from one obstacle to another. It detects collisions with colliders on both sides and changes direction on collision. Player is damaged by touching Guard.
## Bat
Bat is a simple enemy that always moves in direction of Player. It deals damage on impact. Bats are also fast. Players are expected to avoid them or destroy them as soon as they can.
## Turret
Turret is immovable enemy. It can also damage Player on impact, but it's main purpose is shooting bullets at Player when Player is near enough. Turret bullets are shot from empty object under Turret's body. Bullets are launched in Player's direction.
## Zombie
This is a quick enemy that follows Player if in range. Zombie can also jump over some objects to get to Player. It has two colliders to detect objects to jump over.