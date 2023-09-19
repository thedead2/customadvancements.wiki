Another functionality of Custom Advancements is the ability to edit minecrafts internal advancements and the advancements of other mods.

***
### How to get started:
In order to edit the existing advancements of minecraft and other mods you must first let the mod generate the corresponding '.json' files for these advancements. Just start your game with the mod installed, load into a world and type in `/ca generate advancement all`. This will generate all '.json' files for the existing advancements of minecraft and other mods.

You can find the generated files inside the "customadvancements" folder. They are sorted into different subfolders depending on the mod they are associated with. For example the subfolder named "minecraft" contains all minecraft advancements.

<img width="781" alt="Screenshot 2023-09-19 at 13 52 42" src="https://github.com/thedead2/customadvancements/assets/62204843/8ba64760-4b8e-402d-b28e-9d2cd48f7af9">


***
### Resource locations for game advancements:
The corresponding resource location for each '.json' file representing a game advancement is build after this scheme:

`modfolder:subfolder/subfolder/.../file_name`

There can be as many subfolders as you like or even none at all, which results in a resource location like this:

`modfolder:file_name`

<img width="863" alt="Screenshot 2023-09-19 at 13 53 56" src="https://github.com/thedead2/customadvancements/assets/62204843/494d8777-d446-45ad-a2b2-295c13ccb456">

For example for the file "root.json" inside the "story" subfolder inside the "minecraft" folder the corresponding resource location is: `minecraft:story/root`.

***
You can edit these advancements, as you like, as described under ["How to add Custom Advancements?"](https://github.com/thedead2/customadvancements/wiki/How-to-add-Custom-Advancements-to-the-game%3F)