# This Guide serves as a quick way to start using UEVR with VRto3D
## Get [VRto3D setup](https://oneup03.github.io/VRto3D/#base-installation) first!

## UEVR Installation (skip if already installed)
- Download the nightly version of UEVR
    - <a href="https://github.com/praydog/UEVR-nightly/releases/latest" target="_blank" rel="noopener noreferrer">Latest version</a>
- Extract the zip file to a new folder
- Optional Step:
    - On the `UEVRInjector.exe` Right Click -> Properties
    - Under the `Compatibility` tab, select `Run this program as an administrator`
    - Click `OK`

## VRto3D Profile Installation
- Close SteamVR if it is running
- Download the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip)
- Extract the contents of `vrto3d_profiles.zip` into your `Steam\config\vrto3d\` folder

## UEVR Profile Installation (once per game or as needed for updates)
- Download the UEVR profile either from the blog post that contains these instructions or the one that matches your game's exe name from <a href="https://github.com/oneup03/VRto3D/tree/main/game_configs/uevr" target="_blank" rel="noopener noreferrer">here</a>
- ***DO NOT RENAME THE UEVR PROFILE ZIP YOU DOWNLOAD*** or the settings will not import properly
- Run `UEVRInjector.exe` and grant it admin privileges
- The UEVR GUI will pop up as seen below
- ![UEVRstart](https://github.com/user-attachments/assets/cae768bb-3526-4c33-87cf-9540f4dfdd1f)
- Follow these steps to import a profile:
1. If you previously used UEVR on your game (either for VR or with an old 3D profile): Click the `Open Global Dir` button and Windows Explorer will open to where UEVR stores profiles. Delete the folder that matches your game's executable name
2. Click the `Import Config` button and select the UEVR profile zip file you downloaded. If you get a DLL Warning, select `Yes`
- Close Windows Explorer windows
- Exit UEVR

## Game Configuration
- Disable HDR in Windows settings 
- Disable EA/Epic/Ubisoft overlays or they will cause issues
- <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">Turn OFF Hardware Accelerated GPU Scheduling</a> (requires reboot)
- Use <a href="https://github.com/beeradmoore/dlss-swapper/releases/latest" target="_blank" rel="noopener noreferrer">DLSS Swapper</a> AS ADMIN to upgrade the game to DLSS4.5 Transformer model `v310.5.x` and set Preset `L or M` as seen below
- ![dlssswap](https://github.com/user-attachments/assets/24bdf8ff-e75b-4e65-a4a9-568939cca19d)
- Start your Unreal Engine game and let it get to the Main Menu
- Adjust all in-game settings according to the blog post or similar to these examples:
    - ***Windowed Mode*** (needed for all VR mods)
    - VSync Off
    - DLSS can be set between Performance up to DLAA
    - Frame Generation Off
    - Motion Blur Off
    - Depth of Field Off
    - Chromatic Aberration Off
    - Film Grain Off
    - Lens Distortion Off
    - HDR Off
- Exit the game

## Playing a Game
- Start your Unreal Engine game and let it get to the Main Menu
- Run `UEVRInjector.exe` and grant it admin privileges
- The UEVR GUI will pop up as seen below:
- ![uevrplay](https://github.com/user-attachments/assets/5c4661e8-0886-4469-8023-4bed53d39d25)
- Follow these steps to play a game:
1. Select the game from the drop-down menu
2. Select `OpenVR` or `OpenXR` for the game (refer to blog post for which to use; OpenXR generally preferred)
3. Select `Inject`
- SteamVR should start and you should hear an audible beep to indicate the VRto3D profile was loaded
- If you are using WibbleWobbleVR, you may want to disable Asynchronous Reprojection by opening settings with `Shift + End`, clicking `VR Config`, and then unchecking `Async Reprojection`
- For VRto3D, if you're not using the `auto_focus` setting, press `Ctrl + F8` to bring the 3D window to the foreground and focus the game window for controls and audio. If VRto3D didn't focus the game window, `Alt + Tab` to the 2D game window for controls and audio to work
- For WWVR, use `Shift + Home` to (un)foreground the WWVR window and `Alt + Tab` to the game window for controls and audio.

## Creating your own profiles (optional)
- This is not needed if you are using one of the provided VRto3D + UEVR profiles
- Follow the guide [here](https://oneup03.github.io/VRto3D/wiki/UEVR)