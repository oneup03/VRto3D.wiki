Asynchronous Reprojection causes high latency and makes games look like they are running in slow motion.

VRto3D forcible disables it for any game launched through it by default. (depends on the `async_enable` flag)
WibbleWobbleVR can toggle it by opening settings with `Shift + End`, clicking `VR Config`, and then unchecking `Async Reprojection`

Below is the manual way to disable it. It has to be done per-game - it's not global unfortunately.

- Open SteamVR Settings from the `SteamVR Status Window`

![image](https://github.com/user-attachments/assets/ab63cb53-8781-478a-9d56-32eef0297f72)

- Toggle `Advanced Settings` to `Show` in the bottom left corner
- Go to the `Video` tab and click `Per-App Video Settings`

![image](https://github.com/user-attachments/assets/065fe920-5698-4cec-af29-aacfd5ede860)

- Set `Use Legacy Reprojection Mode` to `On`

![image](https://github.com/user-attachments/assets/c8d68a80-7c88-469a-92fd-b55e10e11b9f)

- Close out of SteamVR Settings