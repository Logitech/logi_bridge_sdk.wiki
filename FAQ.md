
### Do I need to install anything?
* Yes, you can download the latest version of **BRIDGE software** [here](https://github.com/Logitech/logi_bridge_sdk/tree/master/installer). Decompress the zip file to any folder of your choice and run `LogitechG_Bridge.exe` in the main folder. To uninstall the software, simply delete the folder, as all software components are gathered here.
* We also recommend to install **Logitech Gaming Software** from [our website](http://support.logitech.com/en_us/software/lgs). This will allow you to enable some advanced features.
<br/><br/>
### Will it take me long to get BRIDGE running?
No, it should be very straightforward to get set up. On first opening, BRIDGE prompts you to enter our virtual reality Setup, which walks you through the steps of getting set up for your specific environment and conditions. As with any new keyboard, BRIDGE may feel a little strange at first, but give it a little time and you’ll be typing naturally before you know it.
<br/><br/>
### Does BRIDGE work with any other keyboards?
For now, just the Logitech [G810 Orion Spectrum](http://gaming.logitech.com/en-us/product/g810-orion-spectrum-rgb-gaming-keyboard) is supported by this SDK.
<br/><br/>
### Can I get more skins or create my own skin for the app I’m developing? 
As we’re still in development, we’ve just included a few sample keyboard skins, but we are working towards opening the keyboard creation process to everyone. Feel free to get in touch with us with any idea/request on this topic - we’re excited about the potential to contextually augment your keyboard and would love to hear your ideas.  
<br/><br/>
### What are the different hand visualization modes in BRIDGE?
* **Seethrough** mode is a tracked window to reality, where you can see your real keyboard and hands with no post-processing. It’s only intended as a reference mode.
* **Hands segmentation** mode is a segmentation of the hands as captured by the HTC Vive camera. The segmented hand image is overlaid on top of a tracked readable virtual model of the keyboard, and the combination of these is overlaid on any VR app. 
* **Alternative Segmentation** mode is an experimental mode intended to provide better support for users in conditions where the default segmentation is not working. This mode uses the difference of the color between the keyboard and your hands (i.e. a “hue” based segmentation) as opposed as the brightness-based used in the Hands segmentation.  This may make a difference in situations where the lighting is not uniform and there’s a low contrast between the hand skin tone and the keyboard. We are working hard to improve this experience so that it works for everyone across all environmental conditions - it’s our top priority.
<br/><br/>
### How do I swap to a different HTC Vive tracker?
Yes, you can select a new tracker at any time. First, pair your tracker with SteamVR so it’s visible on the Pair Vive Tracker tab of the Bridge app. Next, click on `Pair New +` on the app, and select the desired tracker from the list. The currently actively paired tracker is highlighted in blue. 
<br/><br/>
### Can I hide the virtual keyboard?
Yes. As the keyboard is visible within any app that uses SteamVR you may wish to hide the keyboard for certain experiences. There’s a toggle switch labelled `Enable Keyboard`, on the Settings tab of the Bridge desktop app, that allows you to turn the keyboard on/off at any time.
<br/><br/>
### Can I hide the image of my hands, and just see the keyboard in VR?
Yes. We find a lot of touch-typists are curious to try this mode, although our research findings suggest the importance of visible hands for even the most proficient touch-typist. There’s a toggle switch, on the Settings tab of the Bridge desktop app, that allows you to turn Hands on/off.
<br/><br/>
### Will BRIDGE work if I change the RGB lighting settings on my Logitech G keyboard?
For Bridge, we recommend that you TURN OFF the lighting on your keyboard by pressing the `☼ key` at the top right of your keyboard.  If you already have Logitech Gaming Software installed, our software has the ability to control the lighting of the keyboard automatically where needed.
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
Please head to the HTC Vive [website](https://www.vive.com) or contact HTC [support](https://www.vive.com/us/support/) for more information.

