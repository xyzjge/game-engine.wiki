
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

| Entity type                                    | SWEPT_SPHERE | SOLID_DYNAMIC | SOLID_STATIC | NONE |
| ---------------------------------------------- | :----------: | :-----------: | :----------: | :--: |
| Controller (TickHandler)                       | Y            | Y             | N            | Y    |
| SweepSphereInAABBHandler                       |              |               |              | Y    |
| RayHitHandler                                  | Y (TODO)     | Y             | N            |      |
| Can be added dinamically to the game state     |              |               | N            | Y    |
| Can be removed dinamically from the game state |              |               | N            | Y    |
| AABB dynamic debug                             |              |               |              | Y    |
| SS dynamic debug                               | Y            |               |              |      |
| Can be dynamically moved                       | Y            | Y             | N            | Y    |
| Can be dynamically rotated                     |              | Only in Y axe | N            | Y    |
| Can be dynamically scaled                      |              |               |              | Y    |

Las entidades nacen mirando a z=1

Avanzan hacia +z y retroceden hacia -z

Strafe left hacia +x y strafe right hacia -x

Al incrementar la rotacion en Y giran en sentido antihorario

[[Home|Home]] 
