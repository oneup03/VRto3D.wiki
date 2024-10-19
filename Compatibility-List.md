### Here is a list of mods/games that have been tested and their current status with VRto3D.
For VRto3D support, join the [3DVision discord](https://discord.gg/tXHYhNK) and ask on the vrto3d channel there

To find VR mods, join the [Flat2VR Discord](https://flat2vr.com) and use the `mod-access` and individual `mod-join` channels to add yourself to individual VR mod channels

The status is categorized from Compatible > Playable > Incompatible.
- Compatible games play just like native 3D games
- Playable games have some issues, likely with the game camera or controls
- Incompatible games just don't work for one reason or another

Single Display column indicates if a game has been tested and works on a single display. The game window usually has to be run in windowed mode to work.
- Yes - should work fine out of the box
- Debug - requires `debug_enable` set to `true` to work. May require running mods in OpenXR mode
- No - game has some issue preventing it from working
### If the Notes don't mention a particular value for pitch/yaw settings, assume you should have it set to the default values. 

### Once you have a game working as desired, use `Ctrl + F7` hotkey to save a profile for the game with your current settings. Profiles get loaded automatically if they exist


| Game/Mod              | Status    | Notes                                                                                 | Single Display |
|-----------------------|-----------|---------------------------------------------------------------------------------------|----------------|
| HelixVision DX9 | Compatible | Follow the [setup instructions](https://github.com/oneup03/VRto3D/wiki/HelixVision,-Katanga,-and-DX9) to get DX9 HelixMod games working on Nvidia GPUs | Debug |
| [REALVR](https://patreon.com/realvr) | Compatible | `v14.1.0` and newer. Requires more in-depth configuration [See Guide](https://github.com/oneup03/VRto3D/wiki/Luke-Ross-RealVR-Mods) | Debug |
| REFramework [Release](https://github.com/praydog/REFramework/releases) [Nightly](https://github.com/praydog/REFramework-nightly/releases) [pd_upscaler](https://github.com/praydog/REFramework/actions/runs/11318179052) | Compatible | Try running in OpenVR mode first then OpenXR mode if you run into issues (delete openvr_api.dll). If the in-game camera y-axis is locked, edit the corresponding LUA file in reframework/autorun and remove the section that starts with `Stop the player from rotating the camera vertically` from the `if` down to its `end` | Yes |
| UEVR [Release](https://github.com/praydog/UEVR/releases) [Nightly](https://github.com/praydog/UEVR-nightly/releases) | Compatible | Try running in OpenVR mode first then OpenXR mode if you run into issues. Adjust VR_RenderingMethod and VR_SyncedSequentialMethod per guidelines on [Flat2VR discord](https://discord.com/channels/747967102895390741/1062167556129030164) | Debug |
| [UUVR](https://raicuparta.com/rai-pal) | Playable | Unity injector is currently early in development and is not compatible with many games. There are currently weird issues with UI size and position in games that do work. Check out the [Flat2VR Discord](https://discord.com/channels/747967102895390741/1263394639524921414) for more support | Yes |
| Adventure Time: Magic Man's Head Games | Compatible | Set the `pitch_enable` flag to true | |
| Assetto Corsa Competizione | Compatible | Set the `pitch_enable` flag to true | Yes |
| Automobilista 2 | Compatible | Optionally set the `pitch_enable` and `yaw_enable` flags to true. Game refuses to run on anything but the main display. Make your 2D display primary then use `Win+Shift+Arrows` to move your headset window to your 3D display. Nothing will display until you get in-race | |
| Battle Zone | Compatible | Set the `pitch_enable` and optionally `yaw_enable` flags to true. Use `Ctrl + F9` to toggle height for the forced floor calibration. Use the configured `ctrl_toggle_key` to toggle pitch & yaw on/off in-game | |
| BeamNG.Drive | Compatible | Start SteamVR first. Run in Vulkan mode, uncheck `Use VR Controllers` in settings and tweak others as desired. Press `Ctrl + Num0` twice to start VR | |
| Catlateral Damage | Incompatible | Only supports motion controls | |
| Dirt Rally 2.0 | Compatible | Use `Alt + Enter` to make the game windowed and move it to your second display. Adjust VR comfort settings in-game as desired | Debug |
| Doom VFR | Compatible | Set the `pitch_enable` flag to true. Enable smooth locomotion in-game | |
| Dragonflight | Incompatible | Only supports motion controls | |
| Dyschronia | Playable | Set the `pitch_enable` and `yaw_enable` flags to true. Install Driver4VR to emulate controllers | |
| EA WRC | Compatible | Enable VR in game and modify the VR comfort settings | Debug |
| Elite Dangerous | Compatible | Change the monitor in game to secondary. Set the `pitch_enable` and `yaw_enable` flags to true. Use the configured `ctrl_toggle_key` to toggle pitch & yaw on/off in-game. Use the configured `pose_reset_key` to recenter your view | |
| Epic Roller Coasters | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true | |
| Faceted Flight | Playable | Set the `pitch_enable` and `yaw_enable` flags to true. Game also uses right stick for control  | |
| The Falconeer | Compatible | Set the `pitch_enable` flag to true | |
| Gal*Gun 2 | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true | |
| Gnomes vs Fairies | Compatible | Set the `pitch_enable` flag to true | |
| Google Spotlight Stories | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true | |
| House of the Dying Sun | Compatible | Set the `pitch_enable` flag to true | |
| I Am Sakuya Touhou FPS Game VR | Compatible |  | |
| The Invisible Hours | Incompatible | Only supports motion controls | |
| KIN | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true  | |
| Lost Ember VR | Compatible | Disable all VR "comfort" settings in-game | |
| Lucky's Tale VR | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true | |
| Mervils: a VR Adventure | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true | |
| Moss & Moss 2 | Incompatible | Only supports motion controls | |
| No Man's Sky | Incompatible | Game supports XInput, but it's currently broken in menus | |
| Omega Agent | Compatible | Set the `pitch_enable` flag to true | |
| Poly Runner VR | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true. In-game switch to gamepad  | |
| Project CARS | Compatible | Optionally set the `pitch_enable` and `yaw_enable` flags to true | |
| Project CARS 2 | Compatible | Optionally set the `pitch_enable` and `yaw_enable` flags to true | Debug |
| Psychonauts in the Rhombus of Ruin | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true. Use `Ctrl + F9` to toggle height to lower value  | |
| Republique VR | Playable | Set the `pitch_enable` and `yaw_enable` flags to true. Install Driver4VR to emulate controllers | |
| Rez Infinite | Compatible | May want to tweak in-game settings (3D Depth to max) | |
| Rise of the Tomb Raider | Incompatible | Needs pitch_enable, but game prevents it from working | |
| Sayonara Umihara Kawase | Compatible | Recommend Diorama mode in-game | |
| Senza Peso | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true | |
| Sky Squadron | Compatible | Launch game in normal mode, not VR mode. It will still display in VR, but XInput controls will work | |
| Skyrim VR | Compatible | Set the `pitch_enable` flag to true. May benefit from Yaw emulation | |
| The Spy Who Shrunk Me | Incompatible | Only supports motion controls | |
| Star Wars Squadrons | Compatible | May need to tweak some in-game settings such as audio output | |
| Subnautica | Compatible | Set the `pitch_enable` flag to true | |
| SwingStar VR | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true  | |
| Tetris Effect Connected | Compatible |  | |
| Theseus | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true | |
| Thumper | Compatible |  | |
| Tokyo Chronos | Playable | Set the `pitch_enable` and `yaw_enable` flags to true. Install Driver4VR to emulate controllers | |
| Ultrawings | Incompatible | Blackscreen on startup | |
| Wacky Wings | Compatible | Set the `pitch_enable` and `yaw_enable` flags to true | |
| Windlands | Compatible | Set the `pitch_enable` flag to true. Disable all the VR "comfort" settings in-game | |
| Windlands 2 | Incompatible | Only supports motion controls | |
| Zone of the Enders 2 | Compatible | Disable all VR "comfort" settings in-game | |

### These games on Steam may work, but it's hard to say definitively if they aren't motion-control only or require HMD pitch/yaw emulation or have other issues. 
- [VR Only Games](https://steamdb.info/instantsearch/?refinementList%5BhardwareCategories%5D%5B0%5D=VR%20Only&refinementList%5BhardwareCategories%5D%5B1%5D=Full%20Controller%20Support)
- [VR Supported Games](https://steamdb.info/instantsearch/?refinementList%5BhardwareCategories%5D%5B0%5D=Full%20Controller%20Support&refinementList%5BhardwareCategories%5D%5B1%5D=VR%20Supported)