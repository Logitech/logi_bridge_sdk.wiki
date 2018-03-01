### Introduction
---
The Bridge SDK (starting from version 1.x.x) allows to be accessed via API calls to a developer DLL (for C++ projects). By using the developer DLL your application will act as a client and the Bridge runtime will act as a server. The API allows a various set of configurations and settings. 

<br/>

### list of functions
---
Here is an overview of the different functionalities which are exposed in API v1.2.X:

    Init
    Shutdown

Keyboard layer functions:

    GetKeyboardStatus
    SetKeyboardVisibility
    GetSupportedKeyboards
    SetSkin
    SetAllKeysLEDColor (* new in 1.2.X)
    SetKeyLEDColor (* new in 1.2.X)

Hands layer functions:

    GetHandsStatus
    SetHandsVisibility
    SetHandsRepresentationMode
    SetHandsSegmentationThreshold
    SetHandsOpacity
    SetHandsColor
    AutoAlignFor (* new in 1.2.X)



<br/>

### Foreword on API usage
---
#### Background architecture

The SDK is still under development and in the coming releases we will expose a notification mechanism allowing your application to know when some setting has been changed as well as letting the other clients know about changes happening from your app. For now polling the keyboard and hands status has to be done manually by your application. In other terms we encourage you to update (via GetHandsStatus and GetKeyboardStatus) your internal state variables before issuing any API call. 

#### Return Values
The interface is based on C++ enums which represent server responses (i.e. error codes) and predefined variables like the different hands representation modes that are available. Each API call will use its own enum, so for example: 
<br/>

if the `SetHandsColor` call returns: `ESetHandsColorErrorCode::INVALID_INPUT` <br/>
it will have a different meaning than if `SetHandsRepresentationMode` returns: `ESetHandsRepresentationModeErrorCode::INVALID_INPUT` <br/>
You can find all the enums in the `“BridgeEnums.h”` header file.

#### Error codes
There are some error codes which always mean the same thing and for the sake of readability, we will list them here and only detail the exceptions in the remainder of this document.

* `SUCCESS`: The operation ended as expected  
* `INIT_REQUIRED`: You need to call the “Init” function first.  
* `NO_CONNECTION`: We could not connect to the Bridge runtime. Try restarting the Bridge application.  
* `FAILURE`: The message sent by the developer DLL was not containing the right kind of information and was rejected by the server. This should never happen so please let us know.  
* `INVALID_SERVER_RESPONSE`: There was an internal error on the server side. This should never happen so please let us know. You should not assume the operation to have terminated successfully.

<br/>

### API functions description
---
## Init

Function prototype: `EInitErrorCode Init(string clientName)`


Description: To be called (MANDATORY) to start a session and will initialize the communication channel with the Bridge runtime. This call is mandatory if the app wants to interact with the runtime for subsequents calls.

It asks for a string parameter 'clientName' which is the name of the client (ie your app) asking to init the BridgeSDK. Note that in 'clientName' all spacing characters will be stripped. This will be used to sync/separate requests coming to BridgeSDK from different clients.

Returns one of the following EInitErrorCode values:

* `SUCCESS`
* `FAILURE`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`
* `ALREADY_CONNECTED`



## Shutdown
Function prototype: `EShutdownErrorCode Shutdown(void)`

Description: to be called to end an API session. This will not stop the Bridge runtime, but only unregister your application. If you want to connect to the runtime again after having called Shutdown, you will have to call Init again.

Returns one of the following EShutdownErrorCode values:

* `SUCCESS`
* `FAILURE`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`


## Get Keyboard Status
Function prototype: `EGetKeyboardStatusErrorCode GetKeyboardStatus (KeyboardStatus* ks)`

Description: In case of success, populate fields in the KeyboardStatus struct which you provided as an argument with the following fields:

    struct KeyboardStatus
    {
      isVisible  (bool);
      pairedTrackerID (string);
      struct KeyboardStatus
      {	
        bool isVisible = false;	
        string pairedTrackerID = "";
      };
    };

