### Health Canvas
![image](https://user-images.githubusercontent.com/8041921/199326732-fbb3e90a-b021-47d9-8a45-3e43841b50d4.png)
The HealthBarHUD has 5 game objects to it:   
* HealthBG is the black background. It can be altered/removed.
* Red BG is the background color behind the player health bar. It appears when your health lowers. It can be altered/removed. Red BG should be the same size as Health.
* RedFlash is a warning color that appears when your health is below half. It flashes by raising/lowering it's own transparency. Must edit CustomHUD_HealthBar.lua to remove RedFlash. Color can be changed without editing the script. RedFlash should be the same size as Health.
* Health is the blue bar and displays your current player health. Color can be changed without editing the script. 
* Overheal is a compatibility feature from [Enhanced Health System](https://steamcommunity.com/sharedfiles/filedetails/?id=2535267658). When your current health is over 100, the Overheal bar will fill and overlay the health bar. Overheal's fill needs to be set to 0 for it to be compatible.

### Health Mask Canvas
![image](https://user-images.githubusercontent.com/8041921/199338877-897c6d76-1050-419d-9ba4-1b2f1bf4a229.png)   
This canvas is an alternative health bar that uses a non-rectangular display and also includes a Numerical Health display.  
To make this shape, you need an image with a mask component.  
Then make the Health Bar and its game objects a child of the mask.

### Numerical Health
![image](https://user-images.githubusercontent.com/8041921/199341954-549866c8-3da7-4cbf-8195-50d928552e0b.png)
Numerical Health displays how much health the player has as a number.    
The NumericalHealth object houses the script to display the current player health. It also includes a data container with a color change bool. Enabling the color change option makes the number turn red as player health lowers.   
CurrentHealth is a text object.

### Mutator Configuration
![image](https://user-images.githubusercontent.com/8041921/199376266-2318d1ab-995b-4588-b726-91ea655fb4ed.png)    
Configuration requires:  
Bool id: healthBarVisibility