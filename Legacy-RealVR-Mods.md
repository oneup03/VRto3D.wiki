# These are configuration settings necessary to get Legacy RealVR mods working


## General Notes/Settings
- This section has general guidelines for how to get Legacy RealVR mods working from scratch
- Some [Game-Specific Settings](#game-specific-configurations) and profiles are available
- Old RealVR mods lock normal pitching up/down of the camera but don't block the vertical movement of the camera in 3rd person games, causing issues for aiming and looking around. A combination of VRto3D settings and some other tools can be used to mitigate these issues, but it's not perfect.
- RealVR usually forces a 1:1 aspect ratio in the 2D game window. In some games, changing to 16:9 ratio will result in issues. VRto3D forces the aspect ratio and field of view in the Headset 3D view, so you will always get the correct aspect ratio in 3D regardless of the game window's aspect ratio
    - You can adjust the `fov` from the VRto3D OSD `Stereo` tab (`Ctrl + Home` or `Start + D-Pad Down`) and the `aspect_ratio` from the `System` tab if desired
- Convergence adjustments do not work with RealVR mods, so DO NOT USE `Ctrl + F5/F6`
- It is necessary to set games to run in windowed or borderless mode.


### RealVR Notes
- The RealVR menu can usually be pulled up in-game using the `PAUSE` key
- Sometimes the menu won't be visible in your headset window, so you will need to use pitch emulation to look up
- The menu font size can be changed by holding `Ctrl` and using `Mouse Scroll`
- Values can be typed in by selecting them with `Arrow Keys` and pressing `Enter`
- Check render resolution (if available in the particular game mod) and ensure it isn't super high, as it will affect performance
- It seems that `Legacy AER` mode works best for 3D with the least amount of artifacts but is less smooth and you may experience eye flipping


# Game Specific Configurations

## MDE 1
- The RealVR version for this is no longer available officially. You will need to find `v5.0.2`
- TAA Ghosting is pretty bad in this game at higher depth settings. Can try [this mod](https://www.nexusmods.com/mafiadefinitiveedition/mods/129) to disable it, but it doesn't seem to work

### VRto3D Settings
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Steam\config\vrto3d\` folder
- This profile sets:
    - Auto-Depth
    - Lower Depth when aiming
    - Cursor lock
    - Clicking the Guide button or Numpad 3 will toggle between a lower and higher depth preset

### Install RealVR mod
- Extract the contents of RealVR v5.0.2 into your game's directory
- Run `RealConfig.bat` and choose a preset. Recommend choosing the Optimized preset
- Download and extract [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/MDE1Ini.zip) into your game's directory and overwrite as needed
- Download [XDelta](https://www.romhacking.net/utilities/598/) and run `xdeltaUI.exe`
- Choose `rvr5.0.2_pitch.xdelta` as the patch, `RealVR64.dll` or `dxgi.dll` as the source, set output to `rvr.dll`, and click `Patch`
- Ensure `rvr.dll` CRC32 is `BDAA2E1D`
- Delete `dxgi.dll` from game directory, copy `rvr.dll` to the game directory, and rename it to `dxgi.dll`
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Change in-game Display settings:
    - Set `Fullscreen, Depth of Field, Motion Blur` to `OFF`
    - Set `Window Borders` to `ON`
    - Set `Field of View` to `90`
    - Set `VSync` to `Off`
    - Set your `Resolution` to your desired render resolution
- Change in-game Mouse sensitivity to `1.0` to avoid discomfort
- Optionally open the RealVR menu using `PAUSE` and adjust settings
- Exit the game

### Running the Game
- Start the game from Steam
- If you do not hear a beep, VRto3D failed to load the settings profile
- If you're not using the `auto_focus` setting, press `Ctrl + F8` or `Start + D-Pad Up` to bring the 3D window to the foreground and focus the game window for controls and audio
- If VRto3D didn't focus the game window, `Alt + Tab` to the 2D game window for controls and audio to work


## RDR2
- TURN ON `Hardware Accelerated GPU Scheduling` <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">here</a>
- The RealVR version for this is no longer available officially. You will need to find `v5.0.2`
- Recent updates seem to have broken stability with RealVR, so you may find an old version like `1436.28` works better
- Opening settings with VR enabled may crash the game
- If using the latest version, you will always get this pop-up error on a black screen when starting the game in VR. Alt-Tab to it and press OK

![Screenshot 2024-09-28 002923](https://github.com/user-attachments/assets/85839c76-146b-465d-af6d-c6ddd96dc5b6)

### VRto3D Settings
- Close SteamVR if it is running
- Extract the [latest profiles](https://github.com/oneup03/VRto3D/releases/download/latest/vrto3d_profiles.zip) into your `Steam\config\vrto3d\` folder
- This profile sets:
    - Auto-Depth
    - Cursor lock
    - Clicking the Guide button or Numpad 3 will toggle between a lower and higher depth preset

### Install RealVR mod
- Extract the contents of RealVR v5.0.2 into your game's directory
- Run `RealConfig.bat` and choose a preset. Recommend choosing the Optimized preset
- Download [this zip](https://github.com/oneup03/VRto3D/raw/refs/heads/main/game_configs/RDR2Ini.zip) and extract it into your game's directory, overwriting the existing files
    - You can edit your desired render resolution in `commandline.txt` if you want something other than 1920x1080
- Rename `RealVR64.dll` to `RealVR64.dllbak` to temporarily disable VR
- Start the game
- If you get a message to `Check for Script Hook Updates` say `No`
- Change Settings
    - Graphics 
      - Resolution `1920x1080` (or other)
      - Screen Type `Windowed`
      - VSync `OFF`
      - If using multi-display, change the Output Monitor
      - NVidia DLSS set somewhere from `Auto` to `Performance`
    - Camera
        - Camera Follow Level - may want to experiment with this setting
        - First Person Auto Level Camera `OFF`
    - Controls -> Keyboard & Mouse
        - Mouse Mode `Raw Input`
        - Invert Mouse Look `OFF`
        - Mouse Smoothing `Min`
        - 1st&3rd Mouse Look Sensitivity `Min`
        - 1st&3rd Mouse Aim Sensitivity `Min`
    - Controls -> Controller
        - 1st&3rd Lock-On Mode `Wide` - may want to experiment with this setting
        - 1st&3rd Aim Assist Strength `Max` - may want to experiment with this setting
        - 1st&3rd Person Controls `Standard`
    - Edit any other settings you want now, as you can't open settings while VR is active
- Exit the game
- Use <a href="https://github.com/beeradmoore/dlss-swapper/releases/latest" target="_blank" rel="noopener noreferrer">DLSS Swapper</a> AS ADMIN to upgrade the game to DLSS4.5 Transformer model `v310.5.x` and set Preset `L or M`. May need to manually add the game's install location to DLSS Swapper
- Rename back to `RealVR64.dll`
- If the RealVR mod doesn't load after some of the above changes, you may need to re-run the `RealConfig.bat` file and redo the in-game settings
- If you experience moving shadows or broken Ambient Occlusion, try editing your `Documents\Rockstar Games\Red Dead Redemption 2\Settings\system.xml` and set `<ssdoTAABlendEnabled value="false" />`
- Open VRto3D GUI `Ctrl + Home` or `Start + D-Pad Down` and match these settings on the Tracking tab. You can save these as default config if you want to.
- ![Screenshot 2026-09-28 002923](https://github.com/user-attachments/assets/8372e636-cde1-46bb-a3ca-9b3195af2e65)

### Running the Game
- Start the game
- If you get a message to `Check for Script Hook Updates` say `No`
- If RealVR doesn't load, try running `RealConfig.bat` again, choosing the `K` keep settings option, and redoing the in-game settings
- If you do not hear a beep, VRto3D failed to load the settings profile
- If you're not using the `auto_focus` setting, press `Ctrl + F8` or `Start + D-Pad Up` to bring the 3D window to the foreground and focus the game window for controls and audio
- If VRto3D didn't focus the game window, `Alt + Tab` to the 2D game window for controls and audio to work
- When on the Main Menu, use your controller to start the game, otherwise you may be locked to keyboard input
- If the VR view crashes but the game is still running, unfocus VRto3D with `Ctrl + F8` or `Start + D-Pad Up`, Alt + Tab to the game window, press `Pause` to open RealVR and click `Start VR`, press Pause again to close the menu, and then refocus VRto3D
