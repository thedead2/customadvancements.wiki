Another core functionality of Custom Advancements is the ability to simply remove advancements from the game. This is achieved through different config options that are very self explanatory.
***

### On the first start up:
On the first start up of the game with Custom Advancements installed, the mod creates a folder inside the minecraft directory called "customadvancements". Inside this folder you will find a few '.json' files and another folder called "textures". Inside the "textures" folder you will find a few '.png' files.

<img width="818" alt="Screenshot 2022-12-31 at 17 24 14" src="https://user-images.githubusercontent.com/62204843/210149627-01e6e68c-0bf8-4b27-b59b-e4326f9e29d8.png">


When you load up any world with the mod installed, it creates a simple text document called "resource_locations.txt". Inside this text document you will find every resource location of every registered advancement of the game, including the advancements added by other mods. This is quite useful for adding child advancements or removing advancements.

_A resource location is like a file path used by minecraft to identify objects like textures or advancements._

Furthermore the mod creates a config file inside the "config" folder located inside the minecraft directory. Removing advancements can be done through editing this config. You can open and edit this config file with a simple text editor or a code editor like VS Code.


<img width="825" alt="Screenshot 2023-01-01 at 15 33 17" src="https://user-images.githubusercontent.com/62204843/210174969-d4d87e50-1900-4ce6-9091-b9ae510014e9.png">

***

### How to remove all advancements:
Removing every single advancement can be useful if you're game runs slowly and you need a performance boost.

In order to remove all advancements from the game just change the value of "noAdvancements" from "false" to "true", safe the config and restart you're minecraft world.

<img width="889" alt="Screenshot 2023-01-01 at 15 54 50" src="https://user-images.githubusercontent.com/62204843/210175060-cb44f3ab-5fe9-4bc9-9297-b36e27fbeeec.png">

This will remove every advancement from the game including every advancement of every other mod installed.

<img width="966" alt="Screenshot 2023-01-01 at 16 50 51" src="https://user-images.githubusercontent.com/62204843/210177058-c37f3ce2-3468-4b86-aae1-e8995cc1e5d4.png">

***
### How to remove all recipe advancements:
Minecraft adds for almost every single recipe in the game an advancement. These are hidden from the advancement screen and don't really serve any purpose. They are related to the crafting/ recipe book of minecraft where unlocked recipes are listed. This is how you "learn" recipes with the vanilla recipe book. For example minecraft has 927 advancements, of which 847 are recipe advancements.
The vanilla datagen providers, which most mods use, generate a recipe advancement for each recipe added by the mod. When many mods are installed, this causes thousands of advancements to be generated which clutter the memory of your computer resulting in a slow running game. Furthermore, all learned (recipe) advancements  have to be synced between the player and the server when logging in. Making the connection take very long.


Removing these recipe advancements is a easy as removing all advancements. In order to remove all recipe advancements from the game just change the value of "noRecipeAdvancements" from "false" to "true", save the config and restart you're minecraft world.

<img width="889" alt="Screenshot 2023-01-01 at 15 55 03" src="https://user-images.githubusercontent.com/62204843/210175555-8f896220-0ec4-46d7-a9c5-8af395040268.png">

This will remove all recipe advancements from the game, giving you a great performance boost.

***

### How to remove certain advancements/ blacklist advancements:
The last option and the option with the most flexibility to remove advancements is the advancements blacklist.

If you don't like a certain advancement or if a certain advancement causes problems with your game you can add this advancements resource location to the "advancementsBlacklist". This results in this certain advancement to be removed from the game. This works with every single advancement, even those added by other mods.

_Please note: Removing an advancement via the blacklist will automatically also remove all child advancements of the removed advancement, as they could not be loaded anyway, without their parent advancement being present._

<img width="889" alt="Screenshot 2023-01-01 at 15 34 15" src="https://user-images.githubusercontent.com/62204843/210176115-44de061c-779a-490e-b8c5-6f6797de1077.png">

In this example the root advancements of the story and the adventure tab of minecrafts advancements are blacklisted. This causes every single advancement of the story tab and the adventure tab to not being loaded as they all have the story or adventure root advancement as their parent.

<img width="966" alt="Screenshot 2023-01-01 at 16 56 45" src="https://user-images.githubusercontent.com/62204843/210177118-da77f75b-a7d1-442e-8ab5-9194113a685f.png">

You can add as many advancements to the blacklist as you like.


***


Inside the config is another option called "blacklistIsWhitelist". Changing this value from "false" to "true" will turn the advancements blacklist into a whitelist. This means that every advancement that is **not** listed inside the "advancementsBlacklist" field, will be removed and only the listed advancements will be loaded by the game.

_Please note: Adding an advancement to the whitelist will automatically also load every parent advancement of the whitelisted advancement to the game, as otherwise the whitelisted advancement could not be loaded._

<img width="889" alt="Screenshot 2023-01-01 at 15 55 35" src="https://user-images.githubusercontent.com/62204843/210176602-7f2e36c7-4eba-433c-9ea9-ab9fb1524c14.png">

You can add as many advancements to the whitelist as you like.

<img width="966" alt="Screenshot 2023-01-01 at 16 57 35" src="https://user-images.githubusercontent.com/62204843/210177143-78fbd3a7-ea31-4122-ae41-da51d168de71.png">


_**Important: Every entry inside the blacklist/ whitelist must be surrounded by double quotes and separated with a comma, otherwise your game will crash!**_