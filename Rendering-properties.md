Render Properties is a category to control how the image will be compressed and altered. These options have an massive impact on the shader size. Small computer or old graphic card may need low settings. I recommend tweaking the settings as much as possible to have a good render as well as low value (even more if you are a mapmaker and need this pack to be light)

## Compression method

There are 2 compression methods:
* Quaternization Compression (recommended)
> Will search for the best color palette among the image average colors.<br>
→ Color Palette Size is the number of color present in the final images.<br>
→ **Use Dithering** and **Better Quality** are very important for look and performances

* Color per pixels Compression
> Will search for each pixel the closest color using approximated RGB values.<br>
→ Color Available Per Channel is the amount of available value in each color channel. Note that you can find the theorical maximum number and the actual number of color when the image has been generated

## Render Resolution

The Render Resolution is the scaling factor of the raw image on the canvas. For instance, putting it to 50 will shrink the image by 50% and save the result.

<img src="https://github.com/Non0reo/ImgToShader/assets/70480609/177fb807-a9bc-4b3b-b448-2185615dc803" width="200px">
<img src="https://github.com/Non0reo/ImgToShader/assets/70480609/cc8d532d-8a04-47cc-a086-5503d0e7a583" width="200px">
<img src="https://github.com/Non0reo/ImgToShader/assets/70480609/10b8282b-cb17-4a4e-bc71-715597a38da6" width="200px">

The images represent the same render but with the Render Resolution respectively set to 10, 20 and 45
* For the Case Render Method, adding more pixel will significantly increase the number of tests in the shader, therefore making the shader heavier.
* For the Conditional Zone Render Method, adding more pixel will not necessarily add more tests if it's a render with few color, a pixel art or a logo. Note that if it is already a pixel art, feel free to set the Render Resolution to 100 as it will not change the size of the shader

## Render Method

As the Render Method is applied when the shader is generated, this parameter is located under the **Shader Config** section, on the left.
The Render Method parameter tell the shader how to store the pixels 

There are two different method:

* Case: Store for each pixel an associated color
* Conditional Zone: Try to find the best rectangular zone for same-color pixels.

Each Render Methods have their advantages and drawbacks, but it really depends of you use case, who will use the resources pack and mostly on what is drawn on the screen

To know what method to use, read the [Render Resolution paragraph](https://github.com/Non0reo/ImgToShader/wiki/Rendering-properties#render-resolution).
Try to tweak the values until you have a satisfying image and a low Case Count number.

More informations:
* The case method is quicker to load but is heavier to compile for your CPU as one pixel as always one color associated using a _switch_ statement (no optimisation).
* The zone method can be longer to load as the shader needs to first run the code before displaying it. And because this method uses a lot of _if_ statements, what's is why it's taking longer.
* Both methods have their advantages and drawbacks. Try to keep the Case Count as low as possible (Note that even if the case count with the Zone method is way lower than the case method, the resources pack will take more time to load). You should use the Segment method when you have a logo or an image with few colors in it. Although, if you have lots of colors or details in your render, you may want to use the Case method 