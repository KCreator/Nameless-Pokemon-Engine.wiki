The engine has a basic DATA/ directory, within are several subdirectories, usually named for their contents.

font/ Contains a .ttf font for the engine to use.

GFX/ contains all the sprite files, in .png format. The subdirectories include:

-Back/ Contains back-sprites named based on PokéDex numbers. eg: 1.png = Pokémon 1 = Bulbasaur's backsprite.

-Front/ Same as Back/, but for the front sprites.

-Background/ Contains a single .png that stores the various battle backgrounds.

-Overworlds/ Contains 2 subdirectories, and in the development version, a reference file for extracting spritesheets from Pokémon Emerald
--NPC/ Contains numbered .png files based on overworld id
--Player/ Contains spritesheets for the player characters.

-Particles/ Contains simple images for the inbuilt particle system to refer too.

-Tilesets/ Contains tilesets for map editing, at this current point in time, the engine only supports one. This will change.

-UI/ Contains images for the UI to use.

Maps/ Stores .txt files that contain map data.
-EncounterData: Contains .txt files to tell the engine what Pokémon can appear on a map.

Moves/ Contains numbered .txt files dealing with attacks.

Overworld/ Contains one subfolder
-Events/ Contains numbered .txt files that deal with scripted map events. Such as npc's or triggers.

Pkm/ Contains numbered .txt files that contain all data relevant to a Pokémon, such as name, base stats and typing.

Save/ Used to store save files

Sounds/ Currently not used. I have not yet figured out a good audio library.