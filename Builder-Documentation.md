
This page contains guidelines and implementation details pertinent to world content builders.

## Colors

Builders are encouraged to use color creatively in their content and descriptions. The "bright white" code (`|w`) can be used to highlight text in bold.

The following color conventions have been established for the following game elements:

* Archetypes - <span style="color:#0ff;">Cyan</span> ( `|c` )
* Traits - <span style="color:#008080;">Dark Cyan / Teal</span> ( `|C` )
* Skills - <span style="color:#800080;">Dark Magenta / Purple</span> ( `|M` )
* Headings - <span style="color:#808000;">Dark Yellow</span> ( `|Y` )
* Damage - <span style="color:#f00;">Red</span> ( `|r` )
* Toughness - <span style="color:#ff0;">Yellow</span> ( `|y` )
* Range - <span style="color:#008000;">Dark Green</span> ( `|G` )

## Rooms

### IDs and Zoning

Zones in Ainneve are handled in two ways, both within the room's unique ID-alias and with tags. Each room within a zone should have an assigned a two-digit numeric ID, and when using the `@dig` or `@tunnel` commands, builders should include one alias in the format `zonename#01` where the ID is 01. 

All rooms in a zone should also be tagged with the zone as described in the Evennia [Zoning system tutorial](https://github.com/evennia/evennia/wiki/Zones). The ID-alias can then be used in the `@tag` command.

```
# @dig example
#
@dig/tel Town Square;square;riverport#01 = portal to riverport;portal;riverport,portal to limbo;portal;limbo
#
# set zone tag
#
@tag riverport#01 = riverport : zone
#
# @tunnel example
#
@tunnel n = Along Main Street;main street;riverport#02
#
# set zone tag
#
@tag riverport#02 = riverport : zone
#
```

### Details and Time-Based Descriptions

The base room typeclass in Ainneve is based on the `ExtendedRoom` contributed module. This means that all rooms support the creation of room **details**, as well as descriptions that can vary based on season and time of day. 

In general, when creating a room that has details, it is a good idea to highlight the detail's key within the room description using a different color code. The detail's description is then created with the `@detail` command. Here's a sample batchcommand script:

```
# create the room
#
@dig Test Room = test; limbo
#
# move into the room
#
test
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
    <tr><th>Terrain Type Code</th><th>Description</th><th>Movement Cost</th></tr>
  </thead>.
  <tbody>
    <tr>
      <td>EASY</td>
      <td>Indoor and flat urban areas, roads, rolling meadows, and sparse forested areas.</td>
      <td>1</td>
    </tr>
    <tr>
      <td>MODERATE</td>
      <td>Moderately steep hills and roadways, and rocky landscapes that require careful footing.</td>
      <td>2</td>
    </tr>
    <tr>
      <td>DIFFICULT</td>
      <td>Steep, mountainous areas or dense forests.</td>
      <td>3</td>
    </tr>
    <tr>
      <td>MUD</td>
      <td>Sticky, muddy, bog-like areas.</td>
      <td>3</td>
    </tr>
    <tr>
      <td>ICE</td>
      <td>Frozen landscapes; tundra.</td>
      <td>3</td>
    </tr>
    <tr>
      <td>QUICKSAND</td>
      <td>Quicksand</td>
      <td>5</td>
    </tr>
    <tr>
      <td>SNOW</td>
      <td>Snow covered terrain.</td>
      <td>4</td>
    </tr>
    <tr>
      <td>VEGETATION</td>
      <td>Heavily overgrown areas.</td>
      <td>2</td>
    </tr>
    <tr>
      <td>THICKET</td>
      <td>Dense, thorny brambles.</td>
      <td>2</td>
    </tr>
    <tr>
      <td>DEEPWATER</td>
      <td>Water too deep to wade through.</td>
      <td>3</td>
    </tr>
  </tbody>
</table>

To set the terrain property on the current room, use the `@set` command:

```
> @set here/terrain = 'VEGETATION'
```

### Range Field
 
The size of a room for the purposes of combat and capacity is represented by the `range_field` property. The size of the range field is stored as a tuple of integers: `(<length>, <width>)`
 
The _length_ and _width_ components of the range field are handled differently it the combat system, so it is recommended that the longer dimension always be entered as the _length_ property. To set the `range_field` property, use the `@set` command:

```
> @set here/range_field = (4, 3)
```