Returns one of the following `EGetKeyboardStatusErrorCode` values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`
* `INVALID_INPUT` You did not provide a valid pointer to a KeyboardStatus struct (applies to C++ interface).
* `FAILURE`


## Set Keyboard Visibility
Function prototype: `ESetKeyboardVisibilityErrorCode SetKeyboardVisibility(bool visible)`

Description: Enables or disables the keyboard in the VR environment.

Returns one of the following ESetKeyboardVisibilityErrorCode values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`
* `FAILURE`


## Get Supported Keyboards
Function prototype: `EGetSupportedKeyboardsErrorCode GetSupportedKeyboards(SupportedKeyboards* sk)`

Description: Returns a struct that contains list of currently supported keyboards and a list of their respectively available skins’ names.

    struct Skin
    {	
      string name;
    };

    struct Keyboard
    {	
      string name;
      vector<Skin> skins;
    };

    struct SupportedKeyboards
    {	
      vector<Keyboard> keyboards;
    };

Returns one of the following `EGetSupportedKeyboardsErrorCode` values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`
* `FAILURE`

## Set Skin
Function prototype: `ESetSkinErrorCode SetSkin(string  skinName)`

Description: Tries to set the keyboard skin given the name you provided.
The list of available skins with their identifier (i.e. unique skin name) is available in section 5.5 of the user manual.
Returns one of the following `ESetSkinErrorCode` values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`
* `INVALID_INPUT` The name you provided did not correspond to any available skins.
* `FAILURE`

## Set All Keys LED Color
Function prototype: `ESetAllKeysLEDColorErrorCode SetAllKeysLEDColor(int r, int g, int b, int a)`

Description: This allows to set a specific color for all the keys, like if the key would have a RGB LED below the key (like the real G810). The color specified as parameter (r, g, b) will be mixed with the alpha parameter (a) and added on the emissive texture of the keyboard model (which can be from any other color, usually black or white).

parameters: 
* r, g, b = the color components in (0 - 100) range (percentage).
* a = alpha value of the requested color in (0 - 100) range (percentage)

example: 
* 100,  0,   0, 100  = will generate a full red color on the specified key(s)
*   0,  0, 100,  50  = will generate a blue color with 50% opacity on the specified key(s)

Returns one of the following codes:
* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`
* `INVALID_INPUT` you provided an invalid parameter for the color.
* `FAILURE`

## Set Key LED Color
Function prototype: `ESetKeyLEDColorErrorCode SetKeyLEDColor(int keycode, int r, int g, int b, int a)`

Description: This allows to set a specific color for a specific key, like if the key would have a RGB LED below the key (like the real G810). The color specified as parameter (r, g, b) will be mixed with the alpha parameter (a) and added on the emissive texture of the keyboard model (which can be from any other color, usually black or white).

parameters: 
* r, g, b = the color components in (0 - 100) range (percentage).
* a = alpha value of the requested color in (0 - 100) range (percentage)

example: 
* 100,  0,   0, 100  = will generate a full red color on the specified key(s)
*   0,  0, 100,  50  = will generate a blue color with 50% opacity on the specified key(s) 

Returns one of the following codes:
* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`
* `INVALID_INPUT` you provided an invalid parameter for the color or the keycode.
* `FAILURE`


## Get Hands Status
Function prototype: `EGetHandsStatusErrorCode GetHandsStatus (HandsStatus* hs)`

Description: In case of success, populate fields in the HandsStatus struct which you provided as an argument with the following fields:

    struct SupportedKeyboards
    {
      bool isVisible;
      EHandsRepresentationModehandsMode;
      int colorR;    //within the [0-255] range
      int colorG; 
      int colorB; 
      float opacityLevel; //within the [0-1] range
      float segmentationThreshold; //within the [0-1] range
      int handTintOffset; //within the [-90, 90] range, this field should only be read when the handsMode variable is set to ALTERNATIVE_SEGMENTATION).
    };
    

