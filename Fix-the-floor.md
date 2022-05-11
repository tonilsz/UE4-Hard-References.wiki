If we open BP_Floor_Hard we will see that in OnBeginPlay it gets a random material from a data that we store as a variable. 

If we check the size map of that object we notice that there are references to all the materials and textures on the data asset. 

![image](https://user-images.githubusercontent.com/11159186/167941897-2b785c8c-eeb4-4066-b4ad-35f23cc84694.png)

Fortunately unreal provide tools to avoid the problem here, if we take a look in the data table (dt_materials_hard), we notice that it uses the enum (e_materials_hard), if we open that asset we will see that the type of the variable is material instance but we can notice that is creating a hard reference. In that case we need to change that variable type to be a soft reference like is shown in the last picture. 
On top of that we should keep them all in a data asset for better organization. 

![image](https://user-images.githubusercontent.com/11159186/167942481-85ac9d59-8a47-48af-ac3b-1a7eb81fd680.png)
![image](https://user-images.githubusercontent.com/11159186/167942657-55bda4af-9975-4c69-b73c-c8c7125aec6f.png)
![image](https://user-images.githubusercontent.com/11159186/167942927-d6067092-1375-4ad1-91f5-b491ecbf9f6f.png)

Once we have changed the variable type we must refill the table with new references. After that we can check the size map and we will see the reduction in matters of size. In that case the reduction is huge and it's only with a few materials, if we use this scenario for a _Enemy Spawner_ the gain in performance will be much more noticeable. 

![image](https://user-images.githubusercontent.com/11159186/167943036-595831ba-b5dd-4d8b-83f2-1eca89fde102.png)