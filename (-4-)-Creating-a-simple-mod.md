## Setting up Visual Studio Environment
Install Visual Studio templates by running this command:\
`dotnet new -i BepInEx.Templates --nuget-source https://nuget.bepinex.dev/v3/index.json`

Select Bepinex 5 template in Visual Studio, or whatever version you have installed\
![image](https://user-images.githubusercontent.com/10991641/216832182-bbd069d1-d411-4598-895b-c5878830e47a.png)

Name your project to what you want your mod to be called.
![image](https://user-images.githubusercontent.com/10991641/216832383-394b2e46-c0b4-47ee-9bb3-9f73347f88a1.png)

Set the Unity version to **5.6.5** as that is what the game uses. (**Unity 5.6.5p1_b5fcd78dd1ab**)\
![image](https://user-images.githubusercontent.com/10991641/216832630-f100cbd2-8526-47f1-b009-88e06e58597d.png)

Right click **Dependencies** and **Add Project Reference**\
![image](https://user-images.githubusercontent.com/10991641/216832789-36168720-a4ea-4ede-acdb-8523dbb84b54.png)

Navigate to `\executiveassault64_Data\Managed` and select & add all **.dll** files and press **ok**\
![image](https://user-images.githubusercontent.com/10991641/216832893-2eafdc37-37ce-4e9d-9390-7f7e6688c977.png)

You should now be able to write code following the simple script guide but like the following:\
![image](https://user-images.githubusercontent.com/10991641/216833064-b5a34032-9f16-4bd0-8023-78a034a45e14.png)

Build your code into a .dll file with the build menu.\
![image](https://user-images.githubusercontent.com/10991641/216833112-f94e4e86-d59c-45b9-8ec6-e2bed8680a9b.png)

Congratulations! you have built your first mod. you can now copy & load it into the Bepinex plugins folder.\
`\BepInEx\plugins`\
![image](https://user-images.githubusercontent.com/10991641/216833188-a1df7c69-bf5a-4c18-a069-9044987ff4c6.png)