Returns one of the following `EGetHandsStatusErrorCode` values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`
* `INVALID_INPUT: You did not provide a valid pointer to a HandsStatus struct (applies to C++ interface).`
* `FAILURE`


## Set Hands Visibility
Function prototype: `ESetHandsVisibilityErrorCode SetHandsVisibility(bool visible)`

Description: Enables or disables the hands overlay in the VR environment.

Returns one of the following `ESetHandsVisibilityErrorCode` values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`
* `FAILURE`


## Set Hands Representation Mode
Function prototype: `ESetHandsRepresentationModeErrorCode SetHandsRepresentationMode(EHandsRepresentationMode mode)`

Description: sets a predefined visibility mode for the hands from the EHandsRepresentationMode enum:
* `SEETHRU` full see through, no hand segmentation
* `HANDS_SEGMENTATION` shaded (i.e. tinted) view of segmented hands
* `ALTERNATIVE_SEGMENTATION` Perform a segmentation of the hands using another method (experimental).

Returns one of the following `ESetHandsRepresentationModeErrorCode` values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_INPUT` Would happen if the hands representation mode you passed as a parameter is not supported.
* `INVALID_SERVER_RESPONSE`
* `FAILURE`


## Set Hands Segmentation Threshold
Function prototype: `ESetHandsSegmentationThresholdErrorCode SetHandsSegmentationThreshold(EHandsRepresentationMode mode, float segmentationThreshold)`

Description: Set the value of the threshold we use segmenting the hands for the specified visualization mode. It refers to the “hands visibility” slider in our GUI, but the scale is inverted. The larger the segmentation threshold, the less visible the hands.
Note that not all modes will make use of this parameter (e.g. passthru).

Parameters:
* `mode`: `SEETHRU` or `HANDS_SEGMENTATION`  or `ALTERNATIVE_SEGMENTATION` (see above)
* `segmentationThreshold`: Goes from 0.0 (lets everything pass through) to 1.0 (most aggressive segmentation)

Returns one of the following `ESetHandsSegmentationThresholdErrorCode` values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_INPUT:` Would happen if the hands representation mode you passed as a parameter is not supported or if the threshold is not within the [0-1] range.
* `INVALID_SERVER_RESPONSE`
* `FAILURE`



## Set Hands Opacity
Function prototype: E`SetHandsOpacityErrorCode SetHandsOpacity(EHandsRepresentationMode mode, float opacityLevel)`

Description: Set the opacity level of the hands for the specified visualization mode. It refers to the “hands transparency” slider in our GUI, but the scale is inverted. The larger the opacity level, the more opaque the hands.

Parameters:
* `mode`: (see description above)
* `opacityLevel`: Goes from 0.0 (0% opaque) to 1.0 (100% opaque)

Note that not all modes will make use of this parameter (e.g. passthru).

Returns one of the following `ESetHandsOpacityErrorCode` values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_INPUT: Would happen if the hands representation mode you passed as a parameter is not supported or if the opacity level is not within the [0-1] range.`
* `INVALID_SERVER_RESPONSE`
* `FAILURE`

## Set Hands Color
Function prototype: `ESetHandsColorErrorCode SetHandsColor(EHandsRepresentationMode mode, int R, int G, int B)`

Description: Set the color of the shading we apply to the hands for the specified visualization mode. Note that not all modes will make use of this parameter (e.g. passthru).

Returns one of the following `ESetHandsColorErrorCode` values:

* `SUCCESS`
* `INIT_REQUIRED`
* `NO_CONNECTION`
* `INVALID_INPUT` Would happen if the hands representation mode you passed as a parameter is not supported or if one of the color component is not within the [0-255] range.
* `INVALID_SERVER_RESPONSE`
* `FAILURE`


## Auto Align For
Function prototype: `EAutoAlignForErrorCode AutoAlignFor(unsigned short milliseconds)`

Description: Starts auto alignment sequence during a given amount of time.

param milliseconds: The number of milliseconds during which to align. Cannot be more than one minute (60'000 ms), server will respond with a bad parameter otherwise.

Returns one of the following EAutoAlignForErrorCode values:

* `SUCCESS` if the timer could be set
* `INIT_REQUIRED`
* `FAILURE`
* `NO_CONNECTION`
* `INVALID_SERVER_RESPONSE`