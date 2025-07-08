# These are configuration settings necessary to get RealVR mods working

## General Notes/Settings
- This section has general guidelines for how to get RealVR mods working from scratch
- Some [Game-Specific Settings](#game-specific-configurations) and profiles are available
- RealVR usually forces a 1:1 aspect ratio in the 2D game window. In some games, changing to 16:9 ratio will result in issues. VRto3D forces the aspect ratio and field of view in the Headset 3D view, so you will always get the correct aspect ratio in 3D regardless of the game window's aspect ratio
    - You can modify the `aspect_ratio` and `fov` VRto3D settings if desired
- Convergence adjustments do not work with RealVR mods, so DO NOT USE `Ctrl + F5/F6`
- It is recommended to set games to run in windowed mode to facilitate moving the 2D view to another display. However, some games will need to run in borderless mode to have the correct resolution
- These instructions are only for RealVR `v17.0.0` or newer. For older RealVR mods, [check here](https://oneup03.github.io/VRto3D/wiki/Legacy-RealVR-Mods)
- HFOV/VFOV optimizations don't work with VRto3D
- You may get improved performance with `GPU Scheduling` ON - you can change it <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>
- DLSS ghosting is now fixed in RealVR and the new DLSS Transformer Model looks good and works great. Use <a href="https://www.reddit.com/r/nvidia/comments/1i82rp6/dlss_4_dlls_from_cyberpunk_patch_221/" target="_blank" rel="noopener noreferrer">these steps</a> to enable it for games


### RealVR Installation
- Sign up for Luke Ross' <a href="https://www.patreon.com/realvr/posts" target="_blank" rel="noopener noreferrer">Patreon</a>
- Download the latest RealVR release
- If you previously installed RealVR to a game, it's a good idea to completely remove it by deleting `RealRepo` `cudart64_110.dll` `dxgi.dll` `openvr_api.dll` `RealConfig.bat` `RealVR.ini` `RealVR64.log` from the game's exe folder
- Extract the files next to your game's exe
- Run `RealConfig.bat`
    - Respond to any configuration questions as desired
- Run the game
- The RealVR menu can usually be pulled up in-game using the `PAUSE` key
    - Sometimes the menu won't be fully visible, so try to adjust the `Normal HUD Size` to `0.8`
    - The menu font size can be changed by holding `Ctrl` and using `Mouse Scroll`
    - Values can be typed in by selecting them with `Arrow Keys` and pressing `Enter` and `Space`
    - Set the VR Renderer to OpenXR
    - Check render resolution (if available in the particular game mod) and ensure it isn't super high, as it will affect performance
    - `Legacy AER` render mode has the least amount of artifacts but is less smooth unless you are playing on a 120hz display
    - `1/2 Rate` render mode will feel smoother, but may result in blocky tearing artifacts when viewing fast moving objects
    - `AER2` render mode will be the smoothest and least artifacts, but requires the most GPU power

![Desktop Screenshot 2024 09 22 - 09 57 45 23](https://github.com/user-attachments/assets/168a8d9e-d0da-4299-8c27-31368c9872e4)

- If you get a huge black bar and the game appears to be rendering at the bottom of the screen, open the RealVR menu with `PAUSE` and then click `Stop VR` then wait a bit and then click `Start VR` again
- Exit the Game
- This should be automatic, but if you don't have normal camera control in-game
    - Open `RealVR.ini` and add this line under `[RVR]`
    - `IgnorePosesFor3DDisplaySupport=1`



# Game Specific Configurations


## Cyberpunk 2077

- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>

### VRto3D Settings for Cyberpunk
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - A lower depth preset is active when holding the left trigger or right mouse button
    - A higher depth preset toggle when you press the guide button or Numpad 2
    - Depth reset on Numpad 1

### Install RealVR mod for Cyberpunk
- Extract the contents of RealVR into your `Cyberpunk 2077\bin\x64` directory (overwrite if asked)
- Run `RealConfig.bat`
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/Cyberpunk2077Ini.zip) to your `Cyberpunk 2077\bin\x64` directory and overwrite
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Change in-game settings:
    - Video: `Windowed` mode
    - Video: Set your `Resolution` to your desired render resolution
    - Video: `Monitor` to be your second monitor if using multiple displays
    - Graphics: Resolution Scaling `DLSS Super Resolution`
    - Graphics: DLSS Super Resolution Preset `Transformer Model`
    - Graphics: DLSS Super Resolution `Performance` or higher
    - Graphics: DLSS Ray Reconstruction `Off` (causes ghosting)
    - Graphics: Disable `Film Grain, Chromatic Aberration, Depth of Field, Lens Flare, Motion Blur`
- Optionally open the RealVR menu using `PAUSE` and adjust settings
    - Adjust the `Target Pixels Per Degree` to be close to your render resolution and then select `Adapt Resolution`
    - Recommended `1/2 Rate` Rendering
- Adjust Graphics settings and try the Benchmark as desired
- Exit the game and SteamVR

### Start Cyberpunk
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- Lower depths were used due to how close things get to the camera
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls


## Death Stranding Directors Cut

- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>
- Use <a href="https://www.reddit.com/r/nvidia/comments/1i82rp6/dlss_4_dlls_from_cyberpunk_patch_221/" target="_blank" rel="noopener noreferrer">these steps</a> to enable DLSS Transformer model

### VRto3D Settings for Death Stranding Directors Cut
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - A Regular depth & convergence
    - A lower depth preset toggle when you press the guide button or Numpad 2
    - An ultra low depth preset toggle when you press Numpad 3
    - Depth reset on Numpad 1

### Install RealVR mod for Death Stranding Directors Cut
- Extract the contents of RealVR into your `DEATH STRANDING DIRECTORS CUT` directory
- Run `RealConfig.bat`
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/DeathStrandingIni.zip) to your `DEATH STRANDING DIRECTORS CUT` directory and overwrite
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Change in-game Graphics settings:
    - Screen Mode to `Windowed`
    - Aspect ratio `16:9`
    - Choose your render resolution
    - Vsync to `Off`
    - Maximum Frame Rate to `120`
    - DLSS to `Performance` or `Quality`
    - Depth of Field to `Off`
    - Motion Blur to `Off`
    - Adjust others as desired
- Exit the game and SteamVR

### Start Death Stranding Directors Cut
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls


## Elden Ring

- Works with Shadow of the Erdtree and Seamless Co-Op
- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>

### VRto3D Settings for Elden Ring
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - Clicking the Guide button will toggle between a lower and higher depth preset
    - Depth reset on Numpad 1

### Install RealVR mod for Elden Ring
- Download the [DLSS mod](https://www.reddit.com/r/EldenRingMods/comments/1jv1wu2/elden_ring_and_sekiro_dlssfsr_with_frame/) and extract it to your `ELDEN RING\Game` directory
- Edit Elden Ring launch parameters in Steam to this: `cmd /c start eldenring.exe & rem %command%`
- Run Elden Ring once
- Press `Home` to pull up the ERSS-FG menu
    - Set `Nvidia DLSS` Super Sampling
    - Set `Performance` or higher Quality Level
    - Set `J` Render Preset
    - Sharpening is optional
    - HDR shouldn't be used
- Press `Home` to close the menu
- Exit the game
- Delete Steam Elden Ring launch parameters
- Extract the contents of RealVR into your `ELDEN RING\Game` directory 
- Run `RealConfig.bat` and choose a preset - maybe try Medium
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/EldenRingIni.zip) to your `ELDEN RING\Game` directory and overwrite
- Run the game from Steam
- Press `PAUSE` to dismiss RealVR
- Change in-game settings:
    - Screen Mode to `Windowed`
    - Resolution - can only choose 1:1 aspect ratio resolutions, so experiment with what gives you best visuals/performance
    - May want to disable Ray Tracing for performance
    - Antialiasing to `High` (uses above DLSS mod)
    - Motion Blur and Depth of Field to `OFF`
- Load your save game
- Optionally open the RealVR menu using `PAUSE` and adjust settings
    - Have to click the top button on the Quick Menu to get to main settings
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
- Exit the game and SteamVR

### For multiplayer, use [Seamless Co-Op](https://www.nexusmods.com/eldenring/mods/510?tab=files)
- Extract the files into your `ELDEN RING\Game` directory
- Modify `SeamlessCoop/ersc_settings.ini` as desired
    - Set a `cooppassword` or the game won't launch!
- Use `ersc_launcher.exe` to run the game
    - Running the game from Steam will prevent Seamless Co-Op from loading, so create a shortcut to `ersc_launcher.exe` on your Desktop
- Elden Mod Loader is also compatible if you want to add in more mods

### Start Elden Ring
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- If you get a huge black bar and the game appears to be rendering at the bottom of the screen, open the RealVR menu with `PAUSE` and then click `Stop VR` then wait a bit and then click `Start VR` again
- The ERSS-FG mod will still launch with the game, but you can't use the GUI while RealVR is also loaded
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls


## Ghost of Tsushima

- Turn OFF HDR in Windows
- Steam overlay may conflict with RealVR and crash this game
- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>
- Use <a href="https://www.reddit.com/r/nvidia/comments/1i82rp6/dlss_4_dlls_from_cyberpunk_patch_221/" target="_blank" rel="noopener noreferrer">these steps</a> to enable DLSS Transformer model

### VRto3D Settings for Ghost of Tsushima
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - Clicking the Guide button will toggle between a lower and higher depth preset
    - Depth reset on Numpad 1

### Install RealVR mod for Ghost of Tsushima
- Extract the contents of RealVR into your `Ghost of Tsushima DIRECTOR'S CUT` directory
- Run `RealConfig.bat`
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/GhostTsushimaIni.zip) to your `Ghost of Tsushima DIRECTOR'S CUT` directory and overwrite
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Change in-game settings:
    - Display: Select Window Mode `windowed` (This may take a few restarts to stick)
    - Display: Select Aspect Ratio `16:9`
    - Display: Select Upscale Method `DLSS`
    - Display: Select Upscale Quality `Performance` or higher
    - Display: Select Dynamic Resolution Scaling `Off`
    - Display: Select Frame Generation `Off`
    - Display: Optionally change monitor for multi-display use
    - Graphics: `Motion Blur Strength` to `0`
    - Graphics: `Depth of Field` to `Off`
    - Adjust others as desired
