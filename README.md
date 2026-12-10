# Hex Grid Toolkit: Documentation

Version 1.0 · Unreal Engine 5.8

Hex Grid Toolkit is a hex grid foundation for turn-based strategy and tactics games. It handles coordinates, map generation, fair symmetric sectors and terrain, pathfinding, movement range, line of sight, occupancy and tile visuals. Everything is available in Blueprint, and the core is written in C++.

## Contents

1. Installation
2. Quick start
3. Core concepts
4. Hex Grid component
5. HGT Tile Actor
6. Hex Tile interface
7. Hex math library
8. Structs and enums
9. Interactive demo
10. Blueprint recipes
11. Multiplayer
12. Performance
13. Troubleshooting
14. Changelog and support

---

## 1. Installation

1. Install the plugin from Fab into your engine, or copy the `HexGridToolkit` folder into your project's `Plugins` folder.
2. Open your project. If the plugin isn't already enabled, go to **Edit → Plugins**, search **Hex Grid Toolkit**, tick it and restart.
3. To see the included meshes in the Content Browser, open **Settings** (gear icon, top right) and tick **Show Plugin Content**.

The plugin works in Blueprint-only projects; you don't need to write any C++.

## 2. Quick start

**See a grid in under a minute**

1. Drag **HGT Grid Actor** into your level.
2. On its **Hex Grid** component, set **Tile Actor Class** to **HGT Tile Actor**.
3. Press Play. You'll see a hex map divided into colored sectors.

**Try the interactive demo**

Open **World Settings**, set **GameMode Override** to **HGT Demo Game Mode**, and press Play. See section 9 for the controls.

**Use it in your own game**

Make a Blueprint child of **HGT Grid Actor** (or add a **Hex Grid** component to any actor) and call its functions from your game logic. Section 10 has ready-made recipes.

## 3. Core concepts

### Coordinates

Tiles are identified by **axial coordinates**, stored in the **HGT Coord** struct as `Q` and `R`. A third coordinate, `S = -Q - R`, is implied. Axial coordinates make hex math simple: distance, neighbors, rings, lines and rotation are all a few additions.

HGT Coord works as a key in Blueprint **Maps** and **Sets**, so you can store per-tile data like `Map<HGT Coord, Unit>`.

If you need column and row numbers (for example to import a map from a spreadsheet), use **Axial To Offset** and **Offset To Axial**. Flat-top grids use "odd-q" offsets; pointy-top grids use "odd-r".

### Directions

Every function that takes a direction uses an index from 0 to 5:

| Direction | Offset (Q, R) |
| --- | --- |
| 0 | (+1, 0) |
| 1 | (+1, −1) |
| 2 | (0, −1) |
| 3 | (−1, 0) |
| 4 | (−1, +1) |
| 5 | (0, +1) |

The opposite of direction `D` is `(D + 3) % 6`. **Get Direction Yaw** converts a direction into a world yaw, which is useful for turning units to face a neighbor.

### Orientation

- **Flat Top:** flat edges at the top and bottom of each hex.
- **Pointy Top:** corners at the top and bottom.

**Hex Size** is the distance from a hex's center to any corner, in centimeters. A hex of size 100 is 200 cm across from corner to corner.

### Regions (sectors)

**Generate Regions** splits the map into regions, which you can use as sectors, territories or capture zones. Each tile belongs to exactly one region. Regions grow from a center tile, so every tile joins the region whose center is closest.

With symmetry on, regions come in **mirrored pairs**: region 2k sits on side 0 and region 2k+1 is its exact twin on side 1. Optional **center regions** sit on the symmetry line and belong to neither side. Regions 0 and 1 are the **home regions** when **Create Home Regions** is on, placed at the far edges of each side.

### Symmetry

Symmetry makes maps fair for two players.

- **Mirror:** one side is the mirror image of the other (left/right for flat-top grids, top/bottom for pointy-top grids).
- **Rotate 180:** one side is the other turned half a turn, so players start from opposite corners.

On a **Rectangle**, Mirror needs an odd number of columns (flat-top) or rows (pointy-top), and Rotate 180 needs an even number. The grid adds one automatically if needed and logs a warning. A Rotate 180 rectangle has no center line, so it ignores **Center Regions**.

