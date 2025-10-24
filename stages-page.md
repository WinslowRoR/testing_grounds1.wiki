
* [**Enums**](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#enums)
  * [`Stage.ARRAY`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#ARRAY)

* [**Static Methods**](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#static-methods)
  * [`Stage.new`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#new)
  * [`Stage.find`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#find)
  * [`Stage.wrap`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#wrap)

* [**Instance Methods**](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#instance-methods)
  * [`stage:set_index`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#set_index)
  * [`stage:add_room`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#add_room)
  * [`stage:get_room`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#get_room)
  * [`stage:add_interactable`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#add_interactable)
  * [`stage:add_interactable_loop`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#add_interactable_loop)
  * [`stage:clear_interactables`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#clear_interactables)
  * [`stage:add_monster`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#add_monster)
  * [`stage:add_monster_loop`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#add_monster_loop)
  * [`stage:clear_monsters`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#clear_monsters)
  * [`stage:set_log_icon`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#set_log_icon)
  * [`stage:set_log_view_start`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#set_log_view_start)
  * [`stage:set_log_hidden`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#set_log_hidden)
  * [`stage:set_title_screen_properties`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#set_title_screen_properties)

* [**Example**](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#example)

<br><br>

---

## Enums

<a name="ARRAY"></a>
```lua
Stage.ARRAY = {
    namespace                       = 0,
    identifier                      = 1,
    token_name                      = 2,
    token_subname                   = 3,
    spawn_enemies                   = 4,
    spawn_enemies_loop              = 5,
    spawn_interactables             = 6,
    spawn_interactables_loop        = 7,
    spawn_interactable_rarity       = 8,
    interactable_spawn_points       = 9,
    allow_mountain_shrine_spawn     = 10,
    classic_variant_count           = 11,
    is_new_stage                    = 12,
    room_list                       = 13,
    music_id                        = 14,
    teleporter_index                = 15,
    populate_biome_properties       = 16,
    log_id                          = 17
}
```

<br><br>

---

## Static Methods

<a name="new"></a>
```lua
Stage.new(namespace, identifier, [no_log]) -> Stage object
```

Creates a new stage with the given namespace and identifier if it does not already exist.  
Returns the new Stage object, or the existing one if it already exists.  

A stage contains a collection of rooms (i.e., variants).  
By default, new stages have no rooms in them, which must be added with [`add_room`](https://github.com/ReturnsAPI/RoRR_Modding_Toolkit/wiki/Stage#add_room).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace for the stage. |
| `identifier`  | string   | The identifier for the stage. |
| `[no_log]`    | bool     | If `true`, an environment log will not be created. <br>`false` by default.

<br><br>

<a name="find"></a>
```lua
Stage.find(namespace, [identifier]) -> Stage object
```

Returns a Stage object of the stage to search for.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `namespace`   | string   | The namespace the stage is in. <br>Alternatively, you can provide both arguments as one (e.g., `ror-skyMeadow`). |
| `[identifier]` | string  | The identifier of the stage. <br>Optional if provided in `namespace` already. |

<br><br>

<a name="wrap"></a>
```lua
Stage.wrap(stage_id) -> Stage object
```

Returns a Stage object from the given stage ID.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `stage_id`    | number   | The stage ID.   |

<br><br>

---

## Instance Methods

<a name="set_index"></a>
```lua
stage:set_index([...]) -> nil
```

Sets the stage number (progression order) for the stage (starting from `1`), removing its previous ones.  
You can add this stage to multiple indices.  
If called without arguments, it will be removed from the progression order.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[...]`       | number(s) or table | A variable amount of indices to set. <br>Alternatively, a table containing them can be provided. <br>Removes stage from progression if called without arguments. |

<br><br>

<a name="add_room"></a>
```lua
stage:add_room(...) -> nil
```

Adds a new room(s) to the stage, and adds it as a variant to the environment log (if applicable).  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | string(s) or table | A variable amount of `.rorlvl` paths. <br>Alternatively, a table containing them can be provided. |

**Example(s):**
```lua
stage:add_room(
    "data/stages/hiveCluster_1.rorlvl",
    "data/stages/skyMeadow_2.rorlvl"
)
```

<br><br>

<a name="get_room"></a>
```lua
stage:get_room(variant) -> number
```

Returns the room ID of the specified variant.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `variant`     | number   | The stage variant to get the room of. <br>Starts from `1`. |

<br><br>

<a name="add_interactable"></a>
```lua
stage:add_interactable(...) -> nil
```

Adds the interactable card(s) to the stage's spawn pool.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | Card ID(s), Card string identifier(s), <br>Interactable_Card object(s), table | A variable amount of cards to add. <br>Alternatively, a table containing them can be provided. |

**Example(s):**
```lua
-- Variable arguments
stage:add_interactable(
    3,                                       -- Card ID
    "chest1",                                -- Card string identifiers
    "ror-shrine1",                           -- With "ror-" namespace prefix
    Interactable_Card.find("ror-drone2")     -- Interactable_Card object
)

-- Table
local ints = {"chest1", "chest2"}
stage:add_interactable(ints)
```

**List of all available Interactables in the game**

| **Interactable** | **Internal Name** |
| ------------- | -------- |
| Small Chest         | chest1 |
| Large Chest | chest2
| Item Shop Roullete | chest4
| Golden/Legendary Chest | chest5
| Small Chest (Damage Category) | chestDamage1
| Large Chest (Damage Category)| chestDamage2
| Small Chest (Healing Category)| chestHealing1
| Large Chest (Healing Category)| chestHealing2
| Small Chest (Utility Category)| chestUtility1
| Large Chest (Utility Category)| chestUtility2
| Small Barrel | barrel1
| Large Barrel | barrel2
| Golden/Keycard Barrel | barrel3
| Strange Battery Pot | barrel4
| Equipment Barrel | barrelEquipment
| Equipment Activator | equipmentActivator
| Golem Shrine | shrine1
| Blood Shrine | shrine2
| Imp Shrine | shrine3
| Imp Overlord Shrine | shrine3S
| Rock Shrine | shrine4
| Providence Shrine | shrine5
| UNUSED Temporary Item Shrine | shrine6
| UNUSED Empower Shrine | shrineEmpower
| Mountain Shrine | shrineMountain
| Mountain Shrine (Prestige Artifact) | shrineMountainS
| Gunner Drone | drone1
| Attack Drone | drone2
| Missile Drone | drone3
| Healing Drone | drone4
| Laser Drone | drone5
| Flame Drone | drone6
| Medical Drone | drone7
| Upgraded Laser Drone | drone8
| Upgraded Missile Drone | drone9
| Upgraded Flame Drone | drone10
| Golem Drone | droneGolem
| Jelly Drone | droneJelly
| Drone Upgrader | droneUpgrader
| Drone Recycler | droneRecycler
| Item Shop (White) | shop1
| Item Shop (Green) | shop2
| Item Shop (Equipment) | shopEquipment
| Temporary Item Vendor | vendor

<br><br>

<a name="add_interactable_loop"></a>
```lua
stage:add_interactable_loop(...) -> nil
```

Adds the interactable card(s) to the stage's post-loop spawn pool.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | Card ID(s), Card string identifier(s), <br>Interactable_Card object(s), table | A variable amount of cards to add. <br>Alternatively, a table containing them can be provided. |

<br><br>

<a name="clear_interactables"></a>
```lua
stage:clear_interactables([loop]) -> nil
```

Removes all interactable cards from the stage's spawn pool.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[loop]`      | bool     | If `true`, will clear the loop spawn pool instead. |

<br><br>

<a name="add_monster"></a>
```lua
stage:add_monster(...) -> nil
```

Adds the monster card(s) to the stage's spawn pool.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | Card ID(s), Card string identifier(s), <br>Monster_Card object(s), table | A variable amount of cards to add. <br>Alternatively, a table containing them can be provided. |

**List of all available Enemies in the game**

|  **Enemy**  |  **Internal Name**  |
| ------------- | -------- |
| Lemurian | lemurian
| Stone Golem | golem
| Snow Golem | snowGolem
| Shining Golem | shiningGolem
| Jellyfish | jellyfish
| Lesser Wisp | wisp
| Greater Wisp | greaterWisp
| Colossus | colossus
| Wandering Vagrant | wanderingVagrant
| Magma Worm | magmaWorm
| Sand Crab | crab
| Imp | imp
| Mushrum | mushrum
| Ancient Wisp | ancientWisp
| Bighorn Bison | bison
| Clay Man | clayMan 
| Mechanical Spider | spider
| Evolved Lemurian | evolvedLemurian
| Toxic Beast | toxicBeast
| Cremator | cremator
| Child | child
| Parent | parent
| Archer Bug | archerBug
| Scavenger | scavenger
| Temple Guard | templeGuard
| Imp Overlord | impOverlord
| Elder Lemurian | elderLemurian
| Spitter | spitter
| Gup | gup
| Archaic Wisp | archaicWisp
| Young Vagrant | youngVagrant
| Whorl | whorl
| Ifrit | ifrit
| Macrobe | macrobe
| Trokk | trokk
| Lemurian Cavalry | lemrider
| Swift | swift
| Macrobic Predator | macroPredator
| Lynx Totem | lynxTribe
| Tuber | tuber
| Bramble | bramble
| UNUSED Tardigrade | tardigrade

<br><br>

<a name="add_monster_loop"></a>
```lua
stage:add_monster_loop(...) -> nil
```

Adds the monster card(s) to the stage's post-loop spawn pool.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `...`         | Card ID(s), Card string identifier(s), <br>Monster_Card object(s), table | A variable amount of cards to add. <br>Alternatively, a table containing them can be provided. |

<br><br>

<a name="clear_monsters"></a>
```lua
stage:clear_monsters([loop]) -> nil
```

Removes all monster cards from the stage's spawn pool.  

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `[loop]`      | bool     | If `true`, will clear the loop spawn pool instead. |

<br><br>

<a name="set_log_icon"></a>
```lua
stage:set_log_icon(sprite) -> nil
```

Changes the sprite used for the small icon in Logbook (163px x 68px).

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `sprite`      | sprite   | The sprite to use (163px x 68px). |

<br><br>

<a name="set_log_view_start"></a>
```lua
stage:set_log_view_start(x, y) -> nil
```

Sets the initial position of the freecam view in the Logbook.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `x`           | number   | The initial x position. |
| `y`           | number   | The initial y position. |

<br><br>

<a name="set_log_hidden"></a>
```lua
stage:set_log_hidden(bool) -> nil
```

Sets whether or not the log is hidden in Logbook until picked up.  
`false` by default.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `bool`        | bool     | `true` - The log is hidden until picked up. <br>`false` - The log is not hidden.

<br><br>

<a name="set_title_screen_properties"></a>
```lua
stage:set_title_screen_properties(ground_strip, [obj_sprites], [force_draw_depth]) -> nil
```

Sets the properties of the mini-planet on the title screen.

**Parameters:**  
| **Parameter** | **Type** | **Description** |
| ------------- | -------- | --------------- |
| `ground_strip` | sprite  | The sprite to use for the planet's ground (64px x 393px).
| `[obj_sprites]` | table  | A table of sprite IDs for the randomly placed objects on the planet. <br>If `nil`, uses the default set.
| `[force_draw_depth]` | table | A table of sprite IDs. <br>Any IDs in here that are also in `obj_sprites` will be <br>rendered in front of the planet instead of behind.

<br><br>

---

## Example

The example I used for testing purposes.

```lua
local stage = Stage.new("myMod", "myStage")

stage:set_index(1, 4)    -- Adds the stage as a Stage 1 and a Stage 4
stage:add_room(
    "data/stages/hiveCluster_1.rorlvl",
    "data/stages/skyMeadow_2.rorlvl"
)
stage:add_interactable(
    3,
    "chest1",
    "ror-shrine1",
    Interactable_Card.find("ror-drone2")
)
stage:add_monster(
    "lemurian"
)

stage:set_log_icon(gm.constants.sLizardJump)    -- This is a nonsensical icon lol
stage:set_log_view_start(1000, 1000)
stage:set_title_screen_properties(
    gm.constants.sGroundStripHiveCluster,
    { gm.constants.sLizardJump },
    { gm.constants.sLizardJump }    -- Will render in front
)
```