- Optionally open the RealVR menu using `PAUSE` and adjust settings
    - Select `16:9` for the `Target Aspect Ratio` and adjust the `Target Pixels Per Degree` until it is close to your render resolution, then select `Adapt Resolution`
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
- Exit the game and SteamVR

### Start Ghost of Tsushima
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- If the game suddenly looks very aliased, close it and SteamVR and try running the game again
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls


## Horizon Zero Dawn

- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>

### VRto3D Settings for Horizon Zero Dawn
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - A medium depth preset is active when holding the left trigger or right mouse button
    - A lower depth preset toggle when you press the guide button or Numpad 2
    - Depth reset on Numpad 1

### Install RealVR mod for Horizon Zero Dawn
- Extract the contents of RealVR into your `Horizon Zero Dawn` directory
- Run `RealConfig.bat`
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/HorizonZeroDawnIni.zip) to your `Horizon Zero Dawn` directory and overwrite
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Game may boot to a black screen in both 2D and Headset Window. will need to press `Alt+Enter` to force the 2D window fullscreen and then navigate to the Settings->Display menu and set the below settings. You may have to keep using `Alt+Tab` to make the 2D window visible. Once the settings are applied, you can `Alt+Tab` to the Headset Window for visuals (press `Ctrl+F8` to foreground it) and use the Game Window for controls
- Change in-game settings:
    - Choose your render resolution
    - Upscale Method to `Off`
    - Field of View to `70`
    - Adaptive performance FPS `120fps`
    - FPS limit `Unlimited`
    - Aspect ratio `1:1` is necessary or cutscenes will render with chonky characters
    - Display mode `Borderless`
    - VSync `Off`
    - HDR `Off`
    - Graphics: Disable `Motion Blur`
    - Graphics: Anti-Aliasing to `Camera Based`
    - Adjust others as desired
