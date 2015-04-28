Welcome to the ColonyGame wiki!
# Event System
Events are handled by the EventSystem class and are executed through anonymous functions (Consumer class).
There are currently two types of events:
- **Game events**, not tied to an Entity but rather to some event that happened globablly.
- **Entity events**, tied to an Entity.

##### Game Events
Some examples of game events are loading a screen (main menu, world screen), the map finished generating, creating an Entity, destroying an Entity.

##### Entity Events
An Entity event is tied to an Entity. The Entity is represented by a unique ID and is placed in the Event System using the unique ID. When an Entity event is called, the Entity's ID is referenced and used to fire the event using `EventSystem.notifyEntityEvent(Entity entity, String eventName, Object... args)`. The Object... args allows any number of Object arguments to be used. For instance, `EventSystem.notifyEntityEvent(entity, "damage", damagingEntity, damageAmount)` is used to tell the `entity` that is being damaged by `damagingEntity` for `damageAmount`.

The way to submit events to the system is by using `EventSystem.registerEntityEvent(Entity entity, String eventName, Consumer<Object[]> function)`. The `Consumer<Object[]> function` structure will have a structure such as 
`function = args -> {
    Entity ent = args
}

#Events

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