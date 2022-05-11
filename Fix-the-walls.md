If we open BP_Wall_Hard we will notice that this asset is essence realizing to different task:
1. Get the logo material to apply to the decoration
2. Get the player colour to apply as base colour.

![image](https://user-images.githubusercontent.com/11159186/167945072-a791b4b2-4beb-42ef-89b8-93fb0b719501.png)

If we check the size map we can see that we have a hard reference to the player controller because of the cast that we do to be able to get the player colour, we also use the cast to get the logo material.

![image](https://user-images.githubusercontent.com/11159186/167945167-f74cedee-5846-4e41-b570-02803720469e.png)

We will start by the decoration. The first thing that we can notice is that the base player class already has a mesh component so we could retrieve the data from there instead of having to cast it to ThirdPersonPlayerCharacter, doing that we brake the hard dependency.

![image](https://user-images.githubusercontent.com/11159186/167945376-9948ee92-1faa-4ab6-b8d7-00775fc335d4.png)

For the base colour it's a bit more difficult but also possible, we just need to implement an interface. This stablishes a contract that ensures that somebody will implement that functionality that we require. 
First at all we need to create the interface, inside of it we are going to create a function call _GetPlayerColour_ and it will return a colour variable. 
Now we need to go to the class settings inside of the ThirdPersonPlayerCharacter, there we will say that we want to implement the interface just created. 
Once done we will notice that a new function has appeared in our editor if we open it we can implement it, we just need to return the stored colour variable. 

![image](https://user-images.githubusercontent.com/11159186/167945512-a99a93a8-c816-401b-8c5c-1fd3d49f6524.png)

To finish the fix we need to go to the wall blueprint and remove the cast, we will need a reference to the player character and from that we will be able to call the function that we have just defined in our library.

![image](https://user-images.githubusercontent.com/11159186/167945999-c4d8a6d8-a20d-4028-9564-c76601ac4584.png)

Now if we check the size map of the wall blueprint we can see that the reference of the player controller has disappear, reducing its size drastically. 

![image](https://user-images.githubusercontent.com/11159186/167946218-2c4199e8-40c1-4b16-a93e-530dd74d2609.png)
