## There are few options you can choose:
* [Downloading the compiled .exe file](#precompiled)
* [Adding the project to Visual Studio and compile it](#visual-studio)
* [Cooping the source code and compile it](#other-compilation)

### Precompiled
All you need to do is to download the Release.zip file, unzip it and launch the Saper_V01.exe file

### Visual Studio
**Important note** The project was originally created with Visual studio 2017, I am not sure if the .sln project is going to work with newr versions

Step by step:
1. Clone the git repository and open it with Visual studio
2. Download the [2.5.0 32bit version of SFML](https://www.sfml-dev.org/download/sfml/2.5.0/) ( I am not sure if it is going to work with the newest 2.5.1 version )
3. Follow the [installation guide](https://www.sfml-dev.org/tutorials/2.5/start-vc.php) on the SFML website to configure your include and lib directories 
4. You probably need to change the platform toolset and the SDK version
[[images/vs.png]]
5. Make sure to change the configuration to **x86**
[[images/x86.png]]
6. Now you can compile it

### Other compilation
You can make your own compilation setup but you need to link the source code to the SFML library 
