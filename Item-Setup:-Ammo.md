# Modular Ammo Configuration Guide

The prefab setup for the modular ammunition is fairly straightforward.

You will need the following components on the object:
 - A mesh which you can toggle after the ammo is consumed
 - A handle for the player to interact with the object
 - Custom References on item definition for both objects

[__Example Prefab Download__](https://drive.google.com/file/d/1_aeBrcCy8tD99mZTU3Czf-BsXPGNjalO/view?usp=sharing)
(Note: If you want to try this example file, you need to use the `BasAssetsCreator` SDK from Kospy)

Item hierarchy:

![item hierarchy](https://i.imgur.com/2iG4kIe.png)

Mesh to toggle:

![mesh toggled once bullet is fired](https://i.imgur.com/PRETEzq.png)

Custom References:

![custom references](https://i.imgur.com/nrwpuBK.png)

JSON definition, you can find an example template in the code repository under `json_templates`:

![JSON definition setup](https://i.imgur.com/rM5euXR.png)