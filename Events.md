Welcome to the ColonyGame wiki!
# Events
## collide_start
* args[0]: Fixture (my fixture, the one I own)
* args[1]: Fixture (the other fixture that I collided with)

## collide_end
* args[0]: Fixture (my fixture, the one I own)
* args[1]: Fixture (the other fixture that I collided with)

## entity_created
* args[0]: Entity (The Entity that was created).

## damage
* args[0]: Entity (The Entity that applied damage to me. This could be a bullet/weapon/Entity melee)
* args[1]: float(The amount of damage that the other Entity is trying to apply to me!)