
This page contains guidelines and implementation details pertinent to world content builders.

All builders should be familiar with basic builder commands in _Evennia_. The [Builder Docs](https://github.com/evennia/evennia/wiki/Builder-Docs) page from the _Evennia_ wiki and its contents are the best resource for this.

## File Locations

### Prototype Files

When creating groups of objects with similar characteristics, builders should employ the **spawner** system. The spawner relies on prototype module files, which are located in the `world/content/` directory.

See the [Spawner](https://github.com/evennia/evennia/wiki/Spawner) documentation for more details.

### Build Scripts

We encourage the use of **batchcommand** scripts over **batchcode** scripts to allow all builders to work on world content without needing to know a lot of Python. Build scripts are located in their respective area directories under `world/content`.

See the [Batch Command Processor](https://github.com/evennia/evennia/wiki/Batch%20Command%20Processor) documentation for more details.

## Colors

Builders are encouraged to use color creatively in their content and descriptions. The "bright white" code (`|w`) can be used to highlight text in place of "bold".

The following color conventions have been established for the certain game elements:

* Archetypes - <span style="color:#0ff;">Cyan</span> ( `|c` )
* Traits - <span style="color:#008080;">Dark Cyan / Teal</span> ( `|C` )
* Skills - <span style="color:#800080;">Dark Magenta / Purple</span> ( `|M` )
* Headings - <span style="color:#808000;">Dark Yellow</span> ( `|Y` )
* Damage - <span style="color:#f00;">Red</span> ( `|r` )
* Toughness - <span style="color:#ff0;">Yellow</span> ( `|y` )
* Range - <span style="color:#008000;">Dark Green</span> ( `|G` )

See the _Evennia_ [Color](https://github.com/evennia/evennia/wiki/TextTags#colored-text) documentation for more information on color codes.

## Rooms

### IDs and Zoning

Zones in Ainneve can be composed of multiple build scripts within the **world/content/** directory. Within a given build script, each room should be given a unique ID-alias. Rooms within a script should have a an id made up of a unique string (usually matching the script file's name), a pound sign, and a two-digit number. When using the `@dig` or `@tunnel` commands, builders should include one alias with this format, such as `scriptname#01`. 

Zones are larger areas and are represented using Evennias tagging feature, as described in the Evennia [Zoning system tutorial](https://github.com/evennia/evennia/wiki/Zones). 

The example below shows creation of rooms with ID-aliases. The ID-alias is then used in the `@tag` command.

```
# example using @dig from a build script named 'rp-square.ev'
#
@dig/tel Town Square;rp-square#01 = riverport,limbo
#
# set zone tag
#
@tag rp-square#01 = riverport : zone
#
# example using @tunnel
#
@tunnel n = Along Main Street;main street;rp-square#02
#
# set zone tag
#
@tag rp-square#02 = riverport : zone
#
```

### Details and Time-Based Descriptions

The base room typeclass in Ainneve inherits from the `ExtendedRoom` contributed module. This means that all rooms support the creation of room **details**, as well as descriptions that can vary based on season and time of day. 

In general, when creating a room that has details, it is a good idea to highlight the detail's key within the room description using a different color code. The detail's description is then created with the `@detail` command. Here's a sample batchcommand script:

```
# create and move into the room
#
@dig/tel Test Room = test; limbo
#
# set the room's description
#
@desc 
  Made up of flat gray planes, this room is an empty cube. The room is 
  illuminated by a single, blindingly bright window in the wall to your
  left. To your right, you see a small |wniche|n in the wall.
#
# set a description for the niche
#
@detail niche =
  Within the niche, you see a small glass vase holding a single purple violet.
#
```

If you are interested in using seasonal descriptions, see `help @desc` for more.

### Terrain Types

Each room also has a terrain type which affects the movement cost to characters entering the room. The available terrain types are:

<table>
  <thead>
    <tr><th>Terrain Type Code</th><th>Description</th><th>Movement Cost</th><th>Movement Delay</th></tr>
  </thead>.
  <tbody>
    <tr>
      <td>EASY</td>
      <td>Indoor and flat urban areas, roads, rolling meadows, and sparse forested areas.</td>
      <td>1</td>
      <td>0</td>
    </tr>
    <tr>
      <td>MODERATE</td>
      <td>Moderately steep hills and roadways, and rocky landscapes that require careful footing.</td>
      <td>2</td>
      <td>1</td>
    </tr>
    <tr>
      <td>DIFFICULT</td>
      <td>Steep, mountainous areas or dense forests.</td>
      <td>3</td>
      <td>2</td>
    </tr>
    <tr>
      <td>MUD</td>
      <td>Sticky, muddy, bog-like areas.</td>
      <td>3</td>
      <td>2</td>
    </tr>
    <tr>
      <td>ICE</td>
      <td>Frozen landscapes; tundra.</td>
      <td>3</td>
      <td>2</td>
    </tr>
    <tr>
      <td>QUICKSAND</td>
      <td>Quicksand</td>
      <td>5</td>
      <td>4</td>
    </tr>
    <tr>
      <td>SNOW</td>
      <td>Snow covered terrain.</td>
      <td>4</td>
      <td>3</td>
    </tr>
    <tr>
      <td>VEGETATION</td>
      <td>Heavily overgrown areas.</td>
      <td>2</td>
      <td>1</td>
    </tr>
    <tr>
      <td>THICKET</td>
      <td>Dense, thorny brambles.</td>
      <td>2</td>
      <td>1</td>
    </tr>
    <tr>
      <td>DEEPWATER</td>
      <td>Water too deep to wade through.</td>
      <td>3</td>
      <td>3</td>
    </tr>
  </tbody>
</table>

By default, new rooms are created with the `EASY` terrain type. 

To set the terrain property on the current room, use the `@terrain` command:

```
@terrain = VEGETATION
```

### Range Field
 
The size of a room for the purposes of combat and capacity is represented by the `range_field` property. The size of the range field is stored as a tuple of integers: `(<length>, <width>)`
 
The _length_ and _width_ components of the range field are handled differently it the combat system, with the _length_ property factoring in to ranged attacks, and the _width_ property indicating the number of characters that can pass each other at once in the room. 

This property also determines the room's capacity, which is equal to its `<length>` multiplied by its `<width>`.

By default, new rooms are created with a range field of `(3, 3)`, which results in a capacity of 9 characters.

To set a room's range field, use the `@rangefield` command:

```
@rangefield = (4, 3)
```

# NPC Creation

NPC creation is handled utilizing the '@spawn' command. Available prototypes (see content/prototypes_mobs.py) will be displayed if no definition is given. 

Please see [the Character Creation Manual](https://github.com/openadventure/Open-Adventure/blob/master/secondary_projects/custom_character_creation_manual/custom_character_creation_manual.pdf) for standard NPC definitions. 

##Sample NPC

Please see the following example of a sample NPC. 
```Python
RABBIT = {
    "key":"a rabbit npc",
    "sdesc": "a small rabbit",
    "tag": ["NPC"],
    "typeclass": "typeclasses.characters.NPC",
    "desc": "This is a small, fluffy white rabbit. It is likely harmless",
    "traits": {'STR': 5, 'DEX': 5, 'PER': 5, 'CHA': 5, 'INT': 5, 'VIT': 5,
               'BM': 5, 'WM': 5, 'MAG': 10,
               'REFL': 5, 'FORT': 5, 'WILL': 5, 'ENC': 50,
               'HP': 5, 'MV': 5, 'SP': 5, 'LV': 1, 'ACT': 5,
               'ATKM': 5, 'DEF': 5, 'ATKR': 5, 'PP': 5, 'ATKU': 5},
    "skills": {'escape': 1, 'climb': 1, 'jump': 1,
               'lockpick': 1, 'listen': 1, 'sense': 1,
               'appraise': 1, 'medicine': 1, 'survival': 1,
               'balance': 1, 'sneak': 1, 'throwing': 1,
               'animal': 1, 'barter': 1, 'leadership': 1},
}
```
### Key vs Sdesc 
Both the key and the sdesc are important for NPCs. The key of course will be utilized for admin commands, such as @examine, and searches through the system. The sdesc will be what is displayed to the users and admins in the room. The sdesc is also utilized for say/pose/etc when the npc "does" various things. 

### Tag
The tag is of course utilized for various tags that might need to be utilized for categorization and tracking of NPCs. At this time, all that is required is that "NPC" be within the tags. 

### Typeclass
The typeclass for the vast majority of NPCs will always be typeclasses.characters.NPC
