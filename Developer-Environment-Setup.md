# Developer Environment Setup #

Here you can see how to configure your Windows driven machine, to open and work with this project out of the box!

## Prerequisites ##

- [Visual Studio 2022](https://visualstudio.microsoft.com/pl/vs/) - other IDEs can be used, but only VS will be covered here
- [Godot 4.2.1 (Mono)](https://github.com/godotengine/godot/releases/tag/4.2.1-stable)


## Visual Studio Setup ##

Make sure to install **.NET desktop development** component. 

![image](https://github.com/wisniax/RoverControlApp/assets/40000153/cc95242d-aa7d-45d8-82b3-cbcde7e9b6a0)

This was quick, wasn't it?

## Godot Setup ##


### 1. Extract contents of .zip file into desired location. ###

For example: `D:\GoDot\` with path to main Godot executable being: `D:\GoDot\Godot_v4.2.1-stable_mono_win64\Godot_v4.2.1-stable_mono_win64.exe`


### 2. Add directory containing main Godot executable to PATH variable. ###

1. The first step depends which version of Windows you're using:
- If you're using Windows 8 or 10, press the Windows key, then search for and select "System (Control Panel)".
- If you're using Windows 7, right click the "Computer" icon on the desktop and click "Properties".
2. Click "Advanced system settings".
3. Click "Environment Variables".
4. Under "System Variables", find the PATH variable, select it, and click "Edit". If there is no PATH variable, click "New".
5. Add your directory containing main Godot executable to the beginning of the variable value followed by ; (a semicolon). For example, if the value was `C:\Windows\System32`, change it to `D:\GoDot\Godot_v4.2.1-stable_mono_win64\;C:\Windows\System32`.
6. Click "OK".


### 3. Setup Godot to use IDE as .NET editor ###

1. Open Godot project (either form VS using `Godot Editor` launch profile **without debugging** or from project manager)
2. Navigate on top `Editor>Editor settings...`
3. Navigate on left `Dotnet>Editor`
4. Change field `External Editor` to `Visual Studio`
5. Close


## Well there is nothing more to it ##

Now you should be ready to go!

One more thing. After pulling commits **ALWAYS open Godot Editor before doing anything!** since some things may be changed and Godot may have to regenerate some files.