**Get Mirror Coord** returns any tile's twin, and **Get Side Of Coord** tells you which side a tile is on (0, 1, or −1 for the symmetry line).

### Seeds

**Region Seed** and **Terrain Seed** control the random choices. The same seed and settings always produce the same map. A seed of 0 picks a random seed each time. Terrain Seed 0 derives the terrain from Region Seed, so setting just Region Seed is enough to reproduce a full map.

## 4. Hex Grid component

`UHGTGridComponent` is the grid itself. Add it to any actor, or use **HGT Grid Actor**, which already has one. The grid follows its owning actor's location and rotation; actor scale is ignored (use **Hex Size** instead). The grid is centered on its actor.

### Settings

**Layout**

| Setting | Default | Description |
| --- | --- | --- |
| Orientation | Flat Top | Flat-top or pointy-top hexes |
| Hex Size | 100 | Center-to-corner distance in cm |
| Shape | Rectangle | Hexagon, Rectangle, or Custom (tiles added with Add Tile) |
| Radius | 6 | Hexagon shape: rings around the center tile |
| Columns / Rows | 21 / 13 | Rectangle shape size |
| Symmetry | Mirror | None, Mirror or Rotate 180 |

**Regions**

| Setting | Default | Description |
| --- | --- | --- |
| Region Pairs | 5 | Mirrored region pairs, including the home pair |
| Center Regions | 1 | Neutral regions on the symmetry line |
| Create Home Regions | On | Regions 0 and 1 become home regions at the far edges |
| Min Region Spacing | 4 | Preferred minimum distance between region centers; lowered automatically on small maps |
| Region Seed | 0 | 0 = random each time |

**Terrain**

| Setting | Default | Description |
| --- | --- | --- |
| Generate Terrain | Off | Scatter walls and rough terrain when the map is generated |
| Wall Density | 0.08 | Share of all tiles that become walls |
| Rough Density | 0.12 | Share of all tiles that become rough terrain |
| Wall Cluster Size | 4 | Average wall cluster size per side |
| Rough Cluster Size | 6 | Average rough-terrain patch size per side |
| Rough Terrain Cost | 2 | Movement cost of rough tiles |
| Walls Block Sight | On | Walls also block line of sight |
| Keep Home Regions Clear | On | No terrain in the home regions |
| Keep Region Centers Clear | On | Region centers and their neighbors stay open |
| Keep Map Connected | On | Walls never split the map; every open tile stays reachable |
| Terrain Seed | 0 | 0 = derived from Region Seed |

**Tiles and startup**

| Setting | Default | Description |
| --- | --- | --- |
| Tile Actor Class | None | Actor spawned on every tile; leave empty for no visuals |
| Generate On Begin Play | On | Build the grid at startup |
| Generate Regions On Begin Play | On | Build regions at startup |
| Spawn Tile Actors On Begin Play | On | Spawn tile actors at startup |
| Draw Debug On Begin Play | Off | Draw the grid with debug lines (no meshes needed) |

At startup the grid runs, in order: Generate Grid → Generate Regions → Generate Terrain (if enabled) → Spawn Tile Actors.

### Events

| Event | When it fires |
| --- | --- |
| On Grid Generated | After Generate Grid |
| On Regions Generated | After Generate Regions |
| On Terrain Generated | After Generate Terrain |

### Building the grid

| Function | Description |
| --- | --- |
| Generate Grid | Clears and rebuilds all tiles from the Layout settings |
| Clear Grid | Removes all tiles, regions, occupants and tile actors |
| Add Tile (Coord) | Adds one tile; returns false if it already exists |
| Remove Tile (Coord) | Removes one tile and its tile actor |

To build a hand-made map, set **Shape** to **Custom**, call **Generate Grid** (which clears the grid), then **Add Tile** for each tile. Symmetry isn't available for Custom shapes.

### Tile queries and editing

