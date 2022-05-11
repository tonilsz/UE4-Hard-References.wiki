The first time we open the project we can notice that the map does not use any special asset a part form the mentioned in the previous page.

We notice that we use the standard UE4 player and cubes for our tests.
So a part from lights, ambience fog and other assets that unreal adds by default we have:
* Player start: That will spawn a instance of the regular ThirdPersonPlayerCharacter, this asset has been tweak and it will change its base colour when spawned. 
* A floor: It's a regular UE4 cube stretched and as soon as it begins play it goes to to a material pool and randomly select one.
* 4 Walls: For this asset we have we have two objects, the decoration that will show the logo and the base wall that will be painted with the player colour.

![image](https://user-images.githubusercontent.com/11159186/167941718-816d3c63-beea-475f-9e73-2cbb3614a4d1.png)

If we run the project we can see that every time we do that, the player will be shown in a different colour and a different material for the floor will be applied.

 