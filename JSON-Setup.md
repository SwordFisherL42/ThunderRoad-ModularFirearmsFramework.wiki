### Introduction

You can find example JSON files in the repository under `/json_templates/`. Setup these parameters to match the Custom References and animations/sounds on your item prefab (see item setup guides). Some parameters are not specific to your prefab, but instead affect how the weapon will behave in-game (projectile item, recoil, accepted ammo, etc).

### Pre-Requisites

Firstly, you will need to make sure you have a compiled version of the plugin. If you want to use the latest public release, you can [download it here](https://github.com/SwordFisherL42/BAS-Modular-Firearms/releases).

Alternatively, you can edit the source code and compile your own version. Either way, you will need the plugin as a DLL file, by default it is named `ModularFirearms.dll`. If you want to avoid conflicts with other mods, you can rename this DLL to something else.

When setting up the JSON files make sure you reference the correct DLL filename. The default namespace is `FishersFirearmsModular`, so all of your module imports will look something like this:

```
  "modules": [
    {
      "$type": "FishersFirearmsModular.ITEM_MODULE_YOU_ARE_USING, YOUR_DLL_NAME_HERE",
      "PARAMETER1": 1,
      "PARAMETER2": "some_string",
      "PARAMETER3": ["ex", "etc"]
    }
  ],
```
So, if I named the DLL`AmazingFirearms.dll`, and I wanted to setup the `ItemModuleAmmo` module on my item, it would look like this:
```
  "modules": [
    {
      "$type": "FishersFirearmsModular.ItemModuleAmmo, AmazingFirearms",
      "ammoType": 1,
      "bulletMeshID": "bulletMesh",
      "handleRef": "bulletHandle"
    }
  ],
```
You can see actual examples below, and template files [in the repository here](https://github.com/SwordFisherL42/BAS-Modular-Firearms/tree/master/json_templates).

### Ammo JSON
Modular ammo can be broken down into two modules/classes. Individual bullets and quick loaders. Make sure you use the appropriate module for each.

#### Individual Bullets
Place a `ItemModuleAmmo` module on the weapon. The setup for these is fairly straight forward. Make sure that the `ammoType` matches the one in the revolver JSON, and set the custom reference IDs to match your unity prefab
![individual bullet JSON setup](https://i.imgur.com/rM5euXR.png)

#### Quickloaders
_Under Construction_


### Revolver JSON
Refer to the [Unity Prefab guide for revolvers](https://github.com/SwordFisherL42/BAS-Modular-Firearms/wiki/Item-Setup:-Revolvers). You will need to make sure your item is setup with the required GameObjects, Components, and Custom References. Once you are satisfied with your Unity prefab, you will need to make sure that the JSON definition matches all of your custom references. If any required components are missing or referenced incorrectly, the item may not work.

The following parameters are independent of your item prefab:
 - `ammoType`: Integer which can be any value, just make sure it matches the same value as the modular ammo
 - `lockFiringToAnimation`: If `true`, the weapon will only fire once the "fire" animation is complete.
 - `firingDelay`: if `lockFiringToAnimation` is `false`, wait this many seconds before firing the weapon.
 - `spinToRandomBullet`: Boolean to control "Roulette" function that spins the chamber to a random position on close.
 - `gestureEnabled`: Boolean to control if the flip-to-close gesture is enabled
 - `minGestureVelocity`: Minimum velocity to trigger the flip-to-close gesture
 - `bulletForce`: Scalar mulitplier for the force applied to projectiles emitted from the MuzzlePoint
 - `recoilForces`:  min/max values of X, Y, Z recoil forces appiled to the RigidBody of your weapon
 - `recoilMult`: Scalar multiplier for `recoilForces`
 - `hapticForce`: Value passed to the short haptic force function (controller vibration)
 - `projectileID`: Catalog ID ("id" in the JSON definition) of the object which is spawned and propelled from the MuzzlePoint.
 - `animationSpeed`: Multiplier to scale the speed of all animations on your object

Make sure that you also include a Quiver module on the item to manage the HolderDefinition on the chamber, which will hold the modular bullets. Set `quiverProjectileID` to the appropriate item ID of your modular ammo.

![Edit these values to align with the item prefab you created](https://i.imgur.com/3QJ4gl1.png)