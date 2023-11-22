This generator is very easy to take in hands, especially for basic actions like modifying the color of elements

## Modify default loading screen

Let's go through the option to modify the generation.

### Canvas Size

The size of the canvas is mostly visual for the average usage, though it is quite important when you upload images.
By default, the size of the canvas is automatically set to a 16:9 aspect ratio. But it can be deactivated by unchecking the button next to the width parameter

### Elements color

To modify a element color, click on the corresponding color square. Default color are available but you can set your own.
Minecraft has this option call _Monochrome Logo_ which make the loading screen background black. The `Enable monochrome compatibility` allows apply the color modification (made with the background color picker or when an image has been uploaded). Even though this option can make your resource pack accessible for the most people, there is one known drawback: the option affect other elements like the sky glass or some gui elements.

* **IMPORTANT: Minecraft does not just render the logo on top of everything else, but instead multiply the logo color with what is behind. That's why the desired color may seems off. If you want a more accurate color, I recommend for now to modify yourself the logo and import it as an image. Click [here](https://raw.githubusercontent.com/Non0reo/ImgToShader/master/assets/img/mojangstudios.png) to get the Mojang Logo.**

### Preview logo size
For preview purpose only. Default on 'Auto'. Recommended to not be changed.

## Modify export properties

### Resource pack name
The name the resources pack will have when downloaded

### Pack Version
The version number in the `pack.mcmeta`

### Export Render
Can be set on case or segments
* Case: Will assign a color for each pixel individually _(Good when rendering details)_
* Zones: Will make the longest horizontal line with a certain color _(Good for small images, logo. Work also with bigger images)_

Both methods have their advantages and drawbacks. Try to keep the Case Count as low as possible (Note that even if the case count with the Zone method is way lower than the case method, the resources pack will take more time to load). You should use the Segment method when you have a logo or an image with few colors in it. Although, if you have lots of colors or details in your render, you may want to use the Case method 