# These are configuration settings necessary to get RealVR mods working

## General Notes/Settings
- All RealVR mods lock normal pitching up/down of the camera and 3rd person games additionally move the camera up/down instead, causing issues for aiming and looking around. A combination of VRto3D settings and some other tools can be used to mitigate these issues, but it's not perfect.
- RealVR usually forces a 1:1 aspect ratio in the 2D game window. Don't try to change to any other ratio or you will get rendering issues. VRto3D forces the aspect ratio and field of view in the Headset 3D view, so don't worry about the 2D window's resolution.
    - You can modify the `aspect_ratio` and `fov` VRto3D settings if desired
- Convergence adjustments do not work with RealVR mods, so do not use Ctrl + F5/F6
- Single Display users will need to set `debug_enable` to `true` for RealVR mods to work (already the default)
- It is recommended to set games to run in windowed mode to facilitate moving the 2D view to another display. However, RealVR often forces a borderless window that will cause issues with modifying RealVR settings

### VRto3D settings
- `pitch_enable` should be set to `true` for any RealVR mod. This pitches the virtual HMD up/down, restoring pitch control in-game.
- `ctrl_toggle_key` you may want to change this to a value other than clicking the right stick [Options here](https://github.com/oneup03/VRto3D/blob/main/vrto3d/src/key_mappings.h). This toggles on/off HMD pitch control.
- `pitch_radius` this is useful for 3rd person games. It additionally makes the virtual HMD orbit (moving up/down & forward/back) when pitching up/down. `4.0` seems like a good value to start testing with. This can be adjusted in-game using the `Ctrl [` and `Ctrl ]` hotkeys
- `ctrl_deadzone` this can be increased if you want to avoid accidentally pitching. There is some judder when the HMD moves, so you may want to increase this if you don't need to aim up/down much in-game. `0.15` seems like a good value
- `ctrl_sensitivity` this can be adjusted as desired or in-game using the `Ctrl -` and `Ctrl +` hotkeys

### XInput blocking using Steam Input
- This is the recommended way to disable the y-axis output of your XInput controller. You can create a configuration that temporarily enables the y-axis for things like weapon wheels or maps.
- Connect your XInput controller to your PC
- Navigate to your Game's Library Page and click on the `Controller Layout` icon
- In the window that opens, select the `Edit Layout` button
- Disable Right Stick y-axis
    - Click on the `Joysticks` tab
    - Click the `Gear` icon for the Right Joystick
    - Change the `Output Axis` to `Horizontal Only`
- Create Action Set to temporarily enable y-axis
    - Click on the `Action Sets` tab
    - Click on the `Gear` icon and select `Add Layer`
    - Give it a name and click Confirm
    - Click on the `Joysticks` tab
    - Change the `Action Set` in the upper left corner to the one you created
    - Click the `Gear` icon for the Right Joystick
    - Change the `Output Axis` to `Both Horizontal & Vertical`
- Assign the Action Set
    - Navigate to any of the `Buttons` `DPad` `Triggers` tabs
    - Click the `Gear` icon for any button
    - Click `Add extra command` option
    - Click the `Action Sets` tab
    - Select the `Hold Action Set Layer`
    - From the `Layer` dropdown, select your named Action Set
    - Untoggle the `Display name when changed` and `Beep when changed` options and click Confirm
    - Repeat for any other buttons as necessary
- Back out until the window closes

### XInput blocking using [XInput Plus](https://0dd14lab.net/bin/xinputplus/) (Only try this as a last resort)
- This tool will allow you to disable the y-axis output of your XInput controller. This will cause issues in games that use the right joystick for a weapon wheel, map zoom, etc
- Download the tool and run it
- Set the Target Program to the main exe of your game
- On the Sticks/Right Stick, choose `Disable Y`
- On Setting/Dll Files, choose `64bit` and `XInput1_4.dll`
    - Other XInput versions may be needed depending on the game
- Click Apply
- Try running the game and you should hear an audible **BEEP** to indicate that the tool is working. If nothing is heard, try a different XInput version
- Load in game and verify that the right stick's y-axis does nothing. Sometimes the tool isn't able to block it and you're out of luck.

## RealVR Installation
- Sign up for Luke Ross' [Patreon](https://www.patreon.com/realvr/posts)
- Download the latest RealVR release
- Extract the files next to your game's exe
- Run `RealConfig.bat`
    - Respond to any configuration questions as desired
- The RealVR menu can usually be pulled up in-game using the `PAUSE` key
    - Check render resolution (if available in the particular game mod) and ensure it isn't super high as it will affect performance
    - It seems that `Legacy AER` mode works best for 3D with the least amount of artifacts

# Game Specific Configurations

## Elden Ring
- Working with Shadow of the Erdtree and Seamless Co-Op
### Run the game first and Configure the in-game settings as desired except for the ones below.
- Screen Mode to `Windowed`
- Antialiasing to `low` (avoids TAA artifacting)
- Motion Blur and Depth of Field to `OFF`
### Modify these settings in VRto3D's default.vrsettings file:
- `pitch_enable` to `true` to enable HMD pitch emulation
- `pitch_radius` to `4.0` to make the camera move above/below your character as it pitches up/down
- Adjust the `ctrl_deadzone` and `ctrl_sensitivity` for your controller if desired. May want to increase deadzone so pitching doesn't occur as easily - it has some judder
### Configure Steam Input as described [above](#xinput-blocking-using-steam-input) You may want to create an action set for zooming on the map.
### Install RealVR mod for Elden Ring
- Extract the files into your game directory next to `eldenring.exe`
- Run `RealConfig.bat` and choose a preset. A 2080ti can probably do Ultra minus ray tracing at 1080p 3D
### For multiplayer, use [Seamless Co-Op](https://www.nexusmods.com/eldenring/mods/510?tab=files)
- Extract the files into your game directory next to `eldenring.exe`
- Modify `SeamlessCoop/ersc_settings.ini` as desired
- Run game from `ersc_launcher.exe`
    - Don't rename to `start_protected_game.exe` as it may cause the mod to not load
### Start Elden Ring and it should also start up your VRto3D driver and display in 3D on your screen.
- Either drag the Game (non-3D) window to your other monitor or use `Ctrl + F8` to force the 3D window on top and then Alt+Tab to the game window
    - You will need this window in focus for inputs to register in-game
- Check in-game settings and change resolution - can only choose 1:1 aspect ratio resolutions, so choose whichever is larger for your display: your width or height
- Set anti-aliasing to `low` (This annoyingly doesn't save - have to do it every run)
- May need to turn `off` ray-tracing to get good performance
### Open REALVR menu (usually PAUSE key) and set these settings:
- VR rendering mode: `Legacy AER`
- Current camera: `Game default`
- Optionally Adjust the LX/LY/RX offsets
### In-Game
- Camera will still automatically move up/down some on slopes
    - Moving it left/right will cause this to occur and will also reset it on flat ground
    - Can also optionally nudge the mouse to move the camera height up/down

## Western Simulator 2 (avoiding referencing real name)
- The RealVR version for this is no longer available officially. You can search for `Western Simulator 2 VR. FREE MOD`
- Recent updates seem to have broken compatibility with RealVR, so you may need to find an old version like `1436.28`
- This game is hard to run with good performance.
### Can try [Steam Input](#xinput-blocking-using-steam-input) (untested) or Install the [XInput Plus tool](#xinput-blocking-using-xinput-plus-only-try-this-as-a-last-resort)
### Install RealVR mod
- Run `RealConfig.bat` and choose a preset. Recommend choosing the Optimized preset
### Modify these settings in VRto3D's default.vrsettings file:
- `pitch_enable` to `true` to enable HMD pitch emulation
- `pitch_radius` to `4.0` to make the camera move above/below your character as it pitches up/down. May need to tweak the value
- Adjust the `ctrl_deadzone` and `ctrl_sensitivity` for your controller if desired.
### Start the game and it should also start up your VRto3D driver and display in 3D on your screen.
- Drag the Game (non-3D) window to your other monitor
    - You will need this window in focus for inputs to register in-game
- Check in-game settings and change resolution - only choose 1:1 aspect ratio resolutions, so choose whichever is larger for your display: your width or height