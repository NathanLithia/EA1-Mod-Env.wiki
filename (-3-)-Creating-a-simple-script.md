## How a script works
You can read how the scripts work in the following link:
https://github.com/ghorsington/BepInEx.ScriptLoader#readme

## Obtaining variables to set in the script
For this example we will be obtaining a built-in value from the Unity Engine's Graphical settings.\
https://docs.unity3d.com/560/Documentation/Manual/class-QualitySettings.html

I chose the shadowDistance variable for this example because I think its an easy to understand variable to play with.\
`QualitySettings.shadowDistance`

## Creating the script
So our variable we chose is `QualitySettings.shadowDistance` and we are going to use that to turn shadows on and off.\
For our on/off states we are going to set the values of\
`QualitySettings.shadowDistance = 0;` to turn shadows off\
`QualitySettings.shadowDistance = 1024;` to turn shadows on\

```cs
// #name My First Shadows
// #author Anonymous
// #desc Sets Graphics options.

using UnityEngine;

public static class ShadowsMod {
    public static void Main() {
        Debug.Log("ShadowsMod: Shadows are set to Disabled.");
        QualitySettings.shadowDistance = 0;
    }
}
```

## Installing the script

placing your .cs file with your code in the `scripts` folder next to the games executable file should load your script automatically.\
Congratulations you have made your first script mod!
