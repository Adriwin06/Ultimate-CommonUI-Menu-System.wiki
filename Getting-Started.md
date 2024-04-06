## Installation
### With GitHub Desktop (Recommended to receive latest update)
1. Download and Install [GitHub Desktop](https://desktop.github.com)
2. Go to the [main page](https://github.com/Adriwin06/Ultimate-UE5-CommonUI-Full-Game-Menu-System) of this repositories
3. Click on the green "Code" button 

     ![Green Code Button Image](https://i.imgur.com/I0MAmOU.png)

4. Click on "Open with GitHub Desktop"
5. GitHub Desktop should open and you should see this prompt

     ![GitHub Desktop Prompt Image](https://i.imgur.com/Ay6z6io.png)

6. Set the path you want to install it and click "Clone"
7. Now your screen should be like this

     ![GitHub Desktop Image](https://i.imgur.com/SeJX53l.png)

8. Click "Show in Explorer" to access local files.
9. You can now launch the project with the .uproject file

## Update your local files 
### With GitHub Desktop
1. Open GitHub Desktop
2. At the top, Click "Fetch Origin"

     ![Fetch Origin](https://i.imgur.com/TV7ns9P.png)

3. If nothing change, you are up-to-date. If you now see "Pull Origin", then you are not
4. Now you just have to click on "Pull Origin", wait, and you are good to go

## If you have this Missing Plugins Modules error
![Missing Plugins Module Image](https://i.imgur.com/S0dAVLV.png)

### Description
I know this error exist, but I can't find why. 
By using those from my engine/plugins folder and by deleting those from the project it works, by doing the opposite no, and by copying those from my engine folder into the project's plugin folder and then deleting those from my engine/plugin it works, so far it seems logical, but except that GitHub Desktop tells me that there was no modification to any files... So I have no idea on how to fix this.

### How to fix it
1. Go to the [Requirements](https://github.com/Adriwin06/Ultimate-UE5-CommonUI-Full-Game-Menu-System?tab=readme-ov-file#requirements) section of the README.md

![Required Plugins Table Image](https://i.imgur.com/lv4KhA9.png)

2. Open the 3 Plugins links
3. Download them all
4. Add them all to you "Unreal Engine install path\UE_5.3\Engine\Plugins\Marketplace" folder
5. Open the project folder
6. Delete the "Plugins" Folder

Now it will use the Plugins from your engine instead of the project and it will work.