We have a little test project to show a couple of cases when hard references had been created.

Our project is developed with UE4 4.27 and we are using the sample content and a few extra textures to use as example. 

Inside of the project we have three main folders:
* Common: Here we store the common assets for both projects, we don't need to work with those assets
* Practice: Here we have the example with hard references, and it's the project that we will be working on.
* Solution: Here we find exactly the same functionality and specifications than in the practice but with the problem of the hard references solved.

![image](https://user-images.githubusercontent.com/11159186/167941222-076c8270-7f26-498a-b5cc-14e70eb38565.png)

For that project we had a few specifications that we must to implement:
* The floor must be random from a pool of textures/materials.
* We want to use player(chest) logo in our walls.
* The player character uses a random colour every time you play a new game, we want walls to match that colour.

