This page is a Work in Progress
# Prerequisites
## Knowing the basics of Unreal Engine

I assume that if you're here, you already know at least the basics of this incredible engine. However, just to make it clear, you need to have a basic understanding of Unreal Engine before continuing. If you don't, I recommend checking out the [Unreal Sensei channel](https://www.youtube.com/@UnrealSensei/videos) to learn the basics, particularly [this video](https://www.youtube.com/watch?v=k-zMkzmduqI).

## Knowing a bit about CommonUI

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
You can either add them to your engine plugin folder or to your 