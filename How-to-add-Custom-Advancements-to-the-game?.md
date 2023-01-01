The core functionality of the mod is the ability to add Custom Advancements to the game. It's very easy and straight forward. In the following you will learn how to add Custom Advancements to the game.

***


### On the first start up:
On the first start up of the game with Custom Advancements installed, the mod creates a folder inside the minecraft directory called "customadvancements". Inside this folder you will find a few '.json' files and another folder called "textures". Inside the "textures" folder you will find a few '.png' files.

<img width="818" alt="Screenshot 2022-12-31 at 17 24 14" src="https://user-images.githubusercontent.com/62204843/210149627-01e6e68c-0bf8-4b27-b59b-e4326f9e29d8.png">



Every '.json' file represents an advancement that gets added to the game by the mod and can be opened and edited using a simple text editor or a code editor like VS Code. Every '.png' file represents a texture that can be used as a background texture for added advancements.

When you load up any world with the mod installed, it creates a simple text document called "resource_locations.txt". Inside this text document you will find every resource location of every registered advancement of the game, including the advancements added by other mods. This is quite useful for adding child advancements or removing advancements.

_A resource location is like a file path used by minecraft to identify objects like textures or advancements._

You can either directly edit the created example '.json' files or add new '.json' files to the "customadvancements" folder. For a more structured approach you can also add subfolders to the "customadvancements" folder and add the '.json' files to these subfolders each subfolder representing a new advancements tab.

<img width="818" alt="Screenshot 2022-12-31 at 15 18 29" src="https://user-images.githubusercontent.com/62204843/210149645-2acc6a3b-47fa-415e-9d15-58294e23a3f7.png">



***


### Correct format of the '.json' files:
In order for the mod to being able to read the '.json' files and create an advancement out of it, the '.json' files needs to have a certain format:

<img width="827" alt="Screenshot 2022-12-31 at 17 21 04" src="https://user-images.githubusercontent.com/62204843/210149666-438454a7-5506-4bd7-abe3-f81b0f12d1ea.png">


This example is the automatically created '.json' file called "root", which represents the root advancement in the "Custom Advancements" advancement tab.

<img width="966" alt="Bildschirm­foto 2022-12-31 um 13 00 18" src="https://user-images.githubusercontent.com/62204843/210135962-0b8e7cf2-f473-48c1-a2fa-af25303f7a93.png">

The easiest way to create Advancements is by using an advancement generator like [this one.](https://misode.github.io/advancement/) It automatically creates the correct format for the '.json' file. Otherwise you can copy the created example '.json' files and edit them.
For more information about the correct format of advancements please read the corresponding [minecraft wiki](https://minecraft.fandom.com/wiki/Advancement/JSON_format) page.
***


### Editing the background texture of the root advancement:
As you can see the '.json' file has "background" field. This "background" field specifies a resource location to the background texture used for this roots advancements advancement tab.


The resource location "customadvancements:textures/logo.png" points to the "logo.png" file inside the "textures" subfolder of the "customadvancements" folder.

For every texture inside the "textures" subfolder the corresponding resource location is:

**customadvancements:textures/filename.png**

_Make sure to only use '.png' files otherwise the mod will not recognise the texture file!_

Despite using custom background textures you can also use minecrafts internal textures via their resource location, like:

<img width="827" alt="Screenshot 2022-12-31 at 17 20 24" src="https://user-images.githubusercontent.com/62204843/210149701-f8a252d2-f800-4fa2-a2f4-a760ce73ed9c.png">


After a restart of your game, this causes the advancement tab to look like this:

<img width="966" alt="Bildschirm­foto 2022-12-31 um 12 53 07" src="https://user-images.githubusercontent.com/62204843/210136768-a4612add-c198-4b6b-8603-50cef80733ff.png">

***

### Adding child advancements:
For every added advancement which is not a root advancement, the corresponding '.json' file needs to have a "parent" field, which specifies the parent advancement of the added advancement via the resource location of the parent advancement:

<img width="827" alt="Screenshot 2022-12-31 at 17 21 27" src="https://user-images.githubusercontent.com/62204843/210149730-d5dbcfcc-01dc-46ca-8d9e-d851290760d0.png">


This is the "example.json" file created by the mod which looks inside the game like this:

<img width="966" alt="Bildschirm­foto 2022-12-31 um 13 43 56" src="https://user-images.githubusercontent.com/62204843/210137140-a4d01ec9-6b8e-4885-9cae-565a8b804773.png">


For every advancement added by the mod the corresponding resource location is:

**customadvancements:subfolder/filename**

or

**customadvancements:filename**

if you don't use subfolders.

You are not restricted to only add child advancements to you're custom advancements. You can also add them to an advancement of minecraft:

<img width="714" alt="Screenshot 2022-12-31 at 17 20 16" src="https://user-images.githubusercontent.com/62204843/210149768-fb8f3d56-f4e4-472d-b2b6-d063079b0fc8.png">


Which looks inside the game like this:

<img width="966" alt="Bildschirm­foto 2022-12-31 um 13 46 57" src="https://user-images.githubusercontent.com/62204843/210137213-d80bc06b-d07e-473a-ba22-991a5531a175.png">


***
### Adding a new advancement tab:
A new advancement tab can be added by simply adding a root advancement which has no "parent" field. 

_Note: Every advancement that doesn't have a "parent" field needs to have a "background" field!_

For more information on how advancements work and which fields the '.json' file of an advancement needs to have, please read the corresponding minecraft wiki pages for [Advancement/JSON format](https://minecraft.fandom.com/wiki/Advancement/JSON_format) and [Advancements](https://minecraft.fandom.com/wiki/Advancement).