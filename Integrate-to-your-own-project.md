This page is a Work in Progress and hasn't been updated since a lot of commits so it might be a bit outdated. I recommend you to see how it's done in the base project for each steps, and just copy how it's done for the base project in you own.
Images are hosted on [Imgur](https://imgur.com/a/uSESDBa)
# Prerequisites
## Knowing the basics of Unreal Engine

I assume that if you're here, you already know at least the basics of this incredible engine. However, just to make it clear, you need to have a basic understanding of Unreal Engine before continuing. If you don't, I recommend checking out the [Unreal Sensei channel](https://www.youtube.com/@UnrealSensei/videos) to learn the basics, particularly [this video](https://www.youtube.com/watch?v=k-zMkzmduqI).

## Knowing a bit about Common UI

It would be helpful to have some knowledge of CommonUI before continuing. You can do this by [watching this livestream](https://www.youtube.com/watch?v=TTB5y-03SnE). However, if you are already experienced with UE5, you could probably learn on the go by reading this Wiki and browsing through the project files.

# Integration
## Setting up CommonUI in your project
1. Go to Edit>Plugins and search for CommonUI

     ![Plugins Common UI search](https://i.imgur.com/2IdwGpu.png)

2. Enable it

     ![Common UI Plugin](https://i.imgur.com/TH3XFnx.png)

3. Restart the Engine

     ![Restart Engine Prompt](https://i.imgur.com/PqIXxJI.png)

4. Once restarted, go to Edit>Project Settings and search for "Viewport"

     ![Project Settings, Viewport search](https://i.imgur.com/7s6yP34.png)

5. Change the "Game Viewport Client Class" to "CommonGameViewport"

     ![Change Game Viewport Cilent Class](https://i.imgur.com/o3hqUiA.png)

     ![to CommonGameViewportClient](https://i.imgur.com/yAjPpbn.png)

6. You will be prompted to restart the editor, so do it by clicking on "Restart Now"

     ![Restart Requiered Prompt](https://i.imgur.com/cCMkJEw.png)

## Adding the Plugins
1. You can either add them to your engine plugin folder or to your project folder. More details [here](https://github.com/Adriwin06/Ultimate-UE5-CommonUI-Full-Game-Menu-System/wiki/Getting-Started#how-to-fix-it)
2. Enable them all in your project before continuing
3. Close your project

## Adding the files to your project
1. Open the local files of my project by clicking on "Show in Explorer" with GitHub Desktop

     ![GitHub Desktop show in explorer image](https://i.imgur.com/DyzePJX.png)

     ![Local Files Image](https://i.imgur.com/SWeqnqU.png)

2. Go to \content\ and copy the CommonUI folder

     ![Copy CommonUI folder image](https://i.imgur.com/9Bvnp1r.png)

3. Go to the \content\ folder of your project and paste it

![Your project content Image](https://i.imgur.com/Gjg95Jy.png)

## Setup your Project Settings for these new files
1. Open your project again
2. Go to Project Settings>Game>Common Input System

     ![Common Input System Settings Image](https://i.imgur.com/mNevAvO.png)

3. Change the parameters to be the same as in my project, so as I am writing this:
     1. Set Input Data to "CU_InputData"

          ![Set Input Data Image](https://i.imgur.com/qC1ojat.png)

          ![CU_InputData Image](https://i.imgur.com/E6LoKQ6.png)

     2. In Platform Input>Windows>Default>Controller Data, add everything so it looks like this

          ![Blank Controller Data Settings Image](https://i.imgur.com/NaRCSth.png)

          ![Filled Controller Data Settings Image](https://i.imgur.com/IhPaJjz.png)
     3. Enable "Allow Out Of Focus Device Input"

4. Go to Project Settings>Plugins>Common UI Editor

     ![Common UI Editor](https://i.imgur.com/WPfmvX5.png)

5. Again, change the parameters to be the same as in my project, so as I am writing this
     
     ![Filled Common UI Editor Settings Image](https://i.imgur.com/XdTcDzN.png)

6. Go to Project Settings>User Interface

     ![User Interface Settings Image](https://i.imgur.com/kdwyBcr.png)

7. Set "Render Focus Rule" to "Never"

     ![Render Focus Rule Setting Image](https://i.imgur.com/0YrdKIs.png)

8. Go to Project Settings>Maps & Modes

     ![Maps & Modes Settings Image](https://i.imgur.com/tMGWCMP.png)

9. Set Both Maps to "LVL_Frontend"

     ![Maps & Modes Settings Changed Image](https://i.imgur.com/Qy2KO6f.png)

## Adapting your code
1. If you have a custom Player Controller, open it

     ![Player Controller Image](https://i.imgur.com/MdoOEUt.png)

2. Add these nodes

     ![Nodes to add Image](https://i.imgur.com/4dtzutq.png)

3. Go to Content\CommonUI\Widgets

     ![Content\CommonUI\Widgets Image](https://i.imgur.com/n4Py9pg.png)

4. Open UI_MainMenu

     ![UI_MainMenu Image](https://i.imgur.com/VEEaclM.png)

5. Go to Graph on the top right

     ![Graph Button Image](https://i.imgur.com/28v7Y7y.png)

6. Set the "Level" variable to the level you want people to access via the main menu

     ![Side Panel](https://i.imgur.com/wi4yjg4.png) 

     ![with selected level](https://i.imgur.com/nONi5jz.png)

     ![Level set](https://i.imgur.com/9OhiKKc.png)

## Adding Inputs
1. Open your Character Blueprint
     ![Character Blueprint Image](https://i.imgur.com/mWoSujx.png)

2. Add the inputs you want to open the pause menu with, mine are these

     ![Pause Inputs Image](https://i.imgur.com/mWoSujx.png)

3. Add those nodes and connect them to your Inputs Actions

     ![Nodes to add Image](https://i.imgur.com/sCVV0km.png)

4. You are good to go! Enjoy! 

The only little problem is that volumes slider in the "Audio" settings won't work. I will make another tutorial on how to make them work later.