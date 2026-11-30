# Developer Environment Setup (Windows) #

Here you can see how to configure your Windows driven machine, to open and work with this project out of the box!


## Prerequisites ##

Code editor, i strongly suggest use of Visual Studio 2022 or Visual Studio Code, as those are configured.
- [Visual Studio 2022](https://visualstudio.microsoft.com/pl/vs/)
- [Visual Studio Code](https://code.visualstudio.com/) - [see installation](#visual-studio-code-setup)

Godot engine in **mono** version (with C# support):  
- [Godot 4.7.2 (Github Release Page)](https://github.com/godotengine/godot/releases/tag/4.7.2-stable)  
  - [Godot_v4.7.2-stable_mono_win64.zip (Direct)](https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_mono_win64.zip) - for 64bit machine  
  - [Godot_v4.7.2-stable_mono_win32.zip (Direct)](https://github.com/godotengine/godot/releases/download/4.3-stable/Godot_v4.7.2-stable_mono_win32.zip) - for 32bit machine  


## Visual Studio Setup ##

Open installer.  

Make sure to install **.NET desktop development** component. 

![image](https://github.com/wisniax/RoverControlApp/assets/40000153/cc95242d-aa7d-45d8-82b3-cbcde7e9b6a0)

Proceed with installation.

This was quick, wasn't it?


## Godot Setup ##

### 1. Extract contents of .zip file into desired location. ###

For example: `D:\GoDot\` with path to main Godot executable being: `D:\GoDot\Godot_v4.7.2-stable_mono_win64\Godot_v4.7.2-stable_mono_win64.exe`


### 2. Add directory containing main Godot executable to PATH variable. ###

1. The first step depends which version of Windows you're using:
- If you're using Windows 8 or 10, press the Windows key, then search for and select "System (Control Panel)".
- If you're using Windows 7, right click the "Computer" icon on the desktop and click "Properties".
2. Click "Advanced system settings".
3. Click "Environment Variables".
4. Under "System Variables", find the PATH variable, select it, and click "Edit". If there is no PATH variable, click "New".
5. Add your directory containing main Godot executable to the beginning of the variable value followed by ; (a semicolon). For example, if the value was `C:\Windows\System32`, change it to `D:\GoDot\Godot_v4.7.2-stable_mono_win64\;C:\Windows\System32`.
6. Click "OK".


# Developer Environment Setup (Linux) #

Here you can see how to configure your Linux powered machine, to open and work with this project out of the box!


## Prerequisites ##

Code editor, i strongly suggest use of Visual Studio Code, as it's configured.
- [Visual Studio Code](https://code.visualstudio.com/) - [see installation](#visual-studio-code-setup)

.Net 8.0 - here is download for install script. Some distros have dotnet packages in package managers. 
- [dotnet-install (page)](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-install-script#recommended-version)
  - [dotnet-install.sh (Direct)](https://dot.net/v1/dotnet-install.sh)

Godot engine in **mono** version (with C# support):  
- [Godot 4.7.2 (Github Release Page)](https://github.com/godotengine/godot/releases/tag/4.7.2-stable)  
  - [Godot_v4.7.2-stable_mono_linux_x86_64.zip (Direct)](https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_mono_linux_x86_64.zip) - for 64bit machine  
  - [Godot_v4.7.2-stable_mono_linux_x86_32.zip (Direct)](https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_mono_linux_x86_32.zip) - for 32bit machine  


## DotNet Setup ##


### 0. Download Install Script ###

```sh
wget https://dot.net/v1/dotnet-install.sh
```


### 1. Install dependencies

Please refer to [this page](https://github.com/dotnet/core/blob/main/release-notes/8.0/linux-packages.md)


### 2. Make it install dotnet 8.0

Make it executable

```sh
chmod +x ./dotnet-install.sh
```

Make it install DotNet 8.0 into */opt/dotnet* directory

```sh
sudo ./dotnet-install.sh --no-path -c 8.0 -i /opt/dotnet
```

Add dotnet to */usr/local/bin/*

```sh
sudo ln -s /opt/dotnet/dotnet /usr/local/bin/dotnet
```

## 3. Create environmental variables

Add `DOTNET_ROOT` variable

```sh
sudo echo -e "\nexport DOTNET_ROOT=/opt/dotnet\n" >> /etc/bash.bashrc.local
```

(Optionally) Disable telemetry

```sh
sudo echo -e "\nexport DOTNET_CLI_TELEMETRY_OPTOUT=true\n" >> /etc/bash.bashrc.local
```


## Godot Setup ##

Well, am I no linux expert but here you can learn how its done by me, in system wide installation setup.  
**Important stuff to note if you prefer doing it your way**: configs for VS Code are expecting Godot executable to be accessable by the link *godot-4.7.2-mono*.

### 1. Extract contents of .zip file

We will extract Godot directly into */opt* directory  

```sh
sudo unzip Godot_v4.7.2-stable_mono_linux_x86_64.zip -d /opt
```

(Optionally) Make sure that godot executable is actually "executable"

```sh
sudo chmod u=rwx,g=rx,o=rx /opt/Godot_v4.7.2-stable_mono_linux_x86_64/Godot_v4.7.2-stable_mono_linux.x86_64
```

### 2. Add Godot link to */usr/local/bin/*

```sh
sudo ln -s /opt/Godot_v4.7.2-stable_mono_linux_x86_64/Godot_v4.7.2-stable_mono_linux.x86_64 /usr/local/bin/godot-4.7.2-mono
```

# Platform Independant Installation Steps

## Visual Studio Code Setup ##

Make sure to install **C# Dev Kit** extension.  

![vscode-extension](https://github.com/user-attachments/assets/2375fc78-63f1-4b53-855e-01829ab977ca)

All should be good now.

## Setup Godot to use code editor of your choosing ##

1. Open Godot project (either form VS using `Godot Editor` launch profile **without debugging** or from project manager)
2. Navigate on top `Editor>Editor settings...`
3. Navigate on left `Dotnet>Editor`
4. Change field `External Editor` to editor of your choosing
5. Profit

# Well there is nothing more to it #

Now you should be ready to go!

One more thing. After pulling commits **ALWAYS open Godot Editor before doing anything!** since some things may be changed and Godot may have to regenerate some files.