| Function | Description |
| --- | --- |
| Has Tile (Coord) | Does this tile exist? |
| Get Tile Count | Number of tiles |
| Get All Coords | Every tile, sorted |
| Get Tile Data (Coord) | Full HGT Tile Data for a tile; returns false if it doesn't exist |
| Get Existing Neighbors (Coord) | Neighbors that exist on the grid |
| Get Existing Tiles In Range (Center, Range) | Existing tiles within Range steps, ignoring obstacles |
| Set Movement Cost (Coord, Cost) | Cost to enter the tile (minimum 0.01) |
| Set Blocks Movement (Coord, Blocks) | Make a tile a wall |
| Set Blocks Sight (Coord, Blocks) | Make a tile block line of sight |
| Set Terrain Tag (Coord, Tag) | Free-form name for your own terrain types |

After editing a tile's data, call **Refresh Tile Color** on its HGT Tile Actor to update its look.

### Occupants

Occupants are units, buildings or anything else that stands on a tile. Each tile holds at most one occupant.

| Function | Description |
| --- | --- |
| Move Occupant (Actor, New Coord) | Places the actor on a tile and clears its previous tile. Fails if the tile holds a different actor |
| Remove Occupant (Actor) | Takes the actor off the grid (for example when a unit dies) |
| Get Occupant (Coord) | The actor on a tile, or none |
| Is Occupied (Coord) | True if any actor is on the tile |
| Get Occupant Coord (Actor) | Where an actor is; returns false if it isn't on the grid |

Move Occupant only updates the grid's records. Move the actor in the world yourself, for example with **Set Actor Location** to **Coord To World**.

### World conversion

| Function | Description |
| --- | --- |
| Coord To World (Coord) | World position of a tile's center (on top of the tile) |
| World To Coord (World Location) | Tile at a world position; returns false if there's no tile there |
| Get Coord Under Cursor (Player Controller) | Tile under the mouse. Works by intersecting the grid's plane, so tiles need no collision |
| Get Edge World (Coord, Direction) | World end points of one edge of a tile, for drawing borders |

### Pathfinding

| Function | Description |
| --- | --- |
| Find Path (Start, Goal, Options) | Cheapest path using each tile's movement cost. Returns the path (including start and goal) and its total cost |
| Get Reachable Tiles (Start, Max Cost, Options) | Every tile a unit can reach without spending more than Max Cost, with the cost to reach each one. Start isn't included |
| Has Line Of Sight (A, B) | True if no tile strictly between A and B blocks sight |
| Is Passable (Coord, Options) | Can a unit enter this tile? |

Entering a tile costs that tile's **Movement Cost**. Walls (Blocks Movement) can never be entered. **Options** is optional; see **HGT Path Options** in section 8.

### Symmetry and regions

| Function | Description |
| --- | --- |
| Generate Regions | Splits the grid into regions using the Regions settings |
| Generate Terrain | Clears terrain, then scatters new mirrored walls and rough terrain. Call after Generate Regions |
| Clear Terrain | Resets every tile to open ground |
| Is Map Connected | True if every open tile can reach every other one |
| Get Region At (Coord) | Region of a tile, or −1 |
| Get All Regions | Info for every region |
| Get Region Info (Region Id) | Info for one region |
| Get Region Tiles (Region Id) | Every tile in a region |
| Get Home Region (Side) | Home region for side 0 or 1, or −1 |
| Get Region Border Mask (Coord, Include Map Edge) | Bitmask of edges that face a different region (bit N = direction N) |
| Is Edge In Mask (Mask, Direction) | Checks one bit of an edge mask |
| Get Mirror Coord (Coord) | The tile's twin on the other side |
| Get Side Of Coord (Coord) | 0, 1, or −1 for the symmetry line |

### Tile actors

| Function | Description |
| --- | --- |
| Spawn Tile Actors | Spawns Tile Actor Class on every tile (existing tile actors are destroyed first) |
| Destroy Tile Actors | Removes all tile actors |
| Get Tile Actor (Coord) | The tile actor for a tile |

### Debug

| Function | Description |
| --- | --- |
| Draw Debug Grid (Duration, Show Regions, Show Coords, Thickness) | Draws tile outlines, region borders and optionally coordinates. Duration below 0 draws until the level ends |
| Get Region Color (Region Id) | The distinct color used for a region (regions 0 and 1 are red and blue) |

## 5. HGT Tile Actor

A ready-made tile with built-in visuals. Use it as is, or make a Blueprint child to change its look.

**Built-in parts:** the tile mesh, a dark outline, six sector-border strips, a highlight overlay and a center marker dot.

