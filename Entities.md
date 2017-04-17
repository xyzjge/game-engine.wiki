
### Taking into account how they collide with each other there are four types of entities:

1. SWEPT_SPHERE

    This type of entities are well suited for a character control (ie. an fps player or an enemy)

2. SOLID_DYNAMIC

    This type of entities allow to implement moving solid objects (ie. a door)

3. SOLID_STATIC

    This type of entities allow to load big models (ie. a level, a house inside a level).

4. NONE

    This type of entities allow to implements items that doesn't collide with others entities (ie. pickups)

### Features table:

| Entity type  | Controller (TickHandler) | SweepSphereInAABBHandler | RayHitHandler | Can be added dinamically to the game state | Can be removed dinamically from the game state | AABB dynamic debug | SS dynamic debug
| ------------- | - | - | -------- | - | - | - | - |
| SWEPT_SPHERE  | Y |   | Y (TODO) |   |   |   | Y |
| SOLID_DYNAMIC | Y |   | Y        |   |   |   |   |
| SOLID_STATIC  | N |   |          |   |   |   |   |
| NONE          | Y | Y |          | Y | Y | Y |   |
