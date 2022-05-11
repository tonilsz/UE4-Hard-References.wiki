References are related with dependencies, in the moment we reference other object or asset we are creating them. 

The inconvenient of having hard references are that we are loading stuff that is possible that we aren't using. In the moment we load an asset we will also load all the assets referred by hard references. If we scale this model at the end we are going to have a situation where to load those assets in the editor will be slower, also will affect the blueprint compilation times and the packaged load times. 

Some cases that may cause this issue are the next:
* SpawnActor, via the Class input pin
* Casting, Cast to BP_XYZ
* GetAllActorOfClass via the Class input pin
* GetAllWidgetOfClass via the Class input pin
* A nested blueprint via a ChildActor (ChildActorClass)
* Inheritance (BP_Earth inherits from BP_Planet, BP_Planet thus depends upon BPEarth, creating a hard reference)

We can easily check what are the dependencies of our assets using the _Reference Viewer_ just right clicking the desired asset. 

Another tool that may be helpful is the _Size Map_ we can access to it in the same way as the reference _Reference Viewer_ but this tool it's going to provide us the real size and we can evaluate in a more graphic way if we should remove those references. 

In this project we will try to show the most common techniques to avoid this kind of references. 

