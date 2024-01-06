# Info
Welcome to the getting started guide for OpenPutt!  
Please make sure that you have the [VRChat Creator Companion (VCC)](https://vcc.docs.vrchat.com/) installed as well as the latest recommended Unity version. VCC should walk you through installing the correct Unity version anyway.

# Setting Up VRChat Creator Companion
When you have both of those installed you will need to add a couple of library repositories to VCC, these repositories contain some libraries that OpenPutt relies upon to function. The web pages may look a little different but the process is basically the same for all.

First you will need to add [CyanLasers Player Object Pool](https://github.com/CyanLaser/CyanPlayerObjectPool) repository to VCC - [Add to VCC](https://cyanlaser.github.io/CyanPlayerObjectPool/)  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/8bb791c0-60ee-4163-a1a0-055875f2b283" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/f4e76eab-d4ec-41b7-9c08-db25f99d31b9" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/d8b023a0-651b-44bc-a036-aadbb955413c"/>

Second you will need to add Varneons VUdon Repository to VCC - [Add VUdon to VCC](https://vpm.varneon.com/)  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/2f299885-4d2e-4718-8190-0ccc567a081f" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/6efb112f-07af-4b8a-b741-fa4b6153fb89" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/403476ab-1c6a-4c4d-889b-b4aac46a1b12"/>

Third you can now add the OpenPutt Repository to VCC - [Add To VCC](https://mikeee324.github.io/OpenPutt/)  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/45f7c744-d75f-4a5b-931e-1d29e62222d0" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/556dc6f5-778f-44f1-ba59-1122e29f0f24" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/43683376-81e1-4957-b34f-2a0702da8595"/>

When finished with all 3 you should see them listed inside Settings -> Packages -> Community Repositories  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/3c392c9f-a73f-4aa9-9bfd-417c63cf483a"/>

# VCC Project Setup
You can skip this if you already have a VRChat World Project open!  
  
Create a new project by clicking the 'Create New Project' button  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/84e84f1a-48cd-4cd1-b739-d479c0b98f0e"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/caa46cbd-23ca-44b3-b9af-6dd7dea3f95d"/>


# Adding OpenPutt to your project
Now that you have a project and VCC set up correctly, you can add OpenPutt and its dependencies to your project.  
  
If you are not already on the Manage Project page in VCC, please open it. It should look like the screenshot below.  

Find OpenPutt in the list of packages and then click on the add button. This should install the latest version of OpenPutt and its dependencies for you.  
When everything has finished installing you should have the 3 packages highlighted in the screenshot below. If so everything is ready to go!  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/ca9267e0-ad45-4c67-976b-d8fbbb5c670c"/>

# Open your project
Once these have finished everything you need should be installed and you can now open your project.

# Add OpenPutt to your scene
Upon opening a brand new project the VRChat SDK should open up a default scene for you. You should probably click File -> Save As and save this scene into your assets folder so you can find it easier later.  
  
Adding OpenPutt to your scene is fairly simple now with the addition of the Setup Helper window. At the top of your Unity window there should be a menu called 'OpenPutt' go into there and click on 'Open Setup Helper' (Screenshot below)  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/07addeda-b75f-4666-b12b-a98898e58a07" height="100px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/1edb5852-08b5-48ab-b468-84ad10986414" height="100px"/>  
The Setup Helper is a tool I made to help detect issues with OpenPutt and make it a bit easier to fix them!  
  
Now the Setup Helper is open, you can just click 'Add OpenPutt to the scene' and it will start adding the OpenPutt prefab to the root of your scene.  
  
If you haven't used OpenPutt or TextMeshPro in this scene before, this window may appear:  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/ffb17a26-1dfa-460d-84f1-444525cc2b80" height="200px"/>  
Just click the 'Import TMP Essentials' to import the essentials needed to make TextMeshPro work in your scene.  
Once finished you can close this window.

# Setting up your first course
In OpenPutt I use the word 'Course' to define each level as each course can technically have more than one 'Hole'.  
_(As can be seen on the final hole of my test Junkyard Mini Golf world - it has 3 holes)_  
  
To add your first course we will use the course included with the demo scene data to make it simple.  
This can be found inside `Packages/OpenPutt/Runtime/DemoScene`  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/5406847e-4a30-4a14-8eba-22c4f64e3344"/>  
  
Please drag the Hole1 object into your scene, make sure that it is not inside of the floor.  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/90b11e58-48bc-4b30-8211-d73efad9316e" height="200px"/>  
There is also a 'CourseSurface' material in the same folder, you can drag this onto the floor of the course to give it a texture for now.  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/57212582-f313-412c-bda2-2c728ceb26fd"/>  

Please disable the 'Cylinder' object!  
(It was used to create the hole in the floor and was left there to help people see how I created them :))

Next we need to add colliders to the course so the ball can interact with it!
The process is as follows: Select Mesh -> Add Component -> Mesh Collider  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/94d091ee-470f-453c-a6a9-6d47aaad54fc"/>  

To make it nicer for people in VR you should also swap the walls to be on the Walkthrough layer. This way the players don't collide or stand on the walls but the golf balls do.
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/c933a86e-e679-42c1-9960-fb730352593d"/>  

We now need to set up physics materials on these 2 colliders so things work a bit nicer.  
The Physics Materials can be found inside `Packages/OpenPutt/Runtime/PhysicMaterials`  
You just have to drag the corresponding materials to they type of object that you're using them on. (FloorPhysics -> Floor mesh / Wall Physics -> Wall or obstacle mesh)  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/794885e5-a28b-4d9e-8387-30b874bab551"/>  
  
# Add a course to OpenPutt
We now need to register this course with OpenPutt so it can keep track of scores etc  
We can add a new course to OpenPutt from within the Setup Helper by clicking '+ Add New Course'  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/0c1b59f2-0a02-4e2e-bfaa-b2322d7cc3c7" width="300px"/>  
This will add an OpenPuttCourse prefab and register it with OpenPutt. This prefab contains a start pad with 3 starting positions and a box collider for the hole.  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/859acdde-5f94-4513-b750-fd8af47c1233"/>  
Place these into position like so:  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/78f3356c-c43b-4eec-a344-6083feacb6d3"/>  
Now we need to register the floor mesh with the course by dragging 'Hole1Floor' into the list of 'Floor Objects' on the OpenPuttCourse object:  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/25af91e2-4d83-4297-b0dc-ee248b6db2d1"/>  
This allows OpenPutt to tell whether a ball is still on its current course or not. If a golf ball is touching a mesh not in the list above for too long, it will be reset back to its last valid position.

  
# Rebuild Scoreboards
Due to performance constraints, the scoreboards have to be setup and prepopulated before uploading your world. This will need to be done any time you change the number of courses in your scene. Failure to do so will result in the scoreboards crashing. Fortunately this is as easy as opening the Setup Helper and clicking 'Rebuild Scoreboards'  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/d22f954d-bcd2-4c02-b52a-a385b7574119"/> 
 
# Positioning scoreboards in the world
OpenPutt uses a 'pool' of scoreboards that are moved around the world dynamically. You can define where the scoreboards should be displayed by clicking '+ Add New Scoreboard Position' in the Setup Helper window. This will display a blank window that you can use to visually position the scoreboard for that area. There are some settings on the ScoreboardPositioner script but you can just leave them at their defaults for now.

# Test your course!
Hopefully.. if I've done a good job writing this you should now have a golf project that has 1 course to play on!  
You can press the play button at the top of the Unity window and give it a go.  
  
Walk up to the start pad, and hold B on your keyboard and a line should be drawn the nearest start position. Let go to place your ball there and then press E to swap to the desktop camera and use your mouse to aim and shoot the ball towards the hole. If all goes well the scoreboard should update itself with the scores etc.  
  
If you have problems please open an issue and hopefully I can help you get it working :)