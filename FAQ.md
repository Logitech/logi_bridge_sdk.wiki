
### Do I need to install anything?
* Yes, you can download the latest version of **BRIDGE software** [here](https://github.com/Logitech/logi_bridge_sdk/tree/master/installer). Decompress the zip file to any folder of your choice and run `LogitechG_Bridge.exe` in the main folder. To uninstall the software, simply delete the folder, as all software components are gathered here.
* We also recommend to install **Logitech Gaming Software** from [our website](http://support.logitech.com/en_us/software/lgs). This will allow you to enable some advanced features.
<br/><br/>
### Does this work with any other keyboards?
For now, just the Logitech G810 Orion Spectrum is supported by this SDK.
<br/><br/>
### Can I get more skins or create my own skin for the virtual experience I’m developing? 
 As we’re still in development, we’ve included a few sample keyboard skins, but we are working towards opening the keyboard creation process to everyone. Feel free to get back to us with any idea/request on this topic, we would love to hear your ideas.  
<br/><br/>
### What is the difference between Seethrough mode and Hands mode?
* **Seethrough** mode is a tracked window to reality, where you can see your real keyboard and hands with no post-processing. It’s only intended as a reference mode.
* **Hands segmentation** mode is a segmentation of the hands as captured by the HTC Vive camera. The segmented hand image is overlaid on top of a tracked readable virtual model of the keyboard, and the combination of these is overlaid on any VR app. 
* **Alternative Segmentation** mode is an experimental mode intended to provide better support for users in conditions where the default segmentation is not working. This mode uses the difference of the color between the keyboard and your hands (i.e. a “hue” based segmentation) as opposed as the brightness-based used in the Hands segmentation, and can make a difference in situations where the lighting is not uniform and there is not a high contrast between the hands skin tone and the keyboard. We are working hard to improve this experience so that it works for everyone in all environmental conditions. 
<br/><br/>
### How do I swap to a different tracker?
You can select a new tracker at any time. First, pair your tracker with SteamVR so it’s visible on the Pair Vive Tracker tab of the Bridge app. Next, click on `Pair New +` on the app, and select the desired tracker from the list. The currently actively paired tracker is highlighted in blue. 
<br/><br/>
### How do I hide the virtual keyboard?
There’s a toggle switch labelled `Enable Keyboard`, on the Settings tab of the Bridge desktop app, that allows you to turn the keyboard on/off.
<br/><br/>
### Can I hide the image of my hands, and just see the keyboard in VR?
Yes. There’s a toggle switch, on the Settings tab of the Bridge desktop app, that allows you to turn Hands on/off. 
<br/><br/>
### Will this work if I change the RGB lighting settings on my Logitech G keyboard?
We recommend that you TURN OFF the lighting on your Logitech G keyboard by pressing the `☼ key` at the top right of your keyboard. If needed, our software has the ability to control the lighting of the keyboard automatically (requirement: have Logitech Gaming Software installed, see install instructions).
<br/><br/>
### How can I re-run the Bridge Setup?
The guided VR setup can be re-run at any time via the `Configure Bridge in VR` button in the bottom of the `Settings` tab of the Bridge desktop app.
<br/><br/>
### I have a great idea for a feature or something I'm working on, that I want to share…
Great! Please contact us at [supportsdk@logitech.com](supportsdk@logitech.com) or post on the forum - we would love to hear your feedback!
<br/><br/>
### Can I integrate this within the SteamVR app I'm developing?
That would be awesome! Take a look at the available API (https://github.com/Logitech/logi_bridge_sdk/wiki/API ). If what you need is not yet available,  please contact us at supportsdk@logitech.com to discuss.
<br/><br/>
### I have a question related to the HTC Vive tracker.
Please contact HTC support or head to the HTC Vive website for more information.
