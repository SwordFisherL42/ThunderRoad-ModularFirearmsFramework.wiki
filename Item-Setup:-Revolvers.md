# Modular Revolver Configuration Guide
This page will outline the basic setup and requirements for an item prefab to integrate with the `ModularFirearms.dll` plugin, specifically the `ItemFirearmRevolver` class. 

[__Example Prefab Download__](https://drive.google.com/file/d/1fk33gRnrz08_HNCXdctI6hRc7cnAnWH2/view?usp=sharing)
(Note: If you want to try this example file, you need to use the `BasAssetsCreator` SDK from Kospy)


## Required Components: `MuzzlePoint` GameObject + Animation Controller on `Mesh`
![Required Gameobject Components](https://i.imgur.com/GWK40SB.png)

### 1) `MuzzlePoint`
This is a transform which will set the reference position/rotation for bullets being fired from the weapon. Normally, you would want this object placed in front of the gun barrel, with the Z-axis (blue arrow) facing forwards.

Additionally, you can have a `MuzzleFlash` particle system object as a child on this transform. This particle system will be played when the bullet is fired. 

![Muzzle Point Setup](https://i.imgur.com/5nc3TmJ.png)

### 2) Animation Controller on `Mesh`
You will need to setup the animation controller on your prefab to align with the following animation state-flow. Create enough `idle_` and `fire_` animations for each bullet in your chamber. In this example, we are using S&W500 which has five bullets.

![Animation Controller Setup](https://i.imgur.com/tXAnABh.png)

You can define different names for your animations, you just need to make sure that you update those references in the item JSON.

### 3) HolderDefinition on your "Chamber" `Mesh` object
Lastly (and most importantly) you will need to setup a holder definition on the mesh component which you want to have your bullets inserted into. You will most likely have a different transform for each holder slot. If you want a guide on this process, see [Alesha's Guide on Quivers/Sheaths ](https://docs.google.com/document/d/1iR27yZ8JTtZ83Rw7C0x-cPZiatvmCNvZMVjt9Fl-YL0)
![Holder Definition for Chamber Bullets](https://i.imgur.com/uwI2rVW.png)

## Required Custom References
You will need the following Custom References on the item definition. Some are optional  (like MuzzleFlash), but nice to have. They do not need to be named exactly the same, but if you change these names you need to reference the correct strings in your item JSON.
![Required Custom References on Item Definition](https://i.imgur.com/PLnrF9q.png)