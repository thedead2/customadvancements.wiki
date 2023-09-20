As it was requested in the comments Custom Advancements now fully supports the sorting of advancement tabs, changing the order in which they appear inside the the advancement screen.

***

To change the order of the advancement tabs inside the game, you can do so by changing the `advancementTabSortingMode` in the config.

<img width="1354" alt="Screenshot 2023-09-19 at 19 40 05" src="https://github.com/thedead2/customadvancements/assets/62204843/46e3deb1-6725-43ad-80f1-f63e692f0ba6">

You can choose between three sorting modes. `UNSORTED` does what it says, the advancement tabs doesn't get sorted in any way. This is the default and represents the way how minecraft vanilla displays the advancement tabs without any particular order. `ALPHABETICALLY` sorts the advancement tabs after the natural order of their names. So the order for minecrafts advancement tabs would be "Adventure","Husbandry","Minecraft", "Nether" and "The End" when `ALPHABETICALLY` is used. The last option `DEFINED_LIST` uses the `advancementSortingList` for changing the order of the advancement tabs. Inside the `advancementSortingList` you can put resource locations of root advancements in any order you like so for example an `advancementSortingList` like this `minecraft:nether/root, minecraft:end/root, minecraft:adventure/root, minecraft:husbandry/root, minecraft:story/root` would order the advancement tabs like this:

<img width="966" alt="Screenshot 2023-09-20 at 12 40 37" src="https://github.com/thedead2/customadvancements/assets/62204843/4c80a82e-bdb6-41f0-9194-d8326d84d41e">

If you don't put every resource location of every root advancement inside the `advancementSortingList`, the advancement tabs which resource location haven't been specified in the list simply gets appended in their default order after the sorted advancement tabs. Therefor for an `advancementSortingList` like this `minecraft:nether/root` the order of the advancement tabs in game would be like this:

<img width="966" alt="Screenshot 2023-09-20 at 12 45 36" src="https://github.com/thedead2/customadvancements/assets/62204843/e02045c7-f369-474b-a2b7-5bb79b8c52c7">

If you choose `DEFINED_LIST` for the `advancementTabSortingMode` put would leave the `advancementSortingList` completely empty this would have the same effect as choosing `UNSORTED` for the `advancementTabSortingMode`.

_Please note: The order of the advancement tabs only effects visible tabs. So there will be no empty spaces for advancement tabs a player hasn't unlocked yet. If you have sorted the advancement tabs like this `minecraft:nether/root, minecraft:end/root, minecraft:adventure/root, minecraft:husbandry/root, minecraft:story/root` but the player only has the `minecraft:story/root and the `minecraft:husbandry/root` tab unlocked the order of the tabs in game would look like this:_

<img width="966" alt="Screenshot 2023-09-20 at 12 55 35" src="https://github.com/thedead2/customadvancements/assets/62204843/c192bce4-a66e-4ed5-ad50-d2aa512fe78e">

_Only when the player has unlocked all advancement tabs the full ordering would be visible inside the game like shown above!_
