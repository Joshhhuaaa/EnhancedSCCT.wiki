## Setup
To begin compiling UnrealScript for Splinter Cell: Chaos Theory, you'll need the following:

- A copy of Splinter Cell: Chaos Theory with Enhanced SCCT installed.
- Download and extract the UnrealScript source code into your SCCT directory. You can download the Enhanced SCCT or the reconstructed v1.05 UnrealScript below:
  - [Enhanced SCCT UnrealScript](https://github.com/Joshhhuaaa/EnhancedSCCT/archive/refs/heads/main.zip)
  - [SCCT v1.05 UnrealScript Reconstructed](https://github.com/user-attachments/files/35951944/SCCT-v1.05-UnrealScript-Reconstructed.zip)
- A decent text editor. [Visual Studio Code](https://code.visualstudio.com/) is recommended, along with the [UnrealScript extension](https://marketplace.visualstudio.com/items?itemName=EliotVU.uc).

> [!TIP]
> It's a good idea to copy the game's original files into a separate folder and work there. That way, your main installation stays untouched, and you won't need to reinstall if something breaks.

### Directory structure
```
├── Core
├── Data
├── Echelon
├── EchelonAI
├── EchelonCharacter
├── EchelonEffect
├── EchelonGameObject
├── EchelonIngredient
├── EchelonMenus
├── EchelonPattern
├── Editor
├── Engine
├── System
├── UDebugMenu
├── UnrealEd
├── UWindow
└── CompileAll.cmd
```

Each package folder holds its source in a `Classes` folder, for example `Engine\Classes\Actor.uc`.

## About the UnrealScript Source
The UnrealScript source files were stripped out of the PC version of Chaos Theory. The PS3 version didn't strip its `.u` files, so it was used as the foundation. That provided the original scripts without needing to decompile anything, along with all of the original developer comments. The PS3-specific code, mostly Trophy support, was then removed. Since the PS3 version is largely based on the PC version, the two are nearly identical.

## Compiling UnrealScript
To compile the UnrealScript, run `CompileAll.cmd`. This compiles the `.uc` files into `.u` package files, which are placed in your `System` folder.

Packages are compiled in the order listed in `EditPackages` in `SplinterCell3.ini`, and compiling stops at the first error. An existing `.u` file is only replaced once its package compiles cleanly. Each package writes its own log to `System\plugins\SCCTUcc_<Package>.log`.

> [!WARNING]
> Native classes have a matching C++ layout in the game, so adding a variable to one can shift memory and cause issues.
> - New variables must be added only after all of the original ones have been declared.
> - Do **not** add variables to a native class that is inherited by another native class, since the child's variables would be shifted out of place.
>
> Adding functions is fine, since they don't take up instance memory.
