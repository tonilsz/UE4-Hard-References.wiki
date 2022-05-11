If we open BP_Floor_Hard we will see that in OnBeginPlay it gets a random material from a data that we store as a variable. 

If we check the size map of that object we notice that there are references to all the materials on the data asset. 
[image size map]

Fortunately unreal provide tools to avoid the problem here, if we take a look in the data table (dt_materials_hard), we notice that it uses the enum (e_materials_hard), if we open that asset we will see that the type of the variable is material instance but we can notice that is creating a hard reference. In that case we need to change that variable type to be a soft reference like is shown in the picture. 

[image blueprints]
[image data table]
[image soft reference]

Once we have changed the variable type we must refill the table with new references. After that we can check the size map and we will notice that the size have been reduced. In that case the reduction is not huge because we are referring materials that aren't the heavier, if we use this scenario for a _Enemy Spawner_ the gain in performance will be much more noticeable. 

[image size map]