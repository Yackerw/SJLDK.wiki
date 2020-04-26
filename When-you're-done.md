# Some last in-editor stuff
Before building a stage, you always want to go to "Assets/Build Culling Groups" with the scene open. This is not only necessary for culling to work, but also several other features, so be sure to do it.

![](https://i.imgur.com/485CIgf.png)

You may also desire to build lighting and occlusion culling for the stage, but that is more general Unity stuff that won't be covered here.

You can also adjust where the player goes during the end screen. You just have to create an empty object named EndPoint, and the player will go to it--with the same rotation as well.

# How to get your stage in-game
To begin, make sure your stage is saved, and you have ran "Build Culling Groups". Once these are done, go to the scene in the project explorer in Unity, and give it an asset bundle. You can find this in the bottom part of the inspector. You can name it what ever you want. Then, you want to go to "Assets/Build Asset Bundles". This will create the asset bundle under the name you gave it in Assets/AssetBundles.

Now, you want to create a folder for your stage in your Stages folder in Sonic Journey. Inside there, you can place the asset bundle, renamed to "stage" (no extension), and create a "stage.ini" file. The file can hold some parameters:
* name

The name of the stage
* description

The in-game description of the stage.
* crank

The time in seconds for a C rank to be achieved.
* brank

The time in seconds for a B rank to be achieved.
* arank

The time in seconds for an A rank to be achieved.
* srank

The time in seconds for an S rank to be achieved.
* ringtime

The conversion rate of rings to time subtraction in the end of the level stats.

All the parameters are case-sensitive, and space sensitive. Example stage.ini:


name=Emerald Coast  
description=The classic level that introduced Sonic into the 3D realm.  
crank=130  
brank=100  
arank=80  
srank=70  
ringtime=0.15

In addition, you may place "music.ogg" and "music.loop" files in the folder. music.ogg being the music file, and music.loop determining the loop point for the music. It is plaintext, and in terms of audio samples.