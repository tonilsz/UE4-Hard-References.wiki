If we open BP_Wall_Hard we will notice that this asset is essence realizing to different task:
1. Get the logo material to apply to the decoration
2. Get the player colour to apply as base colour.

[image blueprint]

If we check the size map we can see that we have a hard reference to the player controller because of the cast that we do to be able to get the player colour, we also use the cast to get the logo material.

[image size map]

We will start by the decoration. The first thing that we can notice is that the base player class already has a mesh component so we could retrieve the data from there instead of having to cast it to ThirdPersonPlayerCharacter, doing that we brake the hard dependency.

[image blueprint solution]

For the base colour it's a bit more difficult but also possible, we just need to implement an interface. This stablishes a contract that ensures that somebody will implement that functionality that we require. 
First at all we need to create the interface, inside of it we are going to create a function call _GetPlayerColour_ and it will return a colour variable. 
Now we need to go to the class settings inside of the ThirdPersonPlayerCharacter, there we will say that we want to implement the interface just created. 
Once done we will notice that a new function has appeared in our editor if we open it we can implement it, we just need to return the stored colour variable. 
[image Interface]
To finish the fix we need to go to the wall blueprint and remove the cast, we will need a reference to the player character and from that we will be able to call the function that we have just defined in our library.
[image class defaults]

Now if we check the size map of the wall blueprint we can see that the reference of the player controller has disappear, reducing its size drastically. 

[image size map]