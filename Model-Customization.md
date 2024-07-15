## Sights
To add any kind of sight with a moving UI element, this naming convention needs to be followed.
> SightReticle
> > SurfaceGui
> > > Frame
> > > > Reticle or Holo

![image](https://github.com/user-attachments/assets/d3908a86-f6f9-4ebc-90de-f97972b5af14)

Holos will stay the same size regardless of FOV zoom, Reticles will not.

## Flashlights
To add a Flashlight to a gun, add an Attachment to the Grip and name it "Flashlight".
Then add a light of any type to the Attachment. H is the default key to toggle Flashlights.

![image](https://github.com/user-attachments/assets/71cd0104-fa59-461f-9208-2121a25bcf5b)


## Lasers
To add a laser to a gun, add an Attachment to the Grip and name it "Laser".
Then add a ColorValue Attachment with the color that you want the laser to be. J is the default key to toggle Flashlights.
To add/remove the laser trail, toggle the laserTrail setting in GameConfig.

![image](https://github.com/user-attachments/assets/b3b3d6e6-65cf-4299-bc89-c8c32f51f235)
