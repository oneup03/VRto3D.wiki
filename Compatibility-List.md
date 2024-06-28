### Here is a list of mods/games that have been tested and their current status with VRto3D.

| Game/Mod              | Status    | Notes                                                                                 |
|-----------------------|-----------|---------------------------------------------------------------------------------------|
| [REALVR](https://patreon.com/realvr) | Playable | Luke Ross' mods all block in-game camera y-axis movement or replace it with height adjustment. First person games are playable by setting the `ctrl_enable` flag to true. Third person games are not as playable due to the y-axis height adjustment mod |
| [REFramework](https://github.com/praydog/REFramework/releases) | Compatible | Run in OpenXR mode (delete openvr_api.dll). If the in-game camera y-axis is locked, edit the corresponding LUA file in reframework/autorun and remove the section that starts with `Stop the player from rotating the camera vertically` from the `if` down to its `end` |
| [UEVR](https://github.com/praydog/UEVR/releases) | Compatible | Run injector in OpenXR mode and adjust VR_RenderingMethod and VR_SyncedSequentialMethod per guidelines on [Flat2VR discord](https://discord.com/channels/747967102895390741/1062167556129030164) |
| Adventure Time: Magic Man's Head Games | Compatible | Set the `ctrl_enable` flag to true |
| Battle Zone | Incompatible | Game sticks you in the floor - need to debug positional calibration |
| Catlateral Damage | Incompatible | Only supports motion controls |
| Dragonflight | Incompatible | Only supports motion controls |
| Dyschronia | Incompatible | Only supports motion controls |
| Faceted Flight | Incompatible | TBD Needs Yaw emulation  |
| The Falconeer | Compatible | Set the `ctrl_enable` flag to true |
| Gnomes vs Fairies | Compatible | Set the `ctrl_enable` flag to true |
| House of the Dying Sun | Compatible | Set the `ctrl_enable` flag to true |
| I Am Sakuya Touhou FPS Game VR | Playable | Set the `ctrl_enable` flag to true. Character height is wrong |
| The Invisible Hours | Incompatible | Only supports motion controls |
| KIN | Incompatible | TBD Needs Yaw emulation  |
| Lost Ember VR | Compatible | Disable all VR "comfort" settings in-game |
| Mervils: a VR Adventure | Compatible | Set the `ctrl_enable` flag to true. May benefit from Yaw emulation |
| Moss & Moss 2 | Incompatible | Only supports motion controls |
| Omega Agent | Compatible | Set the `ctrl_enable` flag to true |
| Poly Runner VR | Incompatible | TBD Needs Yaw emulation  |
| Project CARS | Compatible | Set the `ctrl_enable` flag to true |
| Psychonauts in the Rhombus of Ruin | Incompatible | TBD Needs Yaw emulation  |
| Rez Infinite | Compatible | May want to tweak in-game settings (3D Depth to max) |
| Sayonara Umihara Kawase | Compatible | Recommend Diorama mode in-game |
| Senza Peso | Compatible | Set the `ctrl_enable` flag to true. May benefit from Yaw emulation |
| Sky Squadron | Incompatible | Only supports motion controls |
| Skyrim VR | Compatible | Set the `ctrl_enable` flag to true. May benefit from Yaw emulation |
| Star Wars Squadrons | Compatible | May need to tweak some in-game settings such as audio output |
| Subnautica | Compatible | Set the `ctrl_enable` flag to true |
| SwingStar VR | Incompatible | TBD Needs Yaw emulation  |
| Theseus | Compatible | Set the `ctrl_enable` flag to true. May benefit from Yaw emulation |
| Thumper | Compatible |  |
| Tokyo Chronos | Incompatible | Only supports motion controls |
| Ultrawings | Incompatible | Blackscreen on startup |
| Wacky Wings | Compatible | Set the `ctrl_enable` flag to true. May benefit from Yaw emulation |
| Windlands | Compatible | Set the `ctrl_enable` flag to true. Disable all the VR "comfort" settings in-game |
| Windlands 2 | Incompatible | Only supports motion controls |
| Zone of the Enders 2 | Compatible | Disable all VR "comfort" settings in-game |

### These games on Steam may work, but it's hard to say definitively if they aren't motion-control only or require HMD pitch/yaw emulation or have other issues. 
- [VR Only Games](https://steamdb.info/instantsearch/?refinementList%5BhardwareCategories%5D%5B0%5D=VR%20Only&refinementList%5BhardwareCategories%5D%5B1%5D=Full%20Controller%20Support)
- [VR Supported Games](https://steamdb.info/instantsearch/?refinementList%5BhardwareCategories%5D%5B0%5D=Full%20Controller%20Support&refinementList%5BhardwareCategories%5D%5B1%5D=VR%20Supported)