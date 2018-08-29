### My keyboard “swims” - what can I do?
When you move your head, the keyboard and hands may appear to swim or move in front of you in the virtual space. This is due to a delay between the acquisition of the pose of the keyboard from the tracker and the rendering of both layers (keyboard and hands) in an overlay. We realise it can be somewhat disconcerting for some people, but as the overlay technology does not allow to optimize that, the other solution would be to directly integrate the keyboard element into your app, would you be ready for that ?
<br/><br/>
### My hands are not aligned with the virtual keyboard.
When you position your hands on the keyboard, their (visual) position should match the real one: the keys on which your finger appear must be aligned to what your finger "feels". It is usually not required to fine-tune this alignement, but depending on the mount precision, it might be useful to do so. Use the WebUI, in the `Hands Visualisation` panel and select the  `passthrough` mode, then use the `Tracker-Keyboard Position` panel to adjust using first X then Y and eventually Z to have the real keyboard match the borders of the model. To test the settings toggle the `Hands Visualisation` mode to `luminance Segmentation` again.
<br/><br/>
### I'm getting a message about the Vive Camera needing to be enabled.
If you see this message, it is because the Bridge software was not able to acquire the Vive’s HMD camera feed, which can happen for a few reasons. Try the following solutions:
* The camera on your HTC Vive HMD may be disabled. Open SteamVR, and in the SteamVR desktop app menu, click on `Settings > Camera > Enable Camera`. Once the camera is enabled, we should be able to pick it up.
* Sometimes, the HTC Vive camera is enabled but not available. If this happens, restarting Steam VR or disconnecting/reconnecting the Vive HMD camera usually works for us, but check on SteamVR Troubleshooting for other, more up-to-date solutions. 
* As a last resort, you can also close Bridge SW (`System Tray > Right Click > Quit`) and restart. 
This is what you will see if HMD camera is enabled but not available.
<br/><br/>
### How can I associate my HTC Vive Tracker to track my keyboard?
First your Vive Tracker must be paired with your HTC Vive system, using the SteamVR interface (`SteamVR beta Menu > Devices > Pair Controller`). Next, launch the Logitech_Bridge.exe application and shake the desired tracker for 5s. If you look inside your HMD the keyboard model should now follow that tracker's movement.
<br/><br/>
### My tracker is not appearing on the list.
If you don’t see your tracker on the list, make sure it is already paired with SteamVR (`SteamVR beta Menu > Devices > Pair Controller`). Next, check that it is switched on and the LED is lit GREEN (not blue). If these are the case, and your tracker is still not appearing on the list, please contact us at supportsdk@logitech.com.
<br/><br/>
### I'm not seeing a keyboard in VR.
* Check that the Bridge SW `Logitech_Bridge.exe` is running.
* Check that the Keyboard Visibility Toggle (labelled `Show Keyboard`) in the WebUI is set to `On`.
* If you still cannot see a keyboard, or are seeing an object that doesn’t look like a keyboard, please contact us at supportsdk@logitech.com.
<br/><br/>
### I don't see my hands / I’m not getting a clear image of my hands.
At this proof-of-concept stage, there are two big factors that we are aware of which can affect the clarity of image: the lighting conditions and the contrast between the keyboard and the hands. From our research, when used in ideal lighting conditions, there should always be a clear virtual hand image, but in non-ideal lighting conditions, a low contrast between keyboard color and hand skin tone can result in a poor experience. Try to play with the sliders at disposal in the Hands Visualisation section of the WebUI, especially the `Hands visibility` and the `Noise reduction` ones, try first to bring them both to the **left (lower values)**, then adjust until you're comfortable.