**Look settings**

| Setting | Description |
| --- | --- |
| Tile Material | Material used for all parts (each gets its own dynamic instance). Must have a Vector Parameter named by **Color Parameter Name** (default `Color`). Defaults to the engine's BasicShapeMaterial |
| Base Color, Outline Color | Default tile and outline colors |
| Blocked Color, Wall Height | Color and height of walls |
| Rough Terrain Color, Rough Terrain Blend, Rough Terrain Height | Look of tiles that cost more than 1 to enter |
| Color By Region, Region Tint | Tint tiles toward their region's color |
| Show Region Borders | Show 3D borders where regions meet |
| Mesh Hex Size, Scale Mesh To Hex Size | Meshes are modeled at a 100 cm corner radius and scaled to the grid's Hex Size |
| Mesh Is Flat Top | Set false if your meshes are modeled pointy-top; they rotate 30° when needed |
| Mesh Thickness | Thickness of the tile mesh below its pivot, used when raising walls |

**Functions**

| Function | Description |
| --- | --- |
| Set Highlight (Visible, Color) | Show or hide the highlight overlay |
| Set Marker (Visible, Color) | Show or hide the center dot |
| Set Tile Color (Color) | Set the tile's color directly |
| Set Border Edges (Mask, Color) | Show border strips for the edges in a mask |
| Refresh Tile Color | Recompute color and height from region, walls and movement cost |
| Update Region Visuals (Region Id, Mask) | Called when regions change; override in Blueprint for a custom look (call Parent to keep the default) |
| Get Region Id, Get Occupant | Convenience lookups |

**Using your own meshes:** model the tile with its top surface at the pivot and a 100 cm corner radius, flat-top. Assign it to **Tile Mesh** in a Blueprint child, and set **Mesh Thickness** to its height.

## 6. Hex Tile interface

Add **HGT Tile Interface** to any actor (Class Settings → Interfaces) to use it as a tile without inheriting from HGT Tile Actor.

| Event | When it fires |
| --- | --- |
| On Hex Tile Spawned (Coord, Grid) | Right after the grid spawns the actor |
| On Hex Tile Region Changed (Region Id, Border Mask) | When regions are generated |

## 7. Hex math library

These functions work on coordinates alone and need no grid. Find them under **Hex Grid** in the Blueprint menu.

| Function | Description |
| --- | --- |
| Make Hex Coord, ==, !=, +, −, To String | Basic coordinate operations |
| Hex Distance (A, B) | Steps between two tiles, ignoring obstacles |
| Direction Offset, Get Neighbor, Get Neighbors | Neighbor lookups by direction |
| Get Direction To (A, B) | Direction from A to an adjacent B, or −1 |
| Are Neighbors (A, B) | True if the tiles touch |
| Get Ring (Center, Radius) | Tiles exactly Radius steps away |
| Get Coords In Range (Center, Range) | Filled hexagon of tiles |
| Get Line (A, B) | Straight line of tiles |
| Rotate Around (Coord, Center, Steps) | Rotate by 60° steps |
| Round To Hex (Q, R) | Round fractional coordinates to the nearest hex |
| Coord To Local, Local To Coord | Convert between coordinates and grid-local positions |
| Get Corners Local, Get Edge Local | Corner and edge positions |
| Get Direction Yaw (Direction, Orientation) | World yaw toward a neighbor |
| Axial To Offset, Offset To Axial | Convert to and from column/row numbers |

## 8. Structs and enums

**HGT Coord:** `Q`, `R`.

**HGT Tile Data:** `Coord`, `Movement Cost`, `Blocks Movement`, `Blocks Sight`, `Region Id`, `Terrain Tag`, `Occupant`, `Tile Actor`.

**HGT Path Options**

| Field | Default | Description |
| --- | --- | --- |
| Occupants Block | On | Tiles with an occupant can't be walked through |
| Allow Occupied Goal | Off | The destination may be occupied (useful for "move next to" or attack checks) |
| Ignored Occupant | None | The moving unit; its own tile is never treated as blocked |

**HGT Region Info:** `Region Id`, `Center`, `Side`, `Mirror Region Id`, `Is Home Region`, `Tile Count`.

