### Download and Installation
aight first off
major thanks to RadioactiveJellyfish! 

You will need the Unity 2020.3 Ravenfield modding tools installed first.
[![youtubethumbnail](http://img.youtube.com/vi/IIVo6dXu8lw/0.jpg)](http://www.youtube.com/watch?v=IIVo6dXu8lw "Setting Up Unity 2020.3 for Ravenfield Modding")


[Next, download RadioactiveJellyfish's scripts and example hud prefabs. You can find those in this link.](https://github.com/RadioactiveJelly/ravenfield-custom-hud)



Click on the green "Code" button then download zip
![customhud tutorial](https://user-images.githubusercontent.com/8041921/198894896-826614df-c40f-444a-97ae-12753b1c7ff7.png)
then unpack the zip file and put it in your Unity assets folder

[Download my version of the CustomHUD scripts/prefabs](https://github.com/SuedOnAIM/RF_CustomHUD_Edits/releases)
![customhud tutorial2](https://user-images.githubusercontent.com/8041921/198895802-9718d53c-d5e8-43d4-881b-273ee02db84e.png)
![customhud tutorial3](https://user-images.githubusercontent.com/8041921/198895805-05a906c2-1384-427e-9047-34f3e2b441bf.png)

And import the unitypackage

![tut p3](https://user-images.githubusercontent.com/8041921/191632791-14b82be9-b5da-416f-8e39-9cf9e4bcba8b.png)

[I recommend reading through RadioactiveJellyfish's wiki tutorial for the CustomHUD to get a general understanding of what everything does](https://github.com/RadioactiveJelly/ravenfield-custom-hud/wiki/Getting-Started)

### Actually Getting Started
To begin, you will need to make an empty game object in your hierarchy.
1. You can right click your hierarchy to see the menu.
![image](https://user-images.githubusercontent.com/8041921/198921872-3467f37d-31b5-40d9-9569-8a8e31abaa24.png)

2. Name it something you'll remember and easily find.

3. Next, add a Scripted Behaviour component.

4. Assign "CustomHUD_Main" to the source in your Scripted Behaviour. The script can be found in either Jelly's generic HUD scripts or in my HUD scripts folder.

5. Now add a Data Container component.
6. In the Strings parameter, set it to 2
7. Make the first id "hudName" 
8. Make the second id "hudVersion".

Here you can type the name and version of your HUD mod for debugging purposes.
![image](https://user-images.githubusercontent.com/8041921/198922293-42eb98b7-57f8-4b1c-b78c-38957dfe5297.png)

9. Drag and drop your HUD game object into the project files window to turn it into a prefab (blue cube icon)
![image](https://user-images.githubusercontent.com/8041921/198922677-85805553-72ee-4803-b75f-7bc6cf32a0ca.png)

10. Click on your prefab in the project window.
11. Then click on "Open Prefab" in the inspector window.
![image](https://user-images.githubusercontent.com/8041921/198922847-67e606df-ad2a-4d79-815c-382326acb970.png)

### Advice and Troubleshooting
You are now ready to make a custom HUD.
Just drag and drop the canvases into the hierarchy to set them up.

If you want your HUD element to be on a specific part of the screen, you must set the Rect. Transform to that general location.
In this example, I wanted the weapon HUD to be in the bottom right corner, so I set the Rect. Transform to bottom right.
![image](https://user-images.githubusercontent.com/8041921/198924676-8fd938fd-b7ce-4652-91c5-2889655d8721.png)

If you want to hide an element of the HUD, such as the Weapon HUD's semi/auto text, move it to be outside of the UI area (white border).
![image](https://user-images.githubusercontent.com/8041921/198936038-b8ab27a9-02e8-4a17-8a4b-251e0c318466.png)

Your HUD's hierarchy is important to keep in mind. Game objects lower in the hierarchy or children of game objects will display on top of other elements.
For example, if you have some text for your HUD and want a background image underneath it, your text must be lower or made a child of the background object.
![image](https://user-images.githubusercontent.com/8041921/199067244-5dc1b8a7-0d9e-48ff-8bff-56e6c7e80567.png)
![image](https://user-images.githubusercontent.com/8041921/199067340-275dc148-7e74-48ed-8c4b-4e9c630301ae.png)


If your HUD elements overlay the vanilla game's UI, such as the chat and kill feed showing over the weapon loadout menu here, 
![image](https://user-images.githubusercontent.com/8041921/199065834-c60dbf16-c14e-4903-9eef-ae391127368b.png)

you can fix the issue by changing the sort order to be lower than 11.
![image](https://user-images.githubusercontent.com/8041921/199066231-2b5048d7-563d-4035-a82e-1a696deba992.png)
![image](https://user-images.githubusercontent.com/8041921/199066420-eb65d778-4fcd-4855-b11a-3694d82f2945.png)

To convert an image into a sprite, select your image from the project window. Then click on texture type to convert it into a sprite. Open the "Advanced" tab and generate mip maps too.
![image](https://user-images.githubusercontent.com/8041921/199211044-c396733e-ce15-4f1a-8ef4-7d5ce57fbac9.png)

Mip maps preserve a sprite's look when the sprite is scaled down
![image](https://user-images.githubusercontent.com/8041921/199211732-f79c1a3e-6eda-42b6-be56-880e16503b62.png)

### Previewing your HUD


### Exporting your HUD