- Optionally open the RealVR menu using `PAUSE` and adjust other settings
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
- Exit the game and SteamVR

### Start Horizon Zero Dawn
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- HUD will only draw in the center 2/3rds of the screen due to the 1:1 aspect ratio
- If you get a huge black bar and the game appears to be rendering at the bottom of the screen, open the RealVR menu with `PAUSE` and then click `Stop VR` then wait a bit and then click `Start VR` again
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls


## Indiana Jones and the Great Circle

- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>

### VRto3D Settings for Indiana
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - Depth/Convergence/FoV
    - Depth reset on Numpad 1

### Install RealVR mod for Indiana
- Launch the game
- Change in-game settings:
    - Video -> Screen Setup:
        - Set `Display Mode` to `Windowed`
        - Set `Aspect Ratio` to `16:9`
        - Set `Window Size` to `1920x1080` or your desired resolution
    - Video -> Graphics Settings:
        - Set `Picture Framing` to `FullScreen`
        - Set `Field of View` to `90`
        - Set `Vertical Sync` to `Off`
        - Set `FPS Limit` to `1000`
        - Set `Edit Brightness & HDR > Enable HDR` to `Off`
        - Set `Motion Blur` to `Off`
        - Set `Chromatic Aberration` to `Off`
        - Set `Depth of Field` to `Off`
        - Set `Depth of Field Anti-Aliasing` to `Off`
    - Video -> Advanced Video Settings
        - Set `Upscaling` to `DLSS`
        - Set `DLSS Frame Generation` to `Off`
    - Accessibility -> Camera
        - Set `Camera Stabilization` to `On`
        - Set `Screen Shake` to `Off`
    - Adjust others as desired, but check your `Texture Pool Size` under Video -> Graphics Quality as if you run out of VRAM, performance will tank
        - Ray tracing can be used if GPU can handle it
