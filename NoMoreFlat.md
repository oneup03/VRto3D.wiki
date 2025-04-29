# NoMoreFlat is a VR mod by Mutar
- Subscribe to Mutar's <a href="https://www.patreon.com/NoMoreFlat" target="_blank" rel="noopener noreferrer">Patreon</a> for access to the mods
- Join the <a href="https://flat2vr.com" target="_blank" rel="noopener noreferrer">Flat2VR Discord</a> to stay up to date on Mutar's NoMoreFlat VR mods and new games



# Game Specific Configurations


## Alan Wake 2
- You may get improved performance with `GPU Scheduling` OFF - you can change it <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>
- Uses Alternate Eye Rendering, so 3D can look weird when moving the camera left/right
- There are more 2D scenes than you might expect, but game is still mostly 3D
- If using ray-tracing, sometimes lights will flicker crazily like in the morgue

### VRto3D Settings for Alan Wake 2
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - A single depth/convergence setting that doesn't break the UI
    - Reset on Numpad 1

### Install NoMoreFlat mod for Alan Wake 2
- Disable the Epic Overlay by following <a href="https://steamcommunity.com/app/2291060/discussions/0/4509876644762255824/" target="_blank" rel="noopener noreferrer">these instructions</a>
- Download the latest `aw2vr-openxr-v{version}.zip` from Mutar's <a href="https://www.patreon.com/posts/vr-mod-for-alan-125033620" target="_blank" rel="noopener noreferrer">Patreon</a>
- Extract the contents of `aw2vr-openxr-v{version}.zip` into your `AlanWake2` directory (overwrite if asked)
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/AW2Ini.zip) to your `AlanWake2` directory and overwrite
- Launch the game once
- Press `F11` to dismiss the NoMoreFlat menu
- Change in-game Graphics settings:
    - Display Mode to `Windowed`
    - Render Resolution to the DLSS preset you want to use
    - Resolution Scaling to `DLSS`
    - DLSS Legacy Mode `Off`
    - DLSS Frame Generation `Off`
    - VSync `Off`
    - Motion Blur `Off`
    - Film Grain `Off`
    - Lens Distortion `Off`
    - All others as desired
- While the game is running, [Disable Async Reprojection](https://oneup03.github.io/VRto3D/wiki/Disable-Async-Reprojection)
- Exit the game

### Start Alan Wake 2
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- Press `F11` to dismiss the NoMoreFlat menu
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls