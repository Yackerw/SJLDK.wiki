# How to utilize culling
Custom culling options are present in Sonic Journey. These can be utilized for regular culling purposes, or even having multi-part stages in the same level. This page will detail on how to use them.

### Player Interaction
To create an object that culls others, it must be a trigger collider, given the tag "Culling", and given the component "Journey Culling".
* Journey Culling

This component will handle the enabling and disabling of culled objects. You can adjust the "Cull Objects" variable to hold as many objects as you'd like, and when the player is outside of the "Journey Culling" object it will disable these, and when inside it will enable them.

### Culling Group
Culling groups are a component that must be assigned to any object with collision, or is the parent of any gameplay based object and will be affected by culling. It is also one of the only ways to preserve hierarchy among gameplay based objects (though they can't be childed to each other still!) should you want to have, say, a moving platform with springs, you can attach this component to the moving platform, even if it's not going to be culled out.