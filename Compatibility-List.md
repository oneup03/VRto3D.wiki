### Here is a list of mods/games that have been tested and their current status with VRto3D.
- For VRto3D support, join the [3DVision discord](https://discord.gg/tXHYhNK) and ask on the vrto3d channel there
- To find VR mods, join the [Flat2VR Discord](https://flat2vr.com) and use the `mod-access` and individual `mod-join` channels to add yourself to individual VR mod channels


### Compatible Mods
- Each mod's guide/setup instructions may also include settings for individual games
- The status is categorized from Compatible > Playable > Incompatible.
    - Compatible mods play just like native 3D games
    - Playable mods have some issues, likely with the game camera or controls
    - Incompatible mods just don't work for one reason or another


| Mods                  | Status    | Notes                                                                                 |
|-----------------------|-----------|---------------------------------------------------------------------------------------|
| HelixVision DX9 | Compatible | Follow the [setup instructions](https://github.com/oneup03/VRto3D/wiki/HelixVision,-Katanga,-and-DX9) to get DX9 HelixMod games working on Nvidia GPUs |
| [REALVR](https://patreon.com/realvr) | Compatible | `v14.1.0` and newer. Requires more in-depth configuration [See Guide](https://github.com/oneup03/VRto3D/wiki/Luke-Ross-RealVR-Mods) |
| REFramework [Release](https://github.com/praydog/REFramework/releases) [Nightly](https://github.com/praydog/REFramework-nightly/releases) [pd_upscaler](https://github.com/praydog/REFramework/actions/runs/11318179052) | Compatible | Follow the [guide](https://github.com/oneup03/VRto3D/wiki/REFramework) for individual games |
| UEVR [Release](https://github.com/praydog/UEVR/releases) [Nightly](https://github.com/praydog/UEVR-nightly/releases) | Compatible | Follow the [general guide](https://github.com/oneup03/VRto3D/wiki/UEVR) to get games working |
| [UUVR](https://raicuparta.com/rai-pal) | Playable | Unity injector is currently early in development and is not compatible with many games. There are currently weird issues with UI size and position in games that do work. Check out the [Flat2VR Discord](https://discord.com/channels/747967102895390741/1263394639524921414) for more support |
| [vorpX](https://www.vorpx.com/) | Compatible | Follow the [setup instructions](https://github.com/oneup03/VRto3D/wiki/VorpX) |


### Compatible Games
- The Game list is now tracked on [3DJ's Database](https://airtable.com/appByPZJsOQSVGDID/shr5lpzqsSKUyW0nf)
- The `Output` column indicates which 3D Display types should be compatible
- The `Rating` column indicates how well the game works
    - `3D Vision Ready` plays just like a native 3D game
    - `Excellent` may have a few slight issues
    - `Not Recommended` does not work with VRto3D due to one issue or another
- The `Notes` column includes settings required for VRto3D, the game, and VR mods
- The `Fix` column has a link either to the VRto3D README or to specific wiki/blog posts to get a game working

#### Notes
- Depending on the game, you may get improved performance with `GPU Scheduling` ON or OFF - you may have to experiment [changing it](https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/)
- If the Notes column doesn't mention a particular value for pitch/yaw settings, assume you should have it set to the default `false` values
- Instructions for saving a profile are covered in the README under User Presets and Profile Creation Steps [here](https://github.com/oneup03/VRto3D#user-presets)
- Use [this form](https://airtable.com/shrE9MBnBLfpiefLh) to submit your own testing results with VRto3D
- 3DJ's [Database Instructions](https://www.mtbs3d.com/phpbb/viewtopic.php?t=25201)


### SteamDb Filter
- These untested games on Steam may work, but it's hard to say definitively if they aren't motion-control only or require HMD pitch/yaw emulation or have other issues. 
- [VR Only Games](https://steamdb.info/instantsearch/?refinementList%5BhardwareCategories%5D%5B0%5D=VR%20Only&refinementList%5BhardwareCategories%5D%5B1%5D=Full%20Controller%20Support)
- [VR Supported Games](https://steamdb.info/instantsearch/?refinementList%5BhardwareCategories%5D%5B0%5D=Full%20Controller%20Support&refinementList%5BhardwareCategories%5D%5B1%5D=VR%20Supported)