We should settle on getting this map serialization and renewal thing out of the way, so we can have something playable.

We have to solve these problems:

1. You can create an arbitrary number of maps as objects and place them on the world map.
2. Maps can declare logic for features like how the player should be placed on them. This was defined as a map ID constant pointing to a function for renewal/placement in the original source. But I'm thinking we should allow any arbitrary function to be used for these features. However functions can't be serialized in a convenient way, or at least one that isn't ergonomic (the source of the function has to be a string, so you don't get first-class syntax highlighting).
3. Some maps are unique, and for all practical purposes there should be a unique constant identifier that will always return the single instance of that map. This was tied to the generation logic and such, as in 2.
4. Dungeons have multiple maps chained together on multiple levels. Actually, special maps like the thief's hideout or the sewer level were also implemented with dungeon levels, but this was a hack because the level of the map is also tied to the difficulty of the creatures inside it, so setting the map's level to 40 semantically means giving it a high difficulty. These two concepts should be separated, but there should still be the ability to jump between the different floors of a dungeon with ease, like `goto_floor("map_id", 6)`.

## Creating a dungeon

It should be easy to create a new dungeon with multiple floors and place it on the world map without having to go through an abstraction layer that generates a complete dungeon for you.

First we need some floors.
local floors = {}
for i = 1, 10 do
   local floor = InstancedMap:new(20, 30)
   floors[i] = InstancedMap:new(20, 30)
   floors[i]:clear("cobble")
end
```lua

```

## Creating a custom map with other interlinked maps

Here is a thing I wanted. I want the quickstart scenario to feature multiple rooms for testing different features that you can travel between. One of these maps will have renewal logic so it will renew every time the map is entered, for the purpose of testing the renewal feature.

Let's say that the quickstart area contains all these related testing rooms. There should be a function for retrieving the list of map IDs for the current area.

```lua
local map = Map.current()
local related = Map.all_maps_in_area(map)
```

So a map has to know what area it is a part of, or there should be some way of looking this up.

```lua
local area = Map.current().area
```

So is `area` an integer or a table?

If it's an integer we can just have a global table of all the maps like this:

```lua
save.base.areas = {
   { uid = 1, id = "elona.vernis", area = 1 },
   { uid = 2, id = "elona.thieves_hideout", area = 1 },
   { uid = 3, id = "elona.palmia", area = 2 },
   -- ...
}
```

That way we don't have to go searching through all the maps by loading them from disk just to figure out where this one map is located.