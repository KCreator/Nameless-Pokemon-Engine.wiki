The overworld is a "scene" that consists of a player sprite, events, and maps.
This engine has a decent map loader, and an interpreted scripting language.

Maps: A map is defined as a .txt file, with a prefix, and a co-ordinate system assigned to it. For instance, to create a map, make a new text folder named: mapname_0_0.txt. This represents mapname at 0, 0. the first two numbers in the file should be defined. They are the maps size in X and Y. See the included map_0_0 for info. To link a map, simply create a new one and name it "mapname_x_y", where x and y are the relative co-ordinates of the maps link.

The map named "start" will be the map loaded on a new game. So put an event that handles game-specific flags in here.