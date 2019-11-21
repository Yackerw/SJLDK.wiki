To understand how to utilize these, see the Trigger Activators page.

# Kinds of trigger receivers

Triggers here will be listed by tag, and then be given their component (if applicable)
* Anim

Utilizes the Object Animation component. Plays an animation on attached object decided by the Animation Name variable.
* Music

Utilizes the Change Music component. Changes music to load the file pointed to by the "Music" variable, relative to the stage directory, at the volume dictated by the "Volume" variable, 0 being silent and 1 being full volume.
* CameraChange

Utilizes either the Relative Camera, Cutaway Camera, or Camera Coercion components, which will all receive their own sub-sections now.
1. Relative Camera

The "Reference" variable points to an object that acts as a reference for the camera rotation, "Transition Time" is how long it takes for the camera to go from its previous state to following the new values, "Position" is how the camera will position itself around the player, "Can Rotate" dictates whether or not the player can rotate the camera while in this mode, and "Normal Relative" will dictate whether or not the camera will rotate with the surface the player is on.

Set the "Reference" variable to nothing and when the trigger is activated it will turn off relative camera instead.

2. Cutaway Camera

The "Reference" variable points to an object that the camera will follow. "Return Reference" is only applicable when "Reference" is set to nothing, it determines which direction the camera will face when it returns to the player. "Transition Time" is how long it takes for the camera to go from its previous state to following the new values. "Face Player" will cause the camera to always look at the player.

Set "Reference" to nothing and when the trigger is activated it will turn off cutaway camera instead, utilizing the "Return Reference" to determine which direction the camera will face when returning to the player.

Known issue: the camera will not follow an animated object as it animates, it will only use its initial position when the trigger is activated. This will be changed in a future update.

3. Camera Coercion

The "Dir" variable indicates which direction on the Y axis for the camera to rotate to. "Strength" will determine how quickly it achieves that rotation.

Unlike the other 2 camera types, Camera Coercion will only activate if the player hasn't voluntary moved their camera in a few seconds. It's intended to help guide players down the correct path while maintaining freedom over their camera.
* Warp

Utilizes the "Warp Values" component. The "Target" variable holds a reference to an object for the player to be warped to. Position and rotation will follow this object. "Maintain Speed" will allow the player to maintain their speed after the warp. "Fade Time" will determine how long it takes for the screen to fade out and back in; set to 0 for an instant warp.
* ModeChange

Utilizes the "Mode Setter" component. This is intended for radical gameplay changes; currently only 2 modes exist, the default mode at mode 0, and the "Extreme Gear" mode at mode 1.
* CanAct

Utilizes the "Action Disabler" component. This will disallow any player input, and can be utilized for psuedo-cutscenes. Ticking the "Can Act" variable on will enable player input, while un-ticking it will disable it. Input will be disabled until the player interacts with another trigger that re-enables it.