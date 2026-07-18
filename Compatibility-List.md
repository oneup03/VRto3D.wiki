### Here is a list of mods/games that have been tested and their current status with VRto3D.
- For VRto3D support, join the <a href="https://discord.gg/tXHYhNK" target="_blank" rel="noopener noreferrer">3DVision discord</a> and ask on the vrto3d channel there
- To find VR mods, join the <a href="https://flat2vr.com" target="_blank" rel="noopener noreferrer">Flat2VR Discord</a> and use the `mod-access` and individual `mod-join` channels to add yourself to individual VR mod channels


### Compatible Mods
- Each mod's guide/setup instructions may also include settings for individual games
- The status is categorized from Compatible > Playable > Incompatible.
    - Compatible mods play just like native 3D games
    - Playable mods have some issues, likely with the game camera or controls
    - Incompatible mods just don't work for one reason or another


| Mods                  | Status    | Notes                                                                                 |
|-----------------------|-----------|---------------------------------------------------------------------------------------|
| HelixVision DX9 | Compatible | Follow the [setup instructions](https://oneup03.github.io/VRto3D/wiki/HelixVision,-Katanga,-and-DX9) to get DX9 HelixMod games working on Nvidia GPUs |
| <a href="https://www.patreon.com/NoMoreFlat" target="_blank" rel="noopener noreferrer">NoMoreFlat</a> | Compatible | Follow the [guide](https://oneup03.github.io/VRto3D/wiki/NoMoreFlat) for individual games |
| <a href="https://patreon.com/realvr" target="_blank" rel="noopener noreferrer">REALVR</a> | Compatible | `v14.1.0` and newer. Requires more in-depth configuration [See Guide](https://oneup03.github.io/VRto3D/wiki/Luke-Ross-RealVR-Mods) |
| REFramework <a href="https://github.com/praydog/REFramework/releases" target="_blank" rel="noopener noreferrer">Release</a> <a href="https://github.com/praydog/REFramework-nightly/releases" target="_blank" rel="noopener noreferrer">Nightly</a> <a href="https://github.com/praydog/REFramework/actions/runs/11318179052" target="_blank" rel="noopener noreferrer">pd_upscaler</a> | Compatible | Follow the [guide](https://oneup03.github.io/VRto3D/wiki/REFramework) for individual games |
| UEVR <a href="https://github.com/praydog/UEVR/releases" target="_blank" rel="noopener noreferrer">Release</a> <a href="https://github.com/praydog/UEVR-nightly/releases" target="_blank" rel="noopener noreferrer">Nightly</a> | Compatible | Follow the [general guide](https://oneup03.github.io/VRto3D/wiki/UEVR) to get games working |
| <a href="https://raicuparta.com/rai-pal" target="_blank" rel="noopener noreferrer">UUVR</a> | Playable | Unity injector is currently early in development and is not compatible with many games. There are currently weird issues with UI size and position in games that do work. Check out the <a href="https://discord.com/channels/747967102895390741/1263394639524921414" target="_blank" rel="noopener noreferrer">Flat2VR Discord</a> for more support |
| <a href="https://www.vorpx.com/" target="_blank" rel="noopener noreferrer">vorpX</a> | Compatible | Follow the [setup instructions](https://oneup03.github.io/VRto3D/wiki/VorpX) |


### Compatible Games
- The Game list is now tracked on <a href="https://airtable.com/appByPZJsOQSVGDID/shrAfMuGs1IOIEpRT?gtyDn=b%3AWzAsWyI3T05lYiIsNixbInNlbEJNS1VkQkVVV0tnNE9yIl0sImdGWUgwIl1d&uMgeK" target="_blank" rel="noopener noreferrer">3DJ's Database</a>
- The `Output` column indicates which 3D Display types should be compatible
- The `Rating` column indicates how well the game works
    - `3D Vision Ready` plays just like a native 3D game
    - `Excellent` may have a few slight issues
    - `Not Recommended` does not work with VRto3D due to one issue or another
- The `Notes` column includes settings required for VRto3D, the game, and VR mods
- The `Fix` column has a link either to the VRto3D README or to specific wiki/blog posts to get a game working

#### Notes
- Depending on the game, you may get improved performance with `GPU Scheduling` ON or OFF - you may have to experiment <a href="https://www.howtogeek.com/756935/how-to-enable-hardware-accelerated-gpu-scheduling-in-windows-11/" target="_blank" rel="noopener noreferrer">changing it</a>
- If the Notes column doesn't mention a particular value for pitch/yaw settings, assume you should have it set to the default `false` values
- Instructions for saving a profile are covered in the README under User Presets and Profile Creation Steps [here](https://oneup03.github.io/VRto3D#profile-creation-via-osd)
- Use <a href="https://airtable.com/shrE9MBnBLfpiefLh" target="_blank" rel="noopener noreferrer">this form</a> to submit your own testing results with VRto3D
- 3DJ's <a href="https://www.mtbs3d.com/phpbb/viewtopic.php?t=25201" target="_blank" rel="noopener noreferrer">Database Instructions</a>


### SteamDb Filter
- These untested games on Steam may work, but it's hard to say definitively if they aren't motion-control only or require HMD pitch/yaw emulation or have other issues. 
- <a href="https://steamdb.info/instantsearch/?refinementList%5BhardwareCategories%5D%5B0%5D=VR%20Only&refinementList%5BhardwareCategories%5D%5B1%5D=Full%20Controller%20Support" target="_blank" rel="noopener noreferrer">VR Only Games</a>
- <a href="https://steamdb.info/instantsearch/?refinementList%5BhardwareCategories%5D%5B0%5D=Full%20Controller%20Support&refinementList%5BhardwareCategories%5D%5B1%5D=VR%20Supported" target="_blank" rel="noopener noreferrer">VR Supported Games</a>