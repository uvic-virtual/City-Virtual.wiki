Before beginning, you will need to make sure that SteamVR is downloaded and imported into your scene (if you're unsure about how to do this, read [Using SteamVR](https://github.com/uvic-virtual/City-Virtual/wiki/Using-SteamVR))

This process only requires two prefabs, two planes and a script.

The folder [City Virtual MovementwSteamVR](https://github.com/uvic-virtual/City-Virtual/tree/dev/City-Virtual_MovementwSteamVR) contains an example of this as well as an example of an elevated surface which can be applied to objects like stairs.


### 1 First, delete the main camera, we'll be replacing this.

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Teleportation/Delete%20main%20camera.png)


### 2 Find the Player prefab in SteamVR, and drag it into the asset hierarchy. This prefab contains the VR headset camera (replacing the main camera), as well as all necessary plugin and scripts for seeing the controllers, their colliders, etc.

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Teleportation/PlayerPrefab.png)


![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Teleportation/PlayerPrefabinHierarchy.png)


### 3 Next, find the teleportation prefab, and drag it as well into the asset hierarchy.

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Teleportation/TeleportingPrefab.png)

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Downloading%20and%20Using%20SteamVR/TeleportingPrefabinHierarcy.png)


### 4 Now, we'll need to make the surface that we'll be standing upon. This is essentially the same as our Terrain in the City Virtual map.


To do this, we'll make a simple 3D plane by right clicking anywhere in the asset hierarchy, hovering over "3D Object", and selecting "Plane".

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Teleportation/MakingPlane.png)


### 5 Now although we can stand on this plane, we cannot teleport upon it yet. 
To make our teleport-able surface, we'll start by duplicating our original plane (right-click on the object and select "Duplicate") and re-naming it to "Teleport Area"

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Teleportation/MakingTeleportPlane.png)

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Teleportation/NamingTeleportPlane.png)


### 6 We'll also need to raise our teleportation surface just a hair above the highest point on our plane so that it doesn't collide with the surface below it. You'll notice if it's not raise, it won't allow you to teleport.

In this case, our highest point is 0.00 on the y-axis, so we'll raise it to 0.01. If you wanted to make the top of a cube teleport-able, you would simply add 0.01 to its height (y-axis/ 2) and make that the value of the y-axis for the teleportation plane

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Teleportation/Raising%20the%20teleportation%20plane.jpg)


### 7 Finally, we'll make this upper surface ready for teleportation by dragging the "Teleport Area" script onto it in the asset hierarchy

![](https://github.com/uvic-virtual/City-Virtual/blob/dev/Screenshots%20for%20Wiki/Teleportation/TeleportAreaScriptinTeleportPlane.jpg)



## Now you're ready to teleport!


References:

_Create a VR Teleport system in your Unity game with the SteamVR Interaction System_ - Unity 3D College
https://unity3d.college/2017/07/18/create-a-vr-teleport-system-in-your-unity-game-with-the-steamvr-interaction-system/