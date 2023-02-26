Following the setup from Page 4 (creating a simple mod) you can use it to modify more advanced things such as, game objects and their components.

![image](https://user-images.githubusercontent.com/10991641/221440037-08def510-723c-48a6-acf2-dee1cbce2102.png)

with `GameObject RTSCameraGO = GameObject.Find("/CORESCRIPTS/RTScamera");` at line 28
we are grabbing the GameObject from the root of the scene called CORESCRIPTS then we are grabbing the component of CORESCRIPTS with the type of RTS_camera2
settings its variables with `RTSCameraGO.GetComponent<RTS_camera2>().MaxHeight = 1000;` on line 29 which will then run when components with the type of RTS_camera2 are loaded into scene with line 20 and line 21

![image](https://user-images.githubusercontent.com/10991641/221440238-3dd779a7-74ab-443c-8cc4-cdad47ae520b.png)

once you have figured out the paths of your gameobjects and components you want to modify and have set them in code make sure you patch them into the assembly using 

![image](https://user-images.githubusercontent.com/10991641/221440316-f0ea2296-73b6-4129-99df-466ca4b06de9.png)

then build your mod, if you come across no errors you can go move it into your plugins folder.

![image](https://user-images.githubusercontent.com/10991641/221440353-089b4734-570e-44a0-bf82-61dba59df478.png)
