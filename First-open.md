The first time we open the project we can notice that the map does not use any special asset a part form the mentioned in the previous page.

We notice that we use the standard UE4 player and cubes for our tests.
So a part from lights and ambience fog and other assets that unreal adds by default we have:
* Player start: That will spawn a instance of the regular ThirdPersonPlayerCharacter, this asset has been tweak and it will change its base colour when spawned. 
* A floor: It's a regular UE4 cube stretched and as soon as it begins play it goes to to a material pool and randomly select one.
* 4 Walls: 