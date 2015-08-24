Welcome to the ColonyGame wiki!

#QuickView
###Entity Events
- "collide_start"
- "collide_end"
- "damage"
- "attacking_group"
- "added_item"
- "removed_item"

###Game Events
- "entity_created"

###Tags
#####Entity tags
- "colonist"
- "animal"
- "boss"
- "alive"
- "resource"
- "humanoid"
- "projectile"
- "building"
- "selectable"
- "main" (used for the main building of the colony)
- "storage" (used for indicating that a building is general storage)
- "equipment" (used for indicating a storage specifically holds equipment)

#####ColliderInfo tags
- "entity"
- "attack_sensor"

# Event System
Events are handled by the EventSystem class and are executed through anonymous functions (Consumer class).
There are currently two types of events:
- **Game events**, not tied to an Entity but rather to some event that happened globally.
- **Entity events**, tied to an Entity.

### Game Events
Game events are events that are not tied to an entity. For example, when an entity is created, an event is fired with the name `"entity_created"`. These events are fired using `EventSystem.notifyGameEvent(String eventName, Object... args)` which will in turn execute any registered events that are tied to that game event. To register an event, use `EventSystem.registerGameEvent(String eventName, Consumer<Object[]> function)`. Here is an example of how to register and notify a game event:

######register
    
    EventSystem.registerGameEvent("entity_created", args -> {
        Entity ent = (Entity)args[0];
        //Do something with the Entity
        ent.name = "I was changed!";
    });

######notify

    EventSystem.notifyGameEvent("entity_created", entityCreated);

### Entity Events
An Entity event is tied to an Entity. The Entity is represented by a unique ID and is placed in the event System using the unique ID. When an Entity event is called, the Entity's ID is referenced and used to fire the event using `EventSystem.notifyEntityEvent(Entity entity, String eventName, Object... args)`. The Object... args allows any number of Object arguments to be used. For instance, `EventSystem.notifyEntityEvent(entity, "damage", damagingEntity, damageAmount)` is used to tell the `entity` that is being damaged by `damagingEntity` for `damageAmount`.

The way to submit events to the system is by using `EventSystem.registerEntityEvent(Entity entity, String eventName, Consumer<Object[]> function)`. The `Consumer<Object[]> function` will have a structure such as 

     Consumer<Object[]> function = args -> {
         Entity ent = (Entity)args[0];
         float damage = (float)args[1];
         //Do something here...
     };

#Events
These are the events currently supported:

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

## added_item
* args[0]: JsonItem (The item definition from Json that was added to the inventory.)
* args[1]: integer (The amount of the item that was added to the inventory.)

## removed_item
* args[0]: JsonItem (The item definition from Json that was removed from the inventory.)
* args[1]: integer (The amount of the item that was removed from the inventory.)

## crafting_job_switched
* args[0]: String (Where it is coming from, ie: 'available'. All choices are 'available', 'inProgress', 'stalled')
* args[1]: String (Where it is going, ie: 'inProgress')
* args[2]: CraftingJob (The actual CraftingJob)

## task_started
* args[0]: Task (the task that was started)

## component_created
* args[0]: Class (The class of the Component)
* args[1]: Component (The actual component)

## component_started
* args[0]: Class (The class of the Component)
* args[1]: Component (The actual component)