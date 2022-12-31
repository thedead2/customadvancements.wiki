# How to add Custom Advancements to the game?

The core functionality of the mod is the ability to add Custom Advancements to the game. It's very easy and straight forward. In the following you will learn how to add Custom Advancements to the game.

***


### First Start:
On the first start up of the game with Custom Advancements installed, the mod creates a folder inside the minecraft directory called "customadvancements". Inside this folder you will find a few '.json' files and another folder called "textures". Inside the "textures" folder you will find a few '.png' files.

<img width="275" alt="Bildschirm­foto 2022-12-26 um 13 36 55" src="https://user-images.githubusercontent.com/62204843/210139320-054752fc-a279-484d-b114-a93489167236.png">


Every '.json' file represents an advancement that gets added to the game by the mod and can be opened and edited using a simple text editor or a code editor like VS Code. Every '.png' file represents a texture that can be used as a background texture for added advancements.

You can either directly edit the created example '.json' files or add new '.json' files to the "customadvancements" folder. For a more structured approach you can also add subfolders to the "customadvancements" folder and add the '.json' files to these subfolders each subfolder representing a new advancements tab.

<img width="295" alt="Bildschirm­foto 2022-12-31 um 12 34 47" src="https://user-images.githubusercontent.com/62204843/210135245-3e48b59b-5d6b-49c9-895a-054d4173fc31.png">


***


### Correct format of the '.json' files:
In order for the mod to being able to read the '.json' files and create an advancement out of it, the '.json' files needs to have a certain format:

<img width="507" alt="Bildschirm­foto 2022-12-26 um 13 37 36" src="https://user-images.githubusercontent.com/62204843/210135493-471fa480-f0cb-4c0b-95cd-29487a92d03d.png">


This example is the automatically created '.json' file called "root", which represents the root advancement in the "Custom Advancements" advancement tab.

<img width="966" alt="Bildschirm­foto 2022-12-31 um 13 00 18" src="https://user-images.githubusercontent.com/62204843/210135962-0b8e7cf2-f473-48c1-a2fa-af25303f7a93.png">

The easiest way to create Advancements is by using an advancement generator like [this one.](https://misode.github.io/advancement/) It automatically creates the correct format for the '.json' file. Otherwise you can copy the created example '.json' files and edit them.
For more information about the correct format of advancements please read the corresponding [minecraft wiki](https://minecraft.fandom.com/wiki/Advancement/JSON_format) page.
***


### Editing the background texture of the root advancement:
As you can see the '.json' file has "background" field. This "background" field specifies a resource location to the background texture used for this roots advancements advancement tab.

_A resource location is like a file path used by minecraft to identify objects like textures or advancements._

The resource location "customadvancements:textures/logo.png" points to the "logo.png" file inside the "textures" subfolder of the "customadvancements" folder.

For every texture inside the "textures" subfolder the corresponding resource location is:

**customadvancements:textures/filename.png**

_Make sure to only use '.png' files otherwise the mod will not recognise the texture file!_

Despite using custom background textures you can also use minecrafts internal textures via their resource location, like:

<img width="631" alt="Bildschirm­foto 2022-12-31 um 12 55 04" src="https://user-images.githubusercontent.com/62204843/210136720-214ebeb8-0ae8-4598-b63d-1a5cf9d479d4.png">

After a restart of your game, this causes the advancement tab to look like this:

<img width="966" alt="Bildschirm­foto 2022-12-31 um 12 53 07" src="https://user-images.githubusercontent.com/62204843/210136768-a4612add-c198-4b6b-8603-50cef80733ff.png">

***

### Adding child advancements:
For every added advancement which is not a root advancement, the corresponding '.json' file needs to have a "parent" field, which specifies the parent advancement of the added advancement via the resource location of the parent advancement:

<img width="631" alt="Bildschirm­foto 2022-12-31 um 13 31 50" src="https://user-images.githubusercontent.com/62204843/210136850-20fc41dd-590a-4956-93c3-0d59ab6411e8.png">

This is the "example.json" file created by the mod which looks inside the game like this:

<img width="966" alt="Bildschirm­foto 2022-12-31 um 13 43 56" src="https://user-images.githubusercontent.com/62204843/210137140-a4d01ec9-6b8e-4885-9cae-565a8b804773.png">


For every advancement added by the mod the corresponding resource location is:

**customadvancements:subfolder/filename**

or

**customadvancements:filename**

if you don't use subfolders.

You are not restricted to only add child advancements to you're custom advancements. You can also add them to an advancement of minecraft:

<img width="631" alt="Bildschirm­foto 2022-12-31 um 13 45 14" src="https://user-images.githubusercontent.com/62204843/210137180-6cde98e7-631c-436b-b58a-43ea26cafca1.png">

Which looks inside the game like this:

<img width="966" alt="Bildschirm­foto 2022-12-31 um 13 46 57" src="https://user-images.githubusercontent.com/62204843/210137213-d80bc06b-d07e-473a-ba22-991a5531a175.png">


***
### Adding a new advancement tab:
A new advancement tab can be added by simply adding a root advancement which has no "parent" field. 

_Note: Every advancement that doesn't have a "parent" field needs to have a "background" field!_

For more information on how advancements work and which fields the '.json' file of an advancement needs to have, please read the corresponding minecraft wiki pages for [Advancement/JSON format](https://minecraft.fandom.com/wiki/Advancement/JSON_format) and [Advancements](https://minecraft.fandom.com/wiki/Advancement).