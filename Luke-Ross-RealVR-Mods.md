# These are configuration settings necessary to get RealVR mods working

## General Notes/Settings
- This section has general guidelines for how to get RealVR mods working from scratch
- Some [Game-Specific Settings](#game-specific-configurations) and profiles are available
- All RealVR mods lock normal pitching up/down of the camera and 3rd person games additionally move the camera up/down instead, causing issues for aiming and looking around. A combination of VRto3D settings and some other tools can be used to mitigate these issues, but it's not perfect.
- RealVR usually forces a 1:1 aspect ratio in the 2D game window. In some games, changing to 16:9 ratio will result in issues. VRto3D forces the aspect ratio and field of view in the Headset 3D view, so you will always get the correct aspect ratio in 3D regardless of the game window's aspect ratio
    - You can modify the `aspect_ratio` and `fov` VRto3D settings if desired
- Convergence adjustments do not work with RealVR mods, so DO NOT USE `Ctrl + F5/F6`
- Single Display users will need to set `debug_enable` to `true` for RealVR mods to work (already the default)
- It is recommended to set games to run in windowed mode to facilitate moving the 2D view to another display. However, some games will need to run in borderless mode to have the correct resolution

<details>
<summary>Click to expand General Instructions</summary>

### VRto3D settings
- `pitch_enable` should be set to `true` for any RealVR mod. This pitches the virtual HMD up/down, restoring pitch control in-game.
- `ctrl_toggle_key` This toggles on/off HMD pitch control. If a game has a radial menu that uses the right stick, you want to set this to the XInput button that pulls up the radial menu. If you only occasionally need to toggle off pitch control, set this to Start/Select/Guide. [Button Options here](https://github.com/oneup03/VRto3D/blob/main/vrto3d/src/key_mappings.h)
- `ctrl_toggle_type` if a game has a radial menu that uses the right stick, set this to `"hold"` If pitch control only needs to be disabled occasionally, set this to `"toggle"`
- `pitch_radius` this is useful for 3rd person games. It additionally makes the virtual HMD orbit (moving up/down & forward/back) when pitching up/down. `4.0` seems like a good value to start testing with. This can be adjusted in-game using the `Ctrl [` and `Ctrl ]` hotkeys
- `ctrl_deadzone` this can be increased if you want to avoid accidentally pitching. There is some judder when the HMD moves, so you may want to increase this if you don't need to aim up/down much in-game. `0.15` seems like a good value
- `ctrl_sensitivity` this can be adjusted as desired or in-game using the `Ctrl -` and `Ctrl +` hotkeys. Making it less sensitive moves the HMD slower and results in less judder

### XInput blocking using Steam Input
- This is the recommended way to disable the y-axis output of your XInput controller.
- This should only be needed for games that are primarily third-person perspective
- You can create a configuration that temporarily enables the y-axis for things like weapon wheels or maps.
- Connect your XInput controller to your PC
- In Steam->Settings->Controller make sure `Enable Steam Input for Xbox Controllers` is selected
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

### XInput blocking using XInput Plus (Only try this as a last resort)
<details>
<summary>XInput Plus Instructions</summary>

- Download [XInput Plus](https://0dd14lab.net/bin/xinputplus/) and extract it to a folder
- This tool will allow you to disable the y-axis output of your XInput controller. This will cause issues in games that use the right joystick for a weapon wheel, map zoom, etc
- Download the tool and run it
- Set the Target Program to the main exe of your game
- On the Sticks/Right Stick, choose `Disable Y`
- On Setting/Dll Files, choose `64bit` and `XInput1_4.dll`
    - Other XInput versions may be needed depending on the game
- Click Apply
- Try running the game and you should hear an audible **BEEP** to indicate that the tool is working. If nothing is heard, try a different XInput version
- Load in game and verify that the right stick's y-axis does nothing. Sometimes the tool isn't able to block it and you're out of luck.
</details>

### RealVR Installation
- Sign up for Luke Ross' [Patreon](https://www.patreon.com/realvr/posts)
- Download the latest RealVR release
- Extract the files next to your game's exe
- Run `RealConfig.bat`
    - Respond to any configuration questions as desired
- The RealVR menu can usually be pulled up in-game using the `PAUSE` key
    - Sometimes the menu won't be visible in your headset window, so you will need to use pitch emulation to look up
    - The menu font size can be changed by holding `Ctrl` and using `Mouse Scroll`
    - Values can be typed in by selecting them with `Arrow Keys` and pressing `Enter`
    - Set the VR Renderer to SteamVR/OpenVR
    - Check render resolution (if available in the particular game mod) and ensure it isn't super high, as it will affect performance
    - It seems that `Legacy AER` mode works best for 3D with the least amount of artifacts but is less smooth and you may experience eye flipping
    - `1/2 Rate` render mode will feel smoother, but may result in blocky tearing artifacts when viewing fast moving objects
<details>
<summary>Blocky Tearing Artifacts</summary>

![Desktop Screenshot 2024 09 22 - 09 57 45 23](https://github.com/user-attachments/assets/168a8d9e-d0da-4299-8c27-31368c9872e4)
</details>
</details>

# Game Specific Configurations

## Cyberpunk 2077
<details>
<summary>Click to expand Cyberpunk 2077 Instructions</summary>

### Steam Input Profile is not needed for this game since it is primarily 1st-person
### Install RealVR mod
- Disable TAA
    - Create `Cyberpunk 2077\engine\config\platform\pc\user.ini` and put this text inside it
```
[Developer/FeatureToggles]
Antialiasing = false
ScreenSpaceReflection = false
```
- Download the latest [ReShade](https://reshade.me/#download) to install SMAA/FXAA
    - Run the ReShade installer
    - Browse to to your `Cyberpunk 2077\bin\x64\Cyberpunk2077.exe` then click Next
    - Select DirectX 12 and click Next
    - Make sure `SweetFX` is checked and click Next, Next, Finish
- Extract the contents of RealVR into your `Cyberpunk 2077\bin\x64` directory (overwrite if asked)
- Run `RealConfig.bat`
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Change in-game settings:
    - Video: `Windowed` mode
    - Video: Set your `Resolution` to your desired render resolution
    - Video: `Monitor` to be your second monitor if using multiple displays
    - Graphics: Disable `Film Grain, Chromatic Aberration, Depth of Field, Lens Flare, Motion Blur`
- Open the RealVR menu using `PAUSE` and adjust these settings
    - When changing to `OpenVR` render, you will additionally have to select `I know what I'm doing` and `Don't Show Again` and `Always Ignore`
    - Adjust the `Target Pixels Per Degree` to be close to your render resolution and then select `Adapt Resolution`
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
    - You can try tweaking additional settings in the `CP2077` tab as well
    - The `ReShade` tab can be used to inject SMAA+FXAA as a replacement for TAA. Make sure SMAA is above FXAA and use the settings given here. Click the `Performance Mode` checkbox at the bottom when finished
<details>
<summary>Click to expand RealVR Settings</summary>

![image](https://github.com/user-attachments/assets/203a1e1d-8239-434f-b9ad-1616273237b6)
![Screenshot 2024-09-28 204728](https://github.com/user-attachments/assets/9e96265e-675c-4c11-8cf2-0512d2cb586e)
![Screenshot 2024-09-28 204805](https://github.com/user-attachments/assets/76cc82c1-9381-45f4-912b-4d3174c6919f)
</details>

- Adjust Graphics settings and try the Benchmark as desired
- Exit the game

### VRto3D Settings
- Close SteamVR if it is running
- Copy this profile into your `Steam\config\steamvr.vrsettings` only copy the contents inside `{ }` if you already have a `"vrto3d_display"` entry.
    - This has to be in proper JSON format, so make sure that `"vrto3d_display"` is inside the main outer `{ }` and that there's a comma on the entry preceding it.
<details>
<summary>Click to expand profile</summary>

```
   "vrto3d_display" : {
      "Cyberpunk2077.exe" : true,
      "Cyberpunk2077.exe/convergence" : 0.019999999552965164,
      "Cyberpunk2077.exe/ctrl_deadzone" : 0.05000000074505806,
      "Cyberpunk2077.exe/ctrl_sensitivity" : 0.67000031471252441,
      "Cyberpunk2077.exe/ctrl_toggle_key" : 1024,
      "Cyberpunk2077.exe/ctrl_toggle_type" : 2,
      "Cyberpunk2077.exe/ctrl_xinput" : true,
      "Cyberpunk2077.exe/depth" : 0.10000000149011612,
      "Cyberpunk2077.exe/hmd_height" : 1,
      "Cyberpunk2077.exe/load_xinput1" : false,
      "Cyberpunk2077.exe/load_xinput2" : false,
      "Cyberpunk2077.exe/load_xinput3" : true,
      "Cyberpunk2077.exe/num_user_settings" : 3,
      "Cyberpunk2077.exe/pitch_enable" : true,
      "Cyberpunk2077.exe/pitch_radius" : 0,
      "Cyberpunk2077.exe/pose_reset_key" : 103,
      "Cyberpunk2077.exe/reset_xinput" : false,
      "Cyberpunk2077.exe/user_convergence1" : 0.019999999552965164,
      "Cyberpunk2077.exe/user_convergence2" : 0.019999999552965164,
      "Cyberpunk2077.exe/user_convergence3" : 0.019999999552965164,
      "Cyberpunk2077.exe/user_depth1" : 0.5,
      "Cyberpunk2077.exe/user_depth2" : 0.10000000149011612,
      "Cyberpunk2077.exe/user_depth3" : 0.01699967123568058,
      "Cyberpunk2077.exe/user_key_type1" : 1,
      "Cyberpunk2077.exe/user_key_type2" : 2,
      "Cyberpunk2077.exe/user_key_type3" : 3,
      "Cyberpunk2077.exe/user_load_key1" : 97,
      "Cyberpunk2077.exe/user_load_key2" : 98,
      "Cyberpunk2077.exe/user_load_key3" : 65536,
      "Cyberpunk2077.exe/user_store_key1" : 100,
      "Cyberpunk2077.exe/user_store_key2" : 101,
      "Cyberpunk2077.exe/user_store_key3" : 102,
      "Cyberpunk2077.exe/yaw_enable" : false
   }
```
</details>

- This profile sets:
    - Pitch emulation without a radius
    - Pitch emulation is toggled when pressing the Guide button
    - A lower depth preset is active when holding the left trigger
- Pitch sensitivity can be adjusted in-game with `Ctrl -` and `Ctrl +`
- Adjust the `ctrl_deadzone` in the profile for your controller if desired
### Start the game and it should also start up your VRto3D driver and display in 3D on your screen.
- If you do not hear a beep, VRto3D failed to load the settings profile
- Enable VRto3D foregrounding with `Ctrl + F8` if needed
- Make the game window in focus for control to work
- While driving or in 3rd person perspectives, you may want to use the Guide button to toggle off pitch emulation
- Lower depths were used due to how close things get to the camera
</details>


## Elden Ring
<details>
<summary>Click to expand Elden Ring Instructions</summary>

- Works with Shadow of the Erdtree and Seamless Co-Op
- Camera isn't perfect, but should be playable

### Steam Input Profile to fix camera controls
- Connect your XInput controller
- In Steam->Settings->Controller make sure `Enable Steam Input for Xbox Controllers` is selected
- Copy this link and paste it into your web browser. Let it open Steam
- steam://controllerconfig/1245620/3339545669
- Select `Enable Steam Input` and then `Apply Layout`
- This changes Action Sets when you press `Select/Back`
- Modify the settings further as desired

### Install RealVR mod for Elden Ring
- Extract the files into your `ELDEN RING\Game` directory next to `eldenring.exe`
- Run `RealConfig.bat` and choose a preset - maybe try High
- Run the game from Steam
- Press `PAUSE` to dismiss RealVR
- Change in-game settings:
    - Screen Mode to `Windowed`
    - Resolution - can only choose 1:1 aspect ratio resolutions, so experiment with what gives you best visuals/performance
    - May want to disable Ray Tracing for performance
    - Antialiasing to `low` (avoids TAA halo)
    - Motion Blur and Depth of Field to `OFF`
    - Camera Auto Rotation and Camera Auto Wall Recovery to `OFF`
- Load your save game
- Open the RealVR menu using `PAUSE` and adjust these settings
    - Have to click the top button on the Quick Menu to get to main settings
    - When changing to `OpenVR` render, you may additionally have to select `I know what I'm doing` and `Don't Show Again` and `Always Ignore`
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
<details>
<summary>Click to expand RealVR Settings</summary>

![Screenshot 2024-09-28 151237](https://github.com/user-attachments/assets/0546b7f7-8356-4788-92d2-59a35bd2e1de)
![Screenshot 2024-09-28 151255](https://github.com/user-attachments/assets/9a274fba-597c-4da8-a660-c74a80757314)
![Screenshot 2024-09-28 151314](https://github.com/user-attachments/assets/f617a150-b85c-4bf7-9ab6-b3262e3b71dc)
</details>

### VRto3D Settings
- Close SteamVR if it is running
- Copy this profile into your `Steam\config\steamvr.vrsettings` only copy the contents inside `{ }` if you already have a `"vrto3d_display"` entry.
    - This has to be in proper JSON format, so make sure that `"vrto3d_display"` is inside the main outer `{ }` and that there's a comma on the entry preceding it.
<details>
<summary>Click to expand profile</summary>

```
   "vrto3d_display" : {
      "eldenring.exe" : true,
      "eldenring.exe/convergence" : 0.019999999552965164,
      "eldenring.exe/ctrl_deadzone" : 0.05000000074505806,
      "eldenring.exe/ctrl_sensitivity" : 0.50999981164932251,
      "eldenring.exe/ctrl_toggle_key" : 32,
      "eldenring.exe/ctrl_toggle_type" : 2,
      "eldenring.exe/ctrl_xinput" : true,
      "eldenring.exe/depth" : 0.5,
      "eldenring.exe/hmd_height" : 1,
      "eldenring.exe/load_xinput1" : false,
      "eldenring.exe/load_xinput2" : true,
      "eldenring.exe/load_xinput3" : false,
      "eldenring.exe/num_user_settings" : 3,
      "eldenring.exe/pitch_enable" : true,
      "eldenring.exe/pitch_radius" : 3.2899973392486572,
      "eldenring.exe/pose_reset_key" : 103,
      "eldenring.exe/reset_xinput" : false,
      "eldenring.exe/user_convergence1" : 0.019999999552965164,
      "eldenring.exe/user_convergence2" : 0.019999999552965164,
      "eldenring.exe/user_convergence3" : 0.019999999552965164,
      "eldenring.exe/user_depth1" : 0.5,
      "eldenring.exe/user_depth2" : 0.10000000149011612,
      "eldenring.exe/user_depth3" : 0.25,
      "eldenring.exe/user_key_type1" : 1,
      "eldenring.exe/user_key_type2" : 2,
      "eldenring.exe/user_key_type3" : 3,
      "eldenring.exe/user_load_key1" : 97,
      "eldenring.exe/user_load_key2" : 1024,
      "eldenring.exe/user_load_key3" : 99,
      "eldenring.exe/user_store_key1" : 100,
      "eldenring.exe/user_store_key2" : 101,
      "eldenring.exe/user_store_key3" : 102,
      "eldenring.exe/yaw_enable" : false
   }
```
</details>

- This profile sets:
    - Pitch emulation with a radius
    - Pitch emulation is toggled when pressing Select/Back
    - Clicking the Guide button will toggle between a lower and higher depth preset
- Pitch sensitivity can be adjusted in-game with `Ctrl -` and `Ctrl +` and the radius with `Ctrl [` and `Ctrl ]`
- Adjust the `ctrl_deadzone` in the profile for your controller if desired

### For multiplayer, use [Seamless Co-Op](https://www.nexusmods.com/eldenring/mods/510?tab=files)
- Extract the files into your game directory next to `eldenring.exe`
- Modify `SeamlessCoop/ersc_settings.ini` as desired
    - Set a `cooppassword` or the game won't launch!
- Use `ersc_launcher.exe` when running the game
    - Don't rename to `start_protected_game.exe` as it may cause the mod to not load

### Start Elden Ring and it should also start up your VRto3D driver and display in 3D on your screen.
- If you do not hear a beep, VRto3D failed to load the settings profile
- Enable VRto3D foregrounding with `Ctrl + F8` if needed
- Camera will still automatically move up/down some on slopes
    - Moving it left/right will cause this to occur and will also reset it on flat ground
    - Can also optionally nudge the mouse to move the camera height up/down
    - The in-game `Reset Camera y-axis` option may also help, but may interfere with lock-on
</details>


## Ghost of Tsushima
<details>
<summary>Click to expand Ghost of Tsushima Instructions</summary>

- Opening RealVR menu with `PAUSE` when Steam Input is enabled will crash the game, so be careful

### Steam Input Profile to fix camera controls
- Connect your XInput controller
- In Steam->Settings->Controller make sure `Enable Steam Input for Xbox Controllers` is selected
- Copy this link and paste it into your web browser. Let it open Steam
- steam://controllerconfig/2215430/3339627693
- Select `Enable Steam Input` and then `Apply Layout`
- Modify the settings further as desired

### Install RealVR mod
- Disable Steam Input in Steam by clicking on the Controller Icon and then `Disable Steam Input` to avoid crashing
- Extract the contents of RealVR into your `Ghost of Tsushima DIRECTOR'S CUT` directory
- Run `RealConfig.bat`
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Open the RealVR menu using `PAUSE` and adjust these settings
    - When changing to `OpenVR` render, you will additionally have to select `I know what I'm doing` and `Don't Show Again` and `Always Ignore`
    - Select `16:9` for the `Target Aspect Ratio` and adjust the `Target Pixels Per Degree` until it is close to your render resolution, then select `Adapt Resolution`
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
<details>
<summary>Click to expand RealVR Settings</summary>

![Screenshot 2024-09-28 184223](https://github.com/user-attachments/assets/84b0e148-be58-4c69-a456-d5a6bfb60da3)
![Screenshot 2024-09-28 184250](https://github.com/user-attachments/assets/e39d4df5-648f-46c9-8eea-804bbb24db3c)
</details>

- Change in-game settings:
    - Display: Select `windowed` mode (This may take a few restarts to stick)
    - Display: Optionally change monitor for multi-display use
    - Graphics: `Motion Blur Strength` to `0`
    - Graphics: `Depth of Field` to `Off`
    - Adjust others as desired
- Exit the game
- Enable Steam Input in Steam by clicking on the Controller Icon and then `Enable Steam Input`

### VRto3D Settings
- Close SteamVR if it is running
- Copy this profile into your `Steam\config\steamvr.vrsettings` only copy the contents inside `{ }` if you already have a `"vrto3d_display"` entry.
    - This has to be in proper JSON format, so make sure that `"vrto3d_display"` is inside the main outer `{ }` and that there's a comma on the entry preceding it.
<details>
<summary>Click to expand profile</summary>

```
   "vrto3d_display" : {
      "GhostOfTsushima.exe" : true,
      "GhostOfTsushima.exe/convergence" : 0.019999999552965164,
      "GhostOfTsushima.exe/ctrl_deadzone" : 0.05000000074505806,
      "GhostOfTsushima.exe/ctrl_sensitivity" : 0.40000057220458984,
      "GhostOfTsushima.exe/ctrl_toggle_key" : 8,
      "GhostOfTsushima.exe/ctrl_toggle_type" : 3,
      "GhostOfTsushima.exe/ctrl_xinput" : true,
      "GhostOfTsushima.exe/depth" : 0.5,
      "GhostOfTsushima.exe/hmd_height" : 1,
      "GhostOfTsushima.exe/load_xinput1" : false,
      "GhostOfTsushima.exe/load_xinput2" : true,
      "GhostOfTsushima.exe/load_xinput3" : false,
      "GhostOfTsushima.exe/num_user_settings" : 3,
      "GhostOfTsushima.exe/pitch_enable" : true,
      "GhostOfTsushima.exe/pitch_radius" : 2.5799980163574219,
      "GhostOfTsushima.exe/pose_reset_key" : 103,
      "GhostOfTsushima.exe/reset_xinput" : false,
      "GhostOfTsushima.exe/user_convergence1" : 0.019999999552965164,
      "GhostOfTsushima.exe/user_convergence2" : 0.019999999552965164,
      "GhostOfTsushima.exe/user_convergence3" : 0.019999999552965164,
      "GhostOfTsushima.exe/user_depth1" : 0.5,
      "GhostOfTsushima.exe/user_depth2" : 0.10000000149011612,
      "GhostOfTsushima.exe/user_depth3" : 0.25,
      "GhostOfTsushima.exe/user_key_type1" : 1,
      "GhostOfTsushima.exe/user_key_type2" : 2,
      "GhostOfTsushima.exe/user_key_type3" : 3,
      "GhostOfTsushima.exe/user_load_key1" : 97,
      "GhostOfTsushima.exe/user_load_key2" : 1024,
      "GhostOfTsushima.exe/user_load_key3" : 99,
      "GhostOfTsushima.exe/user_store_key1" : 100,
      "GhostOfTsushima.exe/user_store_key2" : 101,
      "GhostOfTsushima.exe/user_store_key3" : 102,
      "GhostOfTsushima.exe/yaw_enable" : false
   }
```
</details>

- This profile sets:
    - Pitch emulation with a radius
    - Pitch emulation is disabled while holding DPad Right
    - Clicking the Guide button will toggle between a lower and higher depth preset
- Pitch sensitivity can be adjusted in-game with `Ctrl -` and `Ctrl +` and the radius with `Ctrl [` and `Ctrl ]`
- Adjust the `ctrl_deadzone` in the profile for your controller if desired
### Start the game and it should also start up your VRto3D driver and display in 3D on your screen.
- If you do not hear a beep, VRto3D failed to load the settings profile
- Enable VRto3D foregrounding with `Ctrl + F8` if needed
- Make the game window in focus for control to work
- You may occasionally need to adjust the camera height using your mouse
- If the game suddenly looks very aliased, close it and SteamVR and try running the game again
</details>


## Horizon Zero Dawn
<details>
<summary>Click to expand Horizon Zero Dawn Instructions</summary>

### Steam Input Profile to fix camera controls
- Connect your XInput controller
- In Steam->Settings->Controller make sure `Enable Steam Input for Xbox Controllers` is selected
- Copy this link and paste it into your web browser. Let it open Steam
- steam://controllerconfig/1151640/3339613919
- Select `Enable Steam Input` and then `Apply Layout`
- Modify the settings further as desired

### Install RealVR mod
- Extract the contents of RealVR into your `Horizon Zero Dawn` directory
- Run `RealConfig.bat`
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Open the RealVR menu using `PAUSE` and adjust these settings
    - When changing to `OpenVR` render, you will additionally have to select `I know what I'm doing` and `Don't Show Again` and `Always Ignore`
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences
<details>
<summary>Click to expand RealVR Settings</summary>

![Screenshot 2024-09-28 173450](https://github.com/user-attachments/assets/a4b96ba7-6c91-4b74-bcff-a700653ccd88)
![Screenshot 2024-09-28 173512](https://github.com/user-attachments/assets/33b13d7a-e36e-4999-97bd-14edc759884a)
</details>

- Change in-game settings:
    - Necessary to use a 1:1 aspect ratio or cutscenes will render with chonky characters
    - Recommended settings (choose your own resolution)
![Screenshot 2024-09-28 174625](https://github.com/user-attachments/assets/5c7c12f1-8f80-4ba3-ae47-43866de64344)
    - Graphics: Disable `Motion Blur`
    - Adjust others as desired
- Exit the game

### VRto3D Settings
- Close SteamVR if it is running
- Copy this profile into your `Steam\config\steamvr.vrsettings` only copy the contents inside `{ }` if you already have a `"vrto3d_display"` entry.
    - This has to be in proper JSON format, so make sure that `"vrto3d_display"` is inside the main outer `{ }` and that there's a comma on the entry preceding it.
<details>
<summary>Click to expand profile</summary>

```
   "vrto3d_display" : {
      "HorizonZeroDawn.exe" : true,
      "HorizonZeroDawn.exe/convergence" : 0.019999999552965164,
      "HorizonZeroDawn.exe/ctrl_deadzone" : 0.05000000074505806,
      "HorizonZeroDawn.exe/ctrl_sensitivity" : 0.56000041961669922,
      "HorizonZeroDawn.exe/ctrl_toggle_key" : 256,
      "HorizonZeroDawn.exe/ctrl_toggle_type" : 3,
      "HorizonZeroDawn.exe/ctrl_xinput" : true,
      "HorizonZeroDawn.exe/depth" : 0.5,
      "HorizonZeroDawn.exe/hmd_height" : 1,
      "HorizonZeroDawn.exe/load_xinput1" : false,
      "HorizonZeroDawn.exe/load_xinput2" : true,
      "HorizonZeroDawn.exe/load_xinput3" : true,
      "HorizonZeroDawn.exe/num_user_settings" : 3,
      "HorizonZeroDawn.exe/pitch_enable" : true,
      "HorizonZeroDawn.exe/pitch_radius" : 2.9199976921081543,
      "HorizonZeroDawn.exe/pose_reset_key" : 103,
      "HorizonZeroDawn.exe/reset_xinput" : false,
      "HorizonZeroDawn.exe/user_convergence1" : 0.019999999552965164,
      "HorizonZeroDawn.exe/user_convergence2" : 0.019999999552965164,
      "HorizonZeroDawn.exe/user_convergence3" : 0.019999999552965164,
      "HorizonZeroDawn.exe/user_depth1" : 0.5,
      "HorizonZeroDawn.exe/user_depth2" : 0.10000000149011612,
      "HorizonZeroDawn.exe/user_depth3" : 0.25,
      "HorizonZeroDawn.exe/user_key_type1" : 1,
      "HorizonZeroDawn.exe/user_key_type2" : 2,
      "HorizonZeroDawn.exe/user_key_type3" : 3,
      "HorizonZeroDawn.exe/user_load_key1" : 97,
      "HorizonZeroDawn.exe/user_load_key2" : 1024,
      "HorizonZeroDawn.exe/user_load_key3" : 65536,
      "HorizonZeroDawn.exe/user_store_key1" : 100,
      "HorizonZeroDawn.exe/user_store_key2" : 101,
      "HorizonZeroDawn.exe/user_store_key3" : 102,
      "HorizonZeroDawn.exe/yaw_enable" : false
   }
```
</details>

- This profile sets:
    - Pitch emulation with a radius
    - Pitch emulation is disabled while holding left bumper
    - A lower depth preset is active when holding the left trigger
    - Clicking the Guide button will toggle between a lower and higher depth preset
- Pitch sensitivity can be adjusted in-game with `Ctrl -` and `Ctrl +` and the radius with `Ctrl [` and `Ctrl ]`
- Adjust the `ctrl_deadzone` in the profile for your controller if desired
### Start the game and it should also start up your VRto3D driver and display in 3D on your screen.
- If you do not hear a beep, VRto3D failed to load the settings profile
- Enable VRto3D foregrounding with `Ctrl + F8` if needed
- Make the game window in focus for control to work
- HUD will only draw in the center 2/3rds of the screen due to the 1:1 aspect ratio
</details>


## Spider-Man
<details>
<summary>Click to expand Spider-Man Instructions</summary>

- Opening RealVR menu with `PAUSE` when Steam Input is enabled will crash the game, so be careful
- Worst camera for any RealVR mod
    - Camera moves around a lot so it's not possible to just replace it with HMD movement
    - It is playable using the in-game camera's height movement and pitch emulation without a radius
    - Pitch emulation was tuned to match full-speed camera movement up/down
    - Slightly moving the right stick up/down will only pitch the camera and not move it up/down, so you can use this to adjust the pitch separate from the up/down as needed

### Steam Input Profile not included because it makes the camera worse

### Install RealVR mod
- Disable Steam Input in Steam by clicking on the Controller Icon and then `Disable Steam Input` to avoid crashing
- Launch the game once
- Change in-game settings:
    - Display: Resolution to your render resolution
    - Display: Select `windowed` mode
    - Display: Optionally change monitor for multi-display use
    - Display: Aspect Ratio `16:9`
    - Graphics: `Motion Blur Strength and Film Grain Strength` to `0`
    - Graphics: `Depth of Field, Chromatic Aberration, Vignette` to `Off`
    - Adjust others as desired
- Extract the contents of RealVR into your `Marvel's Spider-Man Remastered` directory
- Run `RealConfig.bat`
- Press `PAUSE` to dismiss RealVR
- Open the RealVR menu using `PAUSE` and adjust these settings
    - When changing to `OpenVR` render, you will additionally have to select `I know what I'm doing` and `Don't Show Again` and `Always Ignore`
    - Don't touch `Target Pixels Per Degree` as it seems to default to your configured VRto3D render resolution
    - Choose between `Legacy AER` and `1/2 Rate` Rendering depending on your preferences - both look pretty bad with the fast movement of this game
    - Nothing interesting on the `Spidey` tab
<details>
<summary>Click to expand RealVR Settings</summary>

![Screenshot 2024-09-29 195100](https://github.com/user-attachments/assets/035241b8-8e06-4f5a-9580-5151941d36ef)
</details>

- Exit the game

### VRto3D Settings
- Close SteamVR if it is running
- Copy this profile into your `Steam\config\steamvr.vrsettings` only copy the contents inside `{ }` if you already have a `"vrto3d_display"` entry.
    - This has to be in proper JSON format, so make sure that `"vrto3d_display"` is inside the main outer `{ }` and that there's a comma on the entry preceding it.
<details>
<summary>Click to expand profile</summary>

```
   "vrto3d_display" : {
      "Spider-Man.exe" : true,
      "Spider-Man.exe/convergence" : 0.019999999552965164,
      "Spider-Man.exe/ctrl_deadzone" : 0.05000000074505806,
      "Spider-Man.exe/ctrl_sensitivity" : 0.57000041007995605,
      "Spider-Man.exe/ctrl_toggle_key" : 256,
      "Spider-Man.exe/ctrl_toggle_type" : 3,
      "Spider-Man.exe/ctrl_xinput" : true,
      "Spider-Man.exe/depth" : 0.5,
      "Spider-Man.exe/hmd_height" : 1,
      "Spider-Man.exe/load_xinput1" : false,
      "Spider-Man.exe/load_xinput2" : true,
      "Spider-Man.exe/load_xinput3" : false,
      "Spider-Man.exe/num_user_settings" : 3,
      "Spider-Man.exe/pitch_enable" : true,
      "Spider-Man.exe/pitch_radius" : 0,
      "Spider-Man.exe/pose_reset_key" : 103,
      "Spider-Man.exe/reset_xinput" : false,
      "Spider-Man.exe/user_convergence1" : 0.019999999552965164,
      "Spider-Man.exe/user_convergence2" : 0.019999999552965164,
      "Spider-Man.exe/user_convergence3" : 0.019999999552965164,
      "Spider-Man.exe/user_depth1" : 0.5,
      "Spider-Man.exe/user_depth2" : 0.10000000149011612,
      "Spider-Man.exe/user_depth3" : 0.25,
      "Spider-Man.exe/user_key_type1" : 1,
      "Spider-Man.exe/user_key_type2" : 2,
      "Spider-Man.exe/user_key_type3" : 3,
      "Spider-Man.exe/user_load_key1" : 97,
      "Spider-Man.exe/user_load_key2" : 1024,
      "Spider-Man.exe/user_load_key3" : 99,
      "Spider-Man.exe/user_store_key1" : 100,
      "Spider-Man.exe/user_store_key2" : 101,
      "Spider-Man.exe/user_store_key3" : 102,
      "Spider-Man.exe/yaw_enable" : false
   }
```
</details>

- This profile sets:
    - Pitch emulation without a radius
    - Pitch emulation is disabled while holding left shoulder
    - Clicking the Guide button will toggle between a lower and higher depth preset
- Pitch sensitivity can be adjusted in-game with `Ctrl -` and `Ctrl +`
- Adjust the `ctrl_deadzone` in the profile for your controller if desired
### Start the game and it should also start up your VRto3D driver and display in 3D on your screen.
- If you do not hear a beep, VRto3D failed to load the settings profile
- Enable VRto3D foregrounding with `Ctrl + F8` if needed
- Make the game window in focus for control to work
- You may occasionally need to adjust the camera height using your mouse
</details>


## Gangsters 1 DE
<details>
<summary>Click to expand Gangsters 1 DE Instructions</summary>

- The RealVR version for this is no longer available officially. You will need to find `v5.0.2`
- TAA Ghosting is pretty bad in this game at higher depth settings

### Steam Input Profile to fix camera controls
- Connect your XInput controller
- In Steam->Settings->Controller make sure `Enable Steam Input for Xbox Controllers` is selected
- Copy this link and paste it into your web browser. Let it open Steam
- steam://controllerconfig/1030840/3340722570
- Select `Enable Steam Input` and then `Apply Layout`
- Modify the settings further as desired
### Install RealVR mod
- Extract the contents of RealVR v5.0.2 into your game's directory
- Run `RealConfig.bat` and choose a preset. Recommend choosing the Optimized preset
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Change in-game Display settings:
    - Set `Fullscreen, Depth of Field, Motion Blur` to `OFF`
    - Set `Window Borders` to `ON`
    - Set your `Resolution` to your desired render resolution
- Open the RealVR menu using `PAUSE` and adjust these settings
<details>
<summary>Click to expand RealVR Settings</summary>

![Screenshot 2024-09-30 124343](https://github.com/user-attachments/assets/1de0e2ee-164a-458e-9a8b-493aa40dda8f)
![Screenshot 2024-09-30 124444](https://github.com/user-attachments/assets/f3a4d90d-a503-4314-9ba9-f2d1c711f397)
</details>

- Exit the game

### VRto3D Settings
- Close SteamVR if it is running
- Copy this profile into your `Steam\config\steamvr.vrsettings` only copy the contents inside `{ }` if you already have a `"vrto3d_display"` entry.
    - This has to be in proper JSON format, so make sure that `"vrto3d_display"` is inside the main outer `{ }` and that there's a comma on the entry preceding it.
<details>
<summary>Click to expand profile</summary>

```
   "vrto3d_display" : {
      "mafiadefinitiveedition.exe" : true,
      "mafiadefinitiveedition.exe/convergence" : 0.019999999552965164,
      "mafiadefinitiveedition.exe/ctrl_deadzone" : 0.05000000074505806,
      "mafiadefinitiveedition.exe/ctrl_sensitivity" : 0.54000043869018555,
      "mafiadefinitiveedition.exe/ctrl_toggle_key" : 256,
      "mafiadefinitiveedition.exe/ctrl_toggle_type" : 3,
      "mafiadefinitiveedition.exe/ctrl_xinput" : true,
      "mafiadefinitiveedition.exe/depth" : 0.5,
      "mafiadefinitiveedition.exe/hmd_height" : 1,
      "mafiadefinitiveedition.exe/load_xinput1" : false,
      "mafiadefinitiveedition.exe/load_xinput2" : true,
      "mafiadefinitiveedition.exe/load_xinput3" : false,
      "mafiadefinitiveedition.exe/num_user_settings" : 3,
      "mafiadefinitiveedition.exe/pitch_enable" : true,
      "mafiadefinitiveedition.exe/pitch_radius" : 2.4299981594085693,
      "mafiadefinitiveedition.exe/pose_reset_key" : 103,
      "mafiadefinitiveedition.exe/reset_xinput" : false,
      "mafiadefinitiveedition.exe/user_convergence1" : 0.019999999552965164,
      "mafiadefinitiveedition.exe/user_convergence2" : 0.019999999552965164,
      "mafiadefinitiveedition.exe/user_convergence3" : 0.019999999552965164,
      "mafiadefinitiveedition.exe/user_depth1" : 0.5,
      "mafiadefinitiveedition.exe/user_depth2" : 0.10000000149011612,
      "mafiadefinitiveedition.exe/user_depth3" : 0.25,
      "mafiadefinitiveedition.exe/user_key_type1" : 1,
      "mafiadefinitiveedition.exe/user_key_type2" : 2,
      "mafiadefinitiveedition.exe/user_key_type3" : 3,
      "mafiadefinitiveedition.exe/user_load_key1" : 97,
      "mafiadefinitiveedition.exe/user_load_key2" : 1024,
      "mafiadefinitiveedition.exe/user_load_key3" : 99,
      "mafiadefinitiveedition.exe/user_store_key1" : 100,
      "mafiadefinitiveedition.exe/user_store_key2" : 101,
      "mafiadefinitiveedition.exe/user_store_key3" : 102,
      "mafiadefinitiveedition.exe/yaw_enable" : false
   }
```
</details>

- This profile sets:
    - Pitch emulation with a radius
    - Pitch emulation is disabled while holding left bumper
    - Clicking the Guide button will toggle between a lower and higher depth preset
- Pitch sensitivity can be adjusted in-game with `Ctrl -` and `Ctrl +` and the radius with `Ctrl [` and `Ctrl ]`
- Adjust the `ctrl_deadzone` in the profile for your controller if desired

### Start the game and it should also start up your VRto3D driver and display in 3D on your screen.
- If you do not hear a beep, VRto3D failed to load the settings profile
- Enable VRto3D foregrounding with `Ctrl + F8` if needed
- Make the game window in focus for control to work
</details>


## Western Simulator 2
<details>
<summary>Click to expand Western Simulator 2 Instructions</summary>

- The RealVR version for this is no longer available officially. You will need to find `v5.0.2`
- Recent updates seem to have broken stability with RealVR, so you may find an old version like `1436.28` works better
    - Opening settings with VR enabled probably will crash the game
- If using the latest version, you will always get this pop-up error on a black screen when starting the game in VR. Alt-Tab to it and press OK

![Screenshot 2024-09-28 002923](https://github.com/user-attachments/assets/85839c76-146b-465d-af6d-c6ddd96dc5b6)
### Steam Input Profile to fix camera controls
- Connect your XInput controller
- In Steam->Settings->Controller make sure `Enable Steam Input for Xbox Controllers` is selected
- Copy this link and paste it into your web browser. Let it open Steam
- steam://controllerconfig/1174180/3339080842
- Select `Enable Steam Input` and then `Apply Layout`
- Modify the settings further as desired
### Install RealVR mod
- Extract the contents of RealVR v5.0.2 into your game's directory
- Run `RealConfig.bat` and choose a preset. Recommend choosing the Optimized preset
- Launch the game once
- Press `PAUSE` to dismiss RealVR
- Open the RealVR menu using `PAUSE` and adjust these settings
<details>
<summary>Click to expand RealVR Settings</summary>

![Screenshot 2024-09-28 001236](https://github.com/user-attachments/assets/d0b50e38-22e2-48e5-b1a4-189f2fab265c)
![Screenshot 2024-09-28 001356](https://github.com/user-attachments/assets/e8d9deb5-6cfa-4ec2-86c2-9c3327850ae3)
</details>

- Press `PAUSE` to close the RealVR window and then quit the game
- Edit `commandline.txt` and add these lines with your desired render resolution:
```
-width 1920
-height 1080
```
- Edit `RealVR.ini` and change these settings. `BaseWindowSize` should be your `(desired render resolution) / 1.25`
```
BaseWindowSize=1536,864
ResScaleOverride=11
```
- Temporarily rename `RealVR64.dll` to `RealVR64.dllbak` to temporarily disable VR
- Start the game
- Change Graphics options to display in `Windowed` mode at a 16:9 resolution
- Edit any other settings you want now, as you can't open settings while VR is active
- If using multi-monitor, change the display monitor
- Exit the game
- Rename back to `RealVR64.dll`
### VRto3D Settings
- Close SteamVR if it is running
- Copy this profile into your `Steam\config\steamvr.vrsettings` only copy the contents inside `{ }` if you already have a `"vrto3d_display"` entry.
    - This has to be in proper JSON format, so make sure that `"vrto3d_display"` is inside the main outer `{ }` and that there's a comma on the entry preceding it.
<details>
<summary>Click to expand profile</summary>

```
   "vrto3d_display" : {
      "RDR2.exe" : true,
      "RDR2.exe/convergence" : 0.019999999552965164,
      "RDR2.exe/ctrl_deadzone" : 0.05000000074505806,
      "RDR2.exe/ctrl_sensitivity" : 0.28999999165534973,
      "RDR2.exe/ctrl_toggle_key" : 256,
      "RDR2.exe/ctrl_toggle_type" : 3,
      "RDR2.exe/ctrl_xinput" : true,
      "RDR2.exe/depth" : 0.5,
      "RDR2.exe/hmd_height" : 1,
      "RDR2.exe/load_xinput1" : false,
      "RDR2.exe/load_xinput2" : true,
      "RDR2.exe/load_xinput3" : true,
      "RDR2.exe/num_user_settings" : 3,
      "RDR2.exe/pitch_enable" : true,
      "RDR2.exe/pitch_radius" : 3.2299973964691162,
      "RDR2.exe/pose_reset_key" : 103,
      "RDR2.exe/reset_xinput" : false,
      "RDR2.exe/user_convergence1" : 0.019999999552965164,
      "RDR2.exe/user_convergence2" : 0.019999999552965164,
      "RDR2.exe/user_convergence3" : 0.019999999552965164,
      "RDR2.exe/user_depth1" : 0.5,
      "RDR2.exe/user_depth2" : 0.10000000149011612,
      "RDR2.exe/user_depth3" : 0.25,
      "RDR2.exe/user_key_type1" : 1,
      "RDR2.exe/user_key_type2" : 2,
      "RDR2.exe/user_key_type3" : 3,
      "RDR2.exe/user_load_key1" : 97,
      "RDR2.exe/user_load_key2" : 1024,
      "RDR2.exe/user_load_key3" : 65536,
      "RDR2.exe/user_store_key1" : 100,
      "RDR2.exe/user_store_key2" : 101,
      "RDR2.exe/user_store_key3" : 102,
      "RDR2.exe/yaw_enable" : false
   }
```
</details>

- This profile sets:
    - Pitch emulation with a radius
    - Pitch emulation is disabled while holding left bumper
    - A lower depth preset is active when holding the left trigger
    - Clicking the Guide button will toggle between a lower and higher depth preset
- Pitch sensitivity can be adjusted in-game with `Ctrl -` and `Ctrl +` and the radius with `Ctrl [` and `Ctrl ]`
- Adjust the `ctrl_deadzone` in the profile for your controller if desired

### Start the game and it should also start up your VRto3D driver and display in 3D on your screen.
- If you do not hear a beep, VRto3D failed to load the settings profile
- Enable VRto3D foregrounding with `Ctrl + F8` if needed
- Make the game window in focus for control to work
- The camera may still automatically move when it hits obstructions, so you may need to use your mouse to recenter it
</details>