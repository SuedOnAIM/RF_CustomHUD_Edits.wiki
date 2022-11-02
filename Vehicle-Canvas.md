### Vehicle Health Bar
![image](https://user-images.githubusercontent.com/8041921/199388879-0a872bf5-b0cf-415b-8278-1b6f2249d2ee.png)
Displays your vehicle's current health as a bar.     
Has three game objects to it:   
* HealthBG is the black background. It can be altered/removed.
* Red BG is the background color behind the vehicle health bar. It appears when your health lowers. It can be altered/removed. Red BG should be the same size as Health.
* Health is the orange bar and displays your current vehicle health. Color can be changed without editing the script. 

### Vehicle Name and Health
![image](https://user-images.githubusercontent.com/8041921/199389369-034db83a-d431-4258-afcd-964e3771ae99.png)     
The VehicleHUD is made of two text objects.   
* VehicleName displays the name of the current vehicle.
* VehicleHealth displays the current health of the current vehicle out of 100. At full health, the number will display 100.   

If you want the VehicleHealth to display the actual current health, you will need to edit the CustomHUD_Vehicle.lua script.    
![image](https://user-images.githubusercontent.com/8041921/199389978-a3036278-d1bc-4932-8785-49fa5865599d.png)

### Mutator Configuration
![image](https://user-images.githubusercontent.com/8041921/199393084-599202a3-43a7-4249-8a2c-3b3e922d1a7b.png)

Configuration requires:     
Bool id: vehicleHUDVisibility