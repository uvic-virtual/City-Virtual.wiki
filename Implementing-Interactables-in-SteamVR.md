Like implementing teleportation in SteamVR, you will need to make sure that SteamVR is downloaded and imported into your scene before you begin (if you're unsure about how to do this, read [Using SteamVR](https://github.com/uvic-virtual/City-Virtual/wiki/Using-SteamVR)).

If you haven't yet implemented teleportation into your scene, it is highly recommended that you do so first, as steps 1. and 2. are essential to implementing interactables in SteamVR.



## 1 Select the object that you would like to make interactable

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Interacting%20and%20teleportation/SelectObjectToInteract.png)


## 2 Search and add the following scripts to the interactable (order does not matter):

### Rigidbody
This script essentially adds virtual gravity to an object. ie. It will fall to the ground if there is nothing beneath it.

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Interacting%20and%20teleportation/InkedInteractionScriptsPt1.1.jpg)


### Mesh Collider
Make sure that Convex is checked. This makes sure that the object doesn't pass through other object, like the ground. 

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Interacting%20and%20teleportation/InkedInteractionScriptsPt1.2.jpg)


### SteamVR Throwable
Without this script, objects will simply return to their origin position when they are let go of 

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Interacting%20and%20teleportation/InkedInteractionScriptsPt2.1.jpg)


### SteamVR Interactable

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Interacting%20and%20teleportation/InkedInteractionScriptsPt2.2.jpg)


### Velocity Estimator

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Interacting%20and%20teleportation/InkedInteractionScriptsPt2.3.jpg)


If you'd like to see more examples of different types of interactables and the possibilities that SteamVR offers for them, please check out the sample scene for interaction that comes included with SteamVR.

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Interacting%20and%20teleportation/InteractionScene.png)