- Exit the game
- Extract the contents of RealVR alongside your `TheGreatCircle.exe` (overwrite if asked)
- Run `RealConfig.bat`
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/IndyIni.zip) alongside your `TheGreatCircle.exe` and overwrite
- Launch the game
- Optionally open the RealVR menu using `PAUSE` and adjust settings
    - Adjust the `Target Pixels Per Degree` to be close to your render resolution and then select `Adapt Resolution`
    - Recommended `1/2 Rate` Rendering
- Exit the game and SteamVR

### Start Indiana
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- Lower depths were used due to how close things get to the camera
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls


## Spider-Man

- Steam overlay may conflict with RealVR and crash this game
- RealVR doesn't like aspect ratios other than 1:1 in this game. If you can't get RealVR to start rendering, try purging your Spider-Man settings from [these locations](https://www.pcgamingwiki.com/wiki/Marvel%27s_Spider-Man_Remastered#Configuration_file.28s.29_location)
- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>
- Use <a href="https://www.reddit.com/r/nvidia/comments/1i82rp6/dlss_4_dlls_from_cyberpunk_patch_221/" target="_blank" rel="noopener noreferrer">these steps</a> to enable DLSS Transformer model

### VRto3D Settings for Spider-Man
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - Clicking the Guide button will toggle between a lower and higher depth preset
    - Depth reset on Numpad 1

### Install RealVR mod for Spider-Man
- Extract the contents of RealVR into your `Marvel's Spider-Man Remastered` directory
- Run `RealConfig.bat`
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/SpiderManIni.zip) to your `Marvel's Spider-Man Remastered` directory and overwrite
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Change in-game settings:
    - Display: DO NOT TOUCH RESOLUTION OR ASPECT RATIO
    - Display: Select `windowed` mode
    - Display: Optionally change monitor for multi-display use
    - Display: Set Frame Generation to `Off`
    - Display: Set Upscale Method to `DLSS`
    - Display: Set Upscale Quality to `Performance` or higher
    - Display: Set Dynamic Resolution Scaling to `Off`
    - Graphics: `Motion Blur Strength and Film Grain Strength` to `0`
    - Graphics: `Depth of Field, Chromatic Aberration, Vignette` to `Off`
    - Adjust others as desired
- Optionally open the RealVR menu using `PAUSE` and adjust settings
    - Adjust `Target Pixels Per Degree` to be close to your desired render resolution and click `Adapt Resolution`
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
- Exit the game and SteamVR

