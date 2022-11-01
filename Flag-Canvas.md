### Overlay
Currently doesn't work lmao  
It's supposed to replace the "EAGLES CAPTURED FLAG B" text that appears on screen.   
But for now, I recommend disabling it by unticking the check box.
![image](https://user-images.githubusercontent.com/8041921/199292488-db171f8c-8931-4e61-b79c-d17572022aab.png)

### Capture Indicator
_captureIndicator is the main game object for displaying the flag capture indicator.  
If you want to change the team color, you must enter the hexadecimal code in the data container's string parameter. You can use the color parameter to choose a color and find the hexadecimal code.
![image](https://user-images.githubusercontent.com/8041921/199281900-cf490fea-d9cf-4f3c-82ff-310f5d72fc60.png)

### Flag
Flag is the flag icon that will display which team owns the current flag. The original flag image must be white to support team colors.
![image](https://user-images.githubusercontent.com/8041921/199293212-5acf65e6-195c-49dc-b015-3d3c8f08c81e.png)

### Name
Name is the name of the current capture point. It does not have team color support and will be whatever color you assign it.   
Text is currently unused and can stay disabled.
![image](https://user-images.githubusercontent.com/8041921/199286922-106f9a09-2011-44a7-9439-43f126a1329e.png)

FlagBG is a background sprite I used for the Battlefield 3 HUD. You can enable it if you want a background for the capture point name.   
I assigned a material to the background that makes it look like a glow. The material will need to be removed if you don't want this effect.   
![gif](https://thumbs.gfycat.com/RightForcefulAurochs-size_restricted.gif)  

### Fill
Fill displays the flag's capture progress. In the prefab, it is the blue, smaller circle circle.  
You can change how the sprite is filled by adjusting the fill settings. Make sure the image type is set to "filled" to work.
![image](https://user-images.githubusercontent.com/8041921/199295273-193311f6-d4cd-447b-a1e9-8719dd63e2cd.png)

Flag Outer is just a sprite of a circle. I made it for aesthetic purposes.

### Mutator Configuration
Flag indicator elements do not need a configuration.