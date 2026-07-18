VRto3D is a SteamVR "HMD" and as such can utilize Lighthouse tracked devices. It is thus possible to play even more VR games in 3D by setting up motion controllers.
Just using the Vive Tracker for head tracking works great in flying/driving games - you don't need to use the motion controllers if you don't want to.


## Hardware Requirements
- At least 1 Lighthouse (can be V1 or V2)
- 1 Vive Tracker (any version should work, V3 tested)
    - It is also possible to use the Open Track support for 3DoF and set the HMD Pose offsets (Height/X/Y/Yaw) from the VRto3D OSD `Tracking` tab (`Ctrl + Home` or `Start + D-Pad Down`), but it's trickier to get the offsets right
- Some way to mount the tracker onto the top of your head. I used cheap plastic crafting headbands (headphones could work too) + foam mounting tape + 3D printed part + 1/4-20 male to male tripod screw
    - Here's the [3D part stl](https://github.com/oneup03/VRto3D/blob/main/ViveTrackerAdapter.stl) that will need tapping with a 1/4-20 tap
    - Example photo: <img src="https://github.com/user-attachments/assets/07b1a6c6-8aa5-458f-b9fa-5f62832beec9" width="320" height="240">

- 2 Tracked controllers (Vive Wands tested)
- 3 "Watchman" USB Dongles for Vive Tracker/Controllers (there are 3rd party alternatives that may work) (wired mode may also work but isn't recommended)
- Optional USB Hub


## VRto3D Steps
- Get [VRto3D setup for your display](https://oneup03.github.io/VRto3D/#installation) if it's not already set
- Set these values from the VRto3D OSD (`Ctrl + Home` or `Start + D-Pad Down`) - use the `Stereo` tab for `fov`/`depth`/`convergence` and the `System`/`Tracking` tabs for the rest - then click `Save Default Cfg`. You can also edit them directly in `Steam\config\vrto3d\default_config.json`:
```
    "fov": 90.0,
    "depth": 0.065,
    "convergence": 0.86,
    "dash_enable": true,
    "pitch_enable": false,
    "yaw_enable": false,
    "use_open_track": false,
```
- If you want to play some games with motion controls instead of a gamepad, you may also need to modify individual game VRto3D config files to disable pitch/yaw 


## SteamVR Vive Tracker Steps
0. (Uninstall OpenVR Input Emulator if you have it installed)
1. Mount your Vive tracker to your head, You must mount the Tracker with Charging port facing backwards 
2. Connect your Vive tracker to SteamVR using its dongle
3. Update your tracker firmware through SteamVR if needed
4. On the SteamVR Status window click the Menu Button -> Settings -> Controlloers -> Manage Vive Trackers
5. Assign your tracker a 'Camera' role
6. Exit SteamVR 
7. Now you need to edit your steamvr.vrsettings (located in Steam\config)

Add a following line: 

      "TrackingOverrides" : {    
         "/devices/htc/vive_trackerLHR-SERIALGOESHERE" : "/user/head" 
      },
    
    
  Replace SERIALGOESHERE with your trackers serial number which you can find in "trackers" section use the tracker with camera role:     
      
      "trackers" : {
         "/devices/htc/vive_trackerLHR-YOURSERIAL" : "TrackerRole_Camera"
      }
      
7. Save the file. 
8. Turn on your tracker and start SteamVR.
9. Upon opening SteamVR, VRto3D should start to follow the Vive Tracker, but rotated 90 degrees offset (fixed in next section)


## Vive Tracker Firmware Steps
1. Exit SteamVR
2. For safety, disconnect all SteamVR devices (HMDs, Trackers, Dongles...)
3. Connect just your head Vive tracker with USB cable
4. Run lighthouse_console.exe (Usually in: Steam\steamapps\common\SteamVR\tools\lighthouse\bin\win64)
5. Execute this commands: 
* serial (you shold see only your tracker connected as LHR-YOURSERIAL from previous steps.)
* serial LHR-YOURSERIAL
* downloadconfig 
6. You will now have config file LHR-YOURSERIAL.json in the same directory, Back up this file! **(IMPORTANT)**
7. Open the config with notepad and edit the `plus_z` to match (don't touch other fields): 
```json
"head": {
        "plus_x": [
            1,
            0,
            0
        ],
        "plus_z": [
            0,
            -1,
            0
        ],
        "position": [
            0,
            0,
            -0.001500000013038516
        ]
},
```
8. Additional changes can be made if you want a different mounting angle or position offset. Reference <a href="https://github.com/ValveSoftware/openvr/wiki/The-JSON-File-(Lighthouse-Devices)" target="_blank" rel="noopener noreferrer">Valve's Documentation</a> for more details.
9. Save the file. 
10. Now execute this command in lighthouse_console.exe: uploadconfig LHR-YOURSERIAL.json
11. That's it, close the lighthouse console, plug in all your VR stuff and go test it in SteamVR!
12. Make sure to keep the backup json file somewhere safe, as if you ever want to go back to using your tracker for something else you'll need to upload the original config file to it


## Troubleshooting
- You may need to use <a href="https://store.steampowered.com/app/1009850/OVR_Advanced_Settings/" target="_blank" rel="noopener noreferrer">OVR Advanced Settings</a> to set the floor of your environment. Launch the app in its `Desktop Mode`. Under `Space Fix` run the `Fix Floor` steps - placing a controller on the ground and pressing a button


## Cheap Alternatives
- VRto3D Pitch & Yaw emulation
    - Allows you to move the HMD camera, but doesn't give you 6DoF tracking or motion controls
    - Enable `Pitch (right stick)` and `Yaw (right stick)` under `XInput (Xbox) Controller` on the VRto3D OSD `Tracking` tab (`Ctrl + Home` or `Start + D-Pad Down`)
- Open Track 
    - 3DoF head tracking can work well with the OpenTrack support built into VRto3D. You can utilize Cameras, small IMUs, a smartphone, etc.
    - Tick `Enable OpenTrack` and set the `UDP Port` (if necessary) on the VRto3D OSD `Tracking` tab (`Ctrl + Home` or `Start + D-Pad Down`); a port change needs a SteamVR restart
    - Available <a href="https://github.com/opentrack/opentrack" target="_blank" rel="noopener noreferrer">here</a>
- Driver4VR
    - A comprehensive paid solution that supports a wide variety of hardware including PS Move controllers, Kinect, webcams, JoyCons, Wiimotes, and more for motion controls
    - You can even use a Xbox controller, but it's quite janky
    - Many controllers are limited to 3DoF only without additional tracking like Kinect or Cameras
    - Available <a href="https://www.driver4vr.com/" target="_blank" rel="noopener noreferrer">here</a>