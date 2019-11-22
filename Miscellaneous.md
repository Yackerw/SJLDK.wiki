# Player Spawns
Player spawns are defined by empty objects simply titled PlayerSpawn0 through PlayerSpawn32

# Multiplayer Compatibility
Objects can be set to sync online by using the "Sync Object" component. Most of what it contains is self explanatory, and you want to only use what's necessary; for example, an object that doesn't move shouldn't have "Sync Position" ticked. I want to bring special attention to "Sync Constant", however. Due to current limitations, you must set this on any objects which sync their animation as well. In the future, this will be changed. I also want to bring attention to "Sync Distance", this is the distance a player must be from an object before it will sync. Set this to something appropriate for your object, but refrain from making it too large, or you risk wasting bandwidth.  
Note, this "Sync Object" component also doubles as a "Culling Group" component. Do not attach both to one object at once.

# Moving Objects
You can make the player follow moving objects by simply attaching the "Moving Platform" component to them.

# Sky meshes
You can create custom sky meshes by assigning the object to layer 12 and centering it around 0,0,0. By default Unity will not let you assign Layer 12, you must create it and give it a name.

# Ramps
You can create SA2 style jump ramps as well. An example is available in LevelEditor/Examples/ExampleRamp in the LDK.  
Must be tagged "Spring", and have the component "Solid Ramp", values are as follows:  
* Reference Direction

Reference game object for the direction the player will fly in. Uses object's up.  
* Strength

Force the ramp sends you with.
* Spring

When this is ticked, it will use spring animations instead of ramp animations.
* Min Speed

The minimum speed required for you to be able to jump off the ramp.
* Can Act

When this is ticked, the player will be unable to input during the ramp.

# Grass
The "Grass Create" component will allow you to generate grass in your stage. Define the width and depth of the area to generate grass around, and it'll generate it on a surface below the object, relative to its rotation. You can also define a specific layer for it to generate grass on, and will ignore others.