### Start Spider-Man
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls


## Star Wars Outlaws

- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>
- Use <a href="https://www.reddit.com/r/nvidia/comments/1i82rp6/dlss_4_dlls_from_cyberpunk_patch_221/" target="_blank" rel="noopener noreferrer">these steps</a> to enable DLSS Transformer model
- Game Window doesn't do a good job of capturing the mouse, so mouse controls may prove finnicky

### VRto3D Settings for Star Wars Outlaws
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - A static medium depth preset that is good for most gameplay
    - A lower depth preset toggle when you press the guide button or Numpad 2 for some cutscenes and computer hacking
    - Depth reset on Numpad 1

### Install RealVR mod for Star Wars Outlaws
- Extract the contents of RealVR into your `Star Wars Outlaws` directory
- Run `RealConfig.bat`
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/SWOutlawsIni.zip) to your `Star Wars Outlaws` directory and overwrite
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Change in-game settings:
    - Video
        - Vertical Sync `Off`
        - Display Mode `Window`
        - Nvidia Reflex Low Latency `Off`
        - Upscaler Type `Nvidia DLSS`
        - Legacy Mode `Off`
        - Frame Generation `Off`
        - Ray Reconstruction `Off`
        - Upscaler Mode `Fixed`
        - Upscaler Quality as desired to hit 60fps per-eye performance
    - Graphics
        - Overall Quality and Advanced Graphics can be set as desired ***Changing presets will reset some of the above settings***
        - Cinematic Lens `Off`
        - Film Grain `Off`
        - Depth of Field `Low`
        - Motion blur intensity/Camera/Per-object `0`
        - Nvidia RTX Direct Lighting `Off`
- Optionally open the RealVR menu using `PAUSE` and adjust other settings
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
- Exit the game and SteamVR

### Start Star Wars Outlaws
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- Click the `You are using an old graphics driver with known issues, please update now` warning to dismiss it if you encounter it. This warning is not really accurate, as currently Nvidia driver 566.36 is more stable for this game than newer drivers
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls


## Uncharted Legacy of Thieves

- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>
- Use <a href="https://www.reddit.com/r/nvidia/comments/1i82rp6/dlss_4_dlls_from_cyberpunk_patch_221/" target="_blank" rel="noopener noreferrer">these steps</a> to enable DLSS Transformer model

### VRto3D Settings for Uncharted
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Documents\My Games\vrto3d\` folder
- This game's profile sets:
    - A lower depth preset is active when holding the left trigger or right mouse button
    - A lower depth preset toggle when you press the guide button or Numpad 2
    - Depth reset on Numpad 1

### Install RealVR mod for Uncharted
- Extract the contents of RealVR into your `Uncharted Legacy of Thieves Collection` directory (overwrite if asked)
- Run `RealConfig.bat`
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/UnchartedLegacyIni.zip) to your `Uncharted Legacy of Thieves Collection` directory and overwrite
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Change in-game settings:
    - Display: `Windowed` mode
    - Display: `Monitor` to be your second monitor if using multiple displays
    - Display: DLSS to `Performance` or higher
    - Display: `Render Scale` should be adjusted as desired
    - Display: Other settings should have been disabled by RealVR already
    - Resolution should be set using RealVR and Aspect Ratio Auto should work
    - Advanced Graphics can be modified as desired
- Optionally open the RealVR menu using `PAUSE` and adjust settings
    - Adjust the `Target Pixels Per Degree` to be close to your render resolution and then select `Adapt Resolution`
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
- Exit the game and SteamVR

### Start Uncharted
- It should also start up your VRto3D driver and display in 3D on your screen
- If you do not hear a beep, VRto3D failed to load the settings profile
- Annoyingly, the game doesn't seem to remember your `Monitor` setting, so you may need to change it every time
- For single-display setups, enable VRto3D foregrounding with `Ctrl + F8` and `Alt + Tab` to the 2D game window for controls
- For multi-display setups, ensure that the 3D Headset Window is fullscreen by clicking on it and then click on the 2D game window for controls
