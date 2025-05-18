# Animation Requirements

### Reload animations
If the gun is mag-fed, there must be a MagIn keyframe name. Once this keyframe is reached the gun's ammo will be updated and the chamber animation will play if auto chamber is enabled.
If the gun uses a bullet or shell insert animation, there must be a BulletInsert or ShellInsert keyframe to signify when the round was added to the gun.
If the gun is loaded using a clip, there must be a ClipInsert keyframe.

### Chamber and BoltClose animations
One keyframe must be named SlideRelease, this will take a bullet from the magazine and chamber the gun. (This keyframe name can actually be used in any animation and it'll work the same, so you can get creative with it if you'd like. For guns requiring bolt open animations you must include a BoltOpen keyframe. There is also an optional SlidePull keyframe that can be added, this will cause the gun to eject a shell when this keyframe is reached.

The Mosin M1891 included with SPH uses nearly all of these keyframes, and is a great reference if you're trying to make a bolt action gun.

***

# Playing Sounds in Animations
In order for a sound to play in an animation, there needs to be a Keyframe in the animation and a Sound in the gun's Grip with the same name. As long as those two things share the same name, the sound will play when that Keyframe is reached. In the Roblox animation editor, you can rename keyframes by right click on them in the timeline.

***

# Creating Custom Rigs

If an animation requires a model or movement that isn't available on existing rigs, this guide shows how to make a new rig for those animations.

***

1. Duplicate one of the existing rigs and delete the gun from it. It should look like this.

![image](https://github.com/user-attachments/assets/75f4a1ca-f26f-4f61-943d-c7333edb3a8f)

***

2. Next, you'll need to prepare a gun model. Make sure it at least has a Grip, and then any other parts you intend on animating.

![image](https://github.com/user-attachments/assets/5a7f3baa-13be-4315-b105-a6e9ea908626)

***

3. Weld any static parts to the Grip (With either a Weld or WeldConstraint), and attach any parts to the Grip that need to be animated with a Motor6D.
I would recommend using [Wunder_Wulfe's Constraint Editor](https://create.roblox.com/store/asset/804263305/Constraint-Editor) as it can speed up this process significantly.

![image](https://github.com/user-attachments/assets/5918ae7a-49aa-4262-94df-8b753f463e28)

For any guns that will be using this animation, make sure all moving parts are listed in their rigParts setting in their WeaponStats module.

![image](https://github.com/user-attachments/assets/9bf1e00c-f509-408e-8cb5-de27ab8f37a6)

***

4. Unanchor the gun model, and add it to the rig.

![image](https://github.com/user-attachments/assets/9143fcaf-5dd2-4b1a-a32c-3053372ee256)

***

5. Create a new Motor6D in the AnimBase part and name it "Weapon". Then set its Part0 property to AnimBase, and its Part1 to the gun model's Grip. The gun should then snap into place. (If any parts are still floating, just select them and they should snap into place as well)

![image](https://github.com/user-attachments/assets/cfc73468-a817-43b5-a89e-0d8f1efa5685)

***

6. Now the rig is ready to be animated! Always double check that the Weapon Motor6D has blank C0 and C1 properties before creating an animation, as any offset in them will result in animation bugs.

![image](https://github.com/user-attachments/assets/6dcad7c2-21d5-4824-b4a9-9fa890d34ccc)