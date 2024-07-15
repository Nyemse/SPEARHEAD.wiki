A couple of animation rigs are included with Spearhead, these can be used for creating custom animations for the types of weapons featured.

***

# Animation requirements

### Equip animations
Equip animations must have their first keyframe named "Equip". This is used to tell when the equip animation has started playing.

### Reload animations
There must be a MagIn keyframe name, once this keyframe is reached the gun's ammo will be updated and the chamber animation will play if auto chamber is enabled.

### Chamber and BoltClose animations
One keyframe must be named SlideRelease, this will take a bullet from the magazine and chamber the gun. (This keyframe name can actually be used in any animation and it'll work the same, so you can get creative with it if you'd like

***

# Creating custom animation rigs

First duplicate one of the existing rigs and delete the gun from it. It should look like this.

![image](https://github.com/user-attachments/assets/75f4a1ca-f26f-4f61-943d-c7333edb3a8f)


Next, you'll need to prepare a gun model. Make sure it at least has a Grip, and then any other parts you intend on animating.

![image](https://github.com/user-attachments/assets/5a7f3baa-13be-4315-b105-a6e9ea908626)

Weld any static parts to the Grip, and attach any parts to the Grip that need to be animated with a Motor6D.
I would recommend using [Wunder_Wulfe's Constraint Editor](https://create.roblox.com/store/asset/804263305/Constraint-Editor) as it can speed up this process significantly.
