Another functionality of Custom Advancements is the ability to edit minecrafts internal advancements and the advancements of other mods.

***
### How to get started:
In order to edit the existing advancements of minecraft and other mods you must first let the mod generate the corresponding '.json' files for these advancements. Just start your game with the mod installed, load into a world and type in `/customadvancements generate game_advancements`. This will generate all '.json' files for the existing advancements of minecraft and other mods.

You can find the generated files inside the "customadvancements" folder. They are sorted into different subfolders depending on the mod they are associated with. For example the subfolder named "minecraft" contains all minecraft advancements.

<img width="751" alt="Screenshot 2023-01-06 at 13 10 35" src="https://user-images.githubusercontent.com/62204843/211010442-6ac71551-f66d-425d-8c09-7cb341d9b93e.png">

***
### Resource locations for game advancements:
The corresponding resource location for each '.json' file representing a game advancement is build after this scheme:

`modfolder:subfolder/subfolder/.../file_name`

There can be as many subfolders as you like or even none at all, which results in a resource location like this:

`modfolder:file_name`

<img width="751" alt="Screenshot 2023-01-06 at 13 11 13" src="https://user-images.githubusercontent.com/62204843/211011342-7d461e3e-e979-4588-bc4e-db0a2e65810d.png">


For example for the file "root.json" inside the "story" subfolder inside the "minecraft" folder the corresponding resource location is: `minecraft:story/root`.

***
You can edit these advancements, as you like, as described under ["How to add Custom Advancements?"](https://github.com/thedead2/customadvancements/wiki/How-to-add-Custom-Advancements-to-the-game%3F)