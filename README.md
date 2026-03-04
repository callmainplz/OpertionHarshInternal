# Operation Harsh Doorstop - Internal Cheat

A feature-rich internal cheat for Operation Harsh Doorstop using DirectX 11 hooking with Kiero and ImGui interface.

## Features

### Aimbot
- **Aimbot** - Automatic aim assistance (XBUTTON2 to activate)
- **FOV Circle** - Visual FOV indicator
- **Visibility Check** - Only aim at visible targets
- **Adjustable FOV** - Customize aimbot field of view

### Visual ESP
- **2D Box ESP** - Standard rectangular boxes
- **Cornered Box ESP** - Corner-style boxes
- **3D Box ESP** - Three-dimensional boxes
- **Skeleton ESP** - Bone structure visualization
- **Snaplines** - Lines from screen center to players
- **Health Bar** - Visual health indicator
- **Distance Display** - Shows distance to targets in meters
- **Name ESP** - Player name display
- **Aim Line** - Line to current aimbot target
- **Visibility Line** - Shows visible targets
- **3D Circle** - Feet circle indicator
- **3D Pill** - Capsule-style ESP
- **Distance Filter** - Limit ESP by distance

### Chams (Wallhacks)
- **Player Chams** - See players through walls
- **Visibility-Based Chams** - Different colors for visible/hidden players
- **Weapon Chams** - Highlight your weapon
- **Enemy Weapon Chams** - See enemy weapons
- **Invisible Weapon Mode** - Make your weapon invisible
- **Customizable Colors** - RGB color picker for all chams

### Exploits
- **Super Speed** - Adjustable movement speed (1000-10000)
- **Fly Mode** - Noclip flying (SPACE to go up, LCTRL to go down)
- **God Mode** - Invincibility
- **Infinite Ammo** - Never reload
- **No Recoil** - Remove weapon recoil
- **No Gravity** - Reduced gravity
- **Instant Fire Rate** - Adjustable fire rate
- **Burst Fire** - Multiple bullets per shot
- **FOV Changer** - Adjust field of view (1-400)
- **Player Teleport** - Teleport to nearest player (Left ALT)

### Misc
- **Team Check** - Ignore teammates
- **Rainbow Mode** - Animated rainbow colors for ESP/Chams
- **Custom Crosshair** - Customizable crosshair with size and color options
- **FPS Counter** - Display current FPS
- **Mouse Cursor** - Show mouse in menu

## Installation

1. Download the latest release from the [Releases](../../releases) page
2. Inject `OpertionHarshInternal.dll` into the game process using your preferred injector
3. Press **INSERT** to open the menu

## Controls

- **INSERT** - Toggle menu
- **XBUTTON2** - Activate aimbot (when enabled)
- **Left ALT** - Teleport to nearest player (when enabled)
- **SPACE** - Fly up (when fly mode enabled)
- **LCTRL** - Fly down (when fly mode enabled)
- **END** - Unload cheat

## Building from Source

### Requirements
- Visual Studio 2019 or newer
- Windows SDK
- DirectX 11 SDK

### Build Steps
1. Clone the repository
2. Open `OpertionHarshInternal.sln` in Visual Studio
3. Select Release configuration and x64 platform
4. Build the solution (Ctrl+Shift+B)
5. The DLL will be in `x64/Release/OpertionHarshInternal.dll`

## Technical Details

- **Hook Method**: Kiero DirectX 11 hooking
- **GUI Framework**: ImGui
- **Hooking Library**: MinHook
- **Target Game**: Operation Harsh Doorstop (Unreal Engine 4)

## Support

If you need help, contact me on Discord: **`.n3r4`**

## Disclaimer

This project is for educational purposes only. Using cheats in online games may result in permanent bans. Use at your own risk.

## Credits

- [Kiero](https://github.com/Rebzzel/kiero) - DirectX hooking
- [ImGui](https://github.com/ocornut/imgui) - GUI framework
- [MinHook](https://github.com/TsudaKageyu/minhook) - Hooking library
