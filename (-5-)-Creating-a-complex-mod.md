Following the setup from Page 4 (creating a simple mod) you can use it to modify more advanced things such as, game objects and their components.

![image](https://user-images.githubusercontent.com/10991641/221440037-08def510-723c-48a6-acf2-dee1cbce2102.png)
with `GameObject RTSCameraGO = GameObject.Find("/CORESCRIPTS/RTScamera");` at line 28
we are grabbing the GameObject from the root of the scene called CORESCRIPTS then we are grabbing the component of CORESCRIPTS with the type of RTS_camera2
settings its variables with `RTSCameraGO.GetComponent<RTS_camera2>().MaxHeight = 1000;` on line 29