**Enums:** **HGT Orientation** (Flat Top, Pointy Top), **HGT Grid Shape** (Hexagon, Rectangle, Custom), **HGT Symmetry** (None, Mirror, Rotate 180).

## 9. Interactive demo

Set **GameMode Override** to **HGT Demo Game Mode** in World Settings, place an HGT Grid Actor with Tile Actor Class set to HGT Tile Actor, and press Play.

| Input | Action |
| --- | --- |
| Left click | Select a tile and show its movement range; hover a tile in range to preview the path |
| Right click | Place or remove a wall |
| F | Place or remove rough terrain |
| L | Switch to line-of-sight preview |
| R | New random map with the same layout |
| G | New random layout (shape, size, orientation, symmetry, sector count) |
| WASD / arrows | Pan the camera |
| Mouse wheel | Zoom |
| Q / E | Rotate the camera |
| Home / C | Reframe the whole map |

To change the demo's settings (movement range, colors, camera, random layout ranges), make a Blueprint child of **HGT Demo Player Controller**, then a Blueprint child of **HGT Demo Game Mode** that uses it.

## 10. Blueprint recipes

**Click a tile**
`Get Coord Under Cursor (Get Player Controller)` → if Return Value is true, use **Out Coord**.

**Show movement range**
`Get Reachable Tiles (Unit Coord, Move Points)` → For Each over **Out Coords** → `Get Tile Actor` → Cast To HGT Tile Actor → `Set Marker (true, yellow)`. Set **Options → Ignored Occupant** to the moving unit.

**Move a unit**
`Find Path (Unit Coord, Target Coord)` → if true, animate the unit through **Coord To World** of each tile in **Out Path** → `Move Occupant (Unit, Target Coord)`.

**Attack range with line of sight**
`Get Existing Tiles In Range (Unit Coord, Attack Range)` → keep tiles where `Has Line Of Sight (Unit Coord, Tile)` is true and `Get Occupant` is an enemy.

**Spawn players at home**
`Get Home Region (0 or 1)` → `Get Region Tiles` → pick a tile where `Is Occupied` is false → spawn the unit at `Coord To World` → `Move Occupant`.

**Fair resource income**
Give each region a value; whatever a region on side 0 gets, give the same to its **Mirror Region Id**. Count owned regions each turn with `Get Region At`.

**Face a neighbor**
`Get Direction To (From, To)` → `Get Direction Yaw (Direction, Orientation)` → set the unit's yaw.

## 11. Multiplayer

Version 1.0 doesn't replicate the grid itself. Instead, generation is **deterministic**: set the same nonzero **Region Seed** (and leave Terrain Seed at 0, or set it to the same value) on every machine, and each machine builds an identical map locally. Replicate only your own game state, such as unit positions and turn order, and call **Move Occupant** on each machine when a unit moves.

Built-in replication and a turn manager are planned for version 2.

## 12. Performance

- Pathfinding and movement range run in C++ using a binary heap, so they stay fast as maps grow.
- **Find Path** and **Get Reachable Tiles** have exec pins on purpose, so their results are calculated once even when fed into a loop. Store the outputs in variables if you need them again later.
- Tile actors are regular actors. For very large maps (over about 5,000 tiles), consider your own instanced-mesh visuals using the **Hex Tile interface** or the grid's data functions instead of HGT Tile Actor.

## 13. Troubleshooting

**Nothing appears when I press Play.** Check that **Generate On Begin Play** is on and **Tile Actor Class** is set. Turn on **Draw Debug On Begin Play** to see the grid without meshes.

**Tiles appear white or without meshes.** Make sure the plugin's content is installed (enable **Show Plugin Content** to check for the `Meshes` folder).

**My column count changed by itself.** Mirror symmetry needs an odd count and Rotate 180 an even count; see section 3. The Output Log explains each change.

**Get Coord Under Cursor always returns false.** The cursor must point at the map, and the grid's actor should lie flat (no pitch or roll). It doesn't need collision.

**Walls sealed off part of my map.** Turn on **Keep Map Connected**.

**The same seed gives a different map.** All Layout and Regions settings must match too, not just the seed.

## 14. Changelog and support

**1.0 (December 2026):** first release.

For questions, bug reports or feature requests, contact: jmaggi97@gmail.com (Bandito Games)
