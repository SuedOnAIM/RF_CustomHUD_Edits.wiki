Compatibility feature for Player Armor  
**NOTE**  
The armor compatible elements do not have a canvas of their own. They must be put inside a canvas to render.  
I would recommend including the armor elements inside your health canvas.

### Armor Bar 
![image](https://user-images.githubusercontent.com/8041921/199261898-41fba04c-0ffb-445c-9b17-d630261a183d.png)
This is a bar that fills to track your current armor health.
**You must set the Fill Amount to zero** or else the armor bar will always display when the player does not use the Player Armor mutator.

### Armor Canvas Group
![image](https://user-images.githubusercontent.com/8041921/199262068-a2934614-56a0-419e-9c78-4cd34d8d7252.png)
The canvas group hides the other armor HUD elements when Player Armor mutator is not detected. Armor number displays your current armor health. Plate count displays how many armor plates you currently have.

### Mutator Configuration
Armor HUD elements do not need a configuration.