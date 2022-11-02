### What is Balance
Balance is a hidden stat in Ravenfield.   
All actors (players/bots) have 100 balance by default. When balance reaches zero, the actor falls over.

### Balance Bar
![image](https://user-images.githubusercontent.com/8041921/199267592-484bca0d-927a-4377-a2f8-ba6260ee60fd.png)  
The BalanceHUD has 4 game objects to it:   
* BalanceBG is the black background. It can be altered/removed.
* Red BG is the background color behind the balance health bar. It appears when your balance lowers. It can be altered/removed. Red BG should be the same size as Balance
* RedFlash is a warning color that appears when your balance is below half. It flashes by raising/lowering it's own transparency. Must edit CustomHUD_BalanceBar.lua to remove RedFlash. Color can be changed without editing the script. RedFlash should be the same size as Balance.
* Balance is the blue bar and displays your current balance health. Color can be changed without editing the script. 

### Mutator Configuration
![image](https://user-images.githubusercontent.com/8041921/199376201-02444220-b3c4-4814-a392-2369e8ef9cd0.png)   
Configuration requires:  
Bool id: balanceBarVisibility