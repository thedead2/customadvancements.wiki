Minecrafts advancements by default have no real order. You can find iron in a chest and therefor gain the advancement "Acquire Hardware" without ever having to chop wood or build a stone pickaxe before. There are use cases where this approach makes sense but in other circumstances it's just stupid. It basically takes all progression from the game.
Of course a mod like Custom Advancements isn't build to completely change minecraft into a progressive game but at least it can change a little bit how advancements behave.

***


### Linear advancement progression:
The advancement "progression" system Custom Advancements introduces is a small change on how advancements behave, making it necessary to achieve the parent of an advancement before you can achieve the advancement itself. This means in order to achieve the advancement "Acquire Hardware" you have to complete the advancements "Minecraft", "Stone Age" and "Getting an Upgrade" in the order they appear in the minecraft story advancement tab.
You can enable this feature via the config by changing `advancementProgression` from false to true.

<img width="1354" alt="Screenshot 2023-09-19 at 19 40 05" src="https://github.com/thedead2/customadvancements/assets/62204843/46e3deb1-6725-43ad-80f1-f63e692f0ba6">

If you don't want to enable this progression system for all advancements you can change the `advancementProgressionMode` field. Possible values are `ALL`, `MODS`, `MINECRAFT` and `CUSTOM_ADVANCEMENTS`. When selecting `ALL` every advancement of the game is effected by the progression system. Selecting `MODS` means that only the advancements added by mods but **not** the advancements added by minecraft are effected by the progression system. `MINECRAFT` is the direct opposite, when enabled only the advancements added by minecraft are effected by the progression system. The last option `CUSTOM_ADVANCEMENTS` enables the progression system only for your custom advancements added by the mod.
When using the option `ALL` or `MODS` for the `advancementProgressionMode` you can use the `modBlacklist` field of the config to futher specify which mods should or should not be effected by the progression system by putting their mod id inside the `modBlacklist`. You can also turn the blacklist into a whitelist so that the progression system only effects advancements of mods specified inside the whitelist.

_The mod id of a mod is the first part of a resource location until the `:`. So for an advancement with a resource location like `minecraft:story/root` the mod id would be `minecraft` and for an advancement with a resource location `customadvancements:root` it would be `customadvancements`._

***

### Connected Advancements:

The fore mentioned progression system only effects those advancements that have a parent. Therefore each root advancement would be still achievable even if it wouldn't make sense from a progression standpoint. Advancement tabs like "Nether" or "The End" would still appear when entering those dimensions but the advancements "We Need to Go Deeper" and "The End?" from minecrafts story advancement tab wouldn't be completed if their parents haven't been achieved.
This is where the `connectedAdvancementsList` field of the config comes to play. In this list you can define manually for every advancement the technical parent. This means that if the specified parent has been completed the advancement itself can be achieved as well. This **doesn't** mean that the order of the advancements or the advancement tabs get changed it simply means that the mod will look if the specified parent has been completed as well as the "normal" parent of the advancement.

Two examples the mod makes are `minecraft:story/follow_ender_eye -> minecraft:end/root` and `minecraft:story/form_obsidian -> minecraft:nether/root`. These connect the root advancements and therefor the advancement tabs "Nether" and "The End" to the parent of the advancement "We Need to Go Deeper" and "The End?" making those advancement tabs only appear when entering the nether or the end if the player has progressed to this state.

This form of connecting can be used in different ways. To connect the appearing of advancement tabs to the progression of another advancement tab, or even to require a player to have multiple advancements achieved before a new one is unlocked, making it harder to achieve an advancement.

_The `->` in the list gets used to mark that the first advancement should be connected to the second advancement. It needs to be in this way surrounded by a space in order to function correctly!_

***

### Resetting advancements:
If you want to make it even harder to achieve all advancements of the game you can enable the resetting of the advancements when a player dies. This can be enabled via the config as well, by changing `resetAdvancementProgressOnDeath` from false to true.
This does what it says. Whenever a player dies their advancement progress gets resetted as if they have joined a new game.

<img width="966" alt="Screenshot 2023-09-20 at 11 55 25" src="https://github.com/thedead2/customadvancements/assets/62204843/ec296209-3e5f-4467-adc5-6d4927d5aa89">