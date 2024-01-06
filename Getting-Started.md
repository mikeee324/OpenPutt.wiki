# Info
Welcome to the getting started guide for OpenPutt!  
Please make sure that you have the [VRChat Creator Companion (VCC)](https://vcc.docs.vrchat.com/) installed as well as the latest recommended Unity version. VCC should walk you through installing the correct Unity version anyway.

# Setting Up VRChat Creator Companion
When you have both of those installed you will need to add a couple of library repositories to VCC, these repositories contain some libraries that OpenPutt relies upon to function. The web pages may look a little different but the process is basically the same for all.

First you will need to add [CyanLasers Player Object Pool](https://github.com/CyanLaser/CyanPlayerObjectPool) repository to VCC - [Add to VCC](https://cyanlaser.github.io/CyanPlayerObjectPool/)  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/8bb791c0-60ee-4163-a1a0-055875f2b283" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/f4e76eab-d4ec-41b7-9c08-db25f99d31b9" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/d8b023a0-651b-44bc-a036-aadbb955413c" height="200px"/>

Second you will need to add Varneons VUdon Repository to VCC - [Add VUdon to VCC](https://vpm.varneon.com/)  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/2f299885-4d2e-4718-8190-0ccc567a081f" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/6efb112f-07af-4b8a-b741-fa4b6153fb89" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/403476ab-1c6a-4c4d-889b-b4aac46a1b12" height="200px"/>

Third you can now add the OpenPutt Repository to VCC - [Add To VCC](https://mikeee324.github.io/OpenPutt/)  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/45f7c744-d75f-4a5b-931e-1d29e62222d0" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/556dc6f5-778f-44f1-ba59-1122e29f0f24" height="200px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/43683376-81e1-4957-b34f-2a0702da8595" height="200px"/>

When finished with all 3 you should see them listed inside Settings -> Packages -> Community Repositories  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/3c392c9f-a73f-4aa9-9bfd-417c63cf483a" height="300px"/>

# VCC Project Setup
You can skip this if you already have a VRChat World Project open!  
  
Create a new project by clicking the 'Create New Project' button  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/84e84f1a-48cd-4cd1-b739-d479c0b98f0e" height="300px"/>
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/caa46cbd-23ca-44b3-b9af-6dd7dea3f95d" height="300px"/>


# Adding OpenPutt to your project
Now that you have a project and VCC set up correctly, you can add OpenPutt and its dependencies to your project.  
  
If you are not already on the Manage Project page in VCC, please open it. It should look like the screenshot below.  

Find OpenPutt in the list of packages and then click on the add button. This should install the latest version of OpenPutt and its dependencies for you.  
When everything has finished installing you should have the 3 packages highlighted in the screenshot below. If so everything is ready to go!  
<img src="https://github.com/mikeee324/OpenPutt/assets/4761751/ca9267e0-ad45-4c67-976b-d8fbbb5c670c" height="400px"/>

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
Just click the 'Import TMP Essentials' to import the essentials needed to make TextMeshPro work in your scene. Once finished you can close this window.



