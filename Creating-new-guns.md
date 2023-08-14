Similar to other weapon systems, SPEARHEAD allows for any model in Roblox to be set up as a functional gun, albeit with some requirements.

_WARNING: This tutorial assumes you've at least familiarized yourself with the basics of using Roblox Studio. If you haven't, I would recommend watching some tutorials or messing around in a blank game beforehand. You should at least know how to use the Explorer and Property windows, and the basic tools._

## How to setup a new gun
- Start with placing a gun model in Workspace on some kind of flat surface, this will make it easier to set up the model.
- Grab one of the default gun models from SPEARHEAD, they're located in ReplicatedStorage > SPH_Assets > WeaponModels. You can use this model as a reference for what each part should look like and where it should be located.
- Make sure all parts inside your gun model are anchored.
### Grip
- Add a new part named "Grip" to the gun model, and preferably make it small and transparent. This part is typically placed close to the gun's trigger, but can be adjusted later if it doesn't look right in your character's hands. Make sure this part is facing the same direction as the gun.

> A typical Grip placement on an M4 derivative rifle.
![GripPic1](https://github.com/Nyemse/SPEARHEAD/assets/90153886/5a0b29da-5685-43e4-86d0-23f92827f6d8)
### AimPart
- Add a new part named "AimPart" to the gun model. This part is used as a reference point for lining up the sights and your camera.
- Lining up an AimPart can be difficult on some guns, so I trick I frequently use is to add a BlockMesh to the AimPart with a scale of 0.1,0.1,100. This can help get an idea of where the camera will be looking when aiming.

> These settings on a BlockMesh will create a long line in the direction the AimPart is facing.
![aimPartPic1](https://github.com/Nyemse/SPEARHEAD/assets/90153886/8cee82dc-acc3-4094-bbe7-570725e3edbc)