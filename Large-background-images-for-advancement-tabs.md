Large Background images is something I saw requested a while ago on reddit. And I thought I might as well give it a try. It just makes the advancement tabs more visual appealing to the eye instead of the old, boring, endless repeating 16 x 16 px wide textures used by minecraft.

***

### Enabling large background textures:
Enabling a large background texture for an advancement tab can be simply done by stating inside the `display` section of an root advancement ".json" file: `"largeBackground": true`. This indicates for the mod to override the vanilla behaviour. Instead of repeating the specified texture of the `background` field endlessly, the provided texture will completely fill the background of the advancement tab which looks in-game like this:
<img width="966" alt="Screenshot 2023-09-26 at 12 18 56" src="https://github.com/thedead2/customadvancements/assets/62204843/b5c90b56-93b9-4499-94de-16436683f1e7">


***

### Additional options:
As you may notice in the image above, the background image of the advancement tab looks a little bit distorted. This is because by default 
the images width and height gets adapted to the width and height of the advancement screen, resulting in an image that might be stretched or compressed to fit the size of the screen.
If you don't like that, you can add two additional fields to the `display` section of the advancement ".json":
- `"shouldBgClip": true` indicates to the mod that the given background texture should not be distorted when rendering it to the size of the advancement tab. 
- `"bgRatio": <some_number>` tells the mod the aspect ratio of the background image. This is used to keep the relative width and height of the image to the advancement screen.

_You can determine the aspect ratio of your image by simply dividing the width of the image through the height of the image._

If you calculated correctly and have stated **both** fields (`"shouldBgClip": true` and `"bgRatio": <some_number>`) correctly inside the `display` section of an root advancement ".json" file, the mod will use the height of the advancement screen for the height of the background image and a relative width to the height calculated with the given aspect ratio. This looks in-game like this:

<img width="966" alt="Screenshot 2023-09-26 at 12 30 49" src="https://github.com/thedead2/customadvancements/assets/62204843/1b43c9fa-77c8-4962-84c5-278bab7df489">

As you can see, the background image doesn't get distorted anymore. Instead it gets clipped on the left and right side to fit the width of the advancement screen.

_Important: You have to specify **both** fields (`shouldBgClip` and `bgRatio`) inside the `display` section in order for this to work. If you would only specify the `shouldBgClip` the resulting image would still be distorted, as the mod would simply assume an aspect ratio for the image of 1._

An example of how the ".json" file for a root advancement has to look like in order for this to work is as follows:
<img width="884" alt="Screenshot 2023-09-26 at 12 46 22" src="https://github.com/thedead2/customadvancements/assets/62204843/aa180019-136a-4f34-8f55-79ac2f2795bc">

_Note that you have to use the decimal dot for the number of the `bgRatio` field._