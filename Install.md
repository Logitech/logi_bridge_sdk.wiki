#### Instructions

1. clone or download the full content from this Github repository.
2. Save the full zip package.
3. extract it to a folder of your choice.
4. Once extracted, open the main folder.
5. double click on `LogitechG_Bridge.exe` to launch it. 

#### Application lifecycle
* The core SW functionality will run as a headless service and the main UI (electron) is connecting to this service via Websocket calls. Once minimized the application will be available in the notification (tray) area. It can be restored from there. Quitting the app (top red cross in the UI) will turn off the service as well.

* Note also that if your app wants to use the SDK function calls,the main application (`LogitechG_Bridge.exe`) needs to be running.

* You can keep multiple instances/versions of the SW in different folders, but you can run only one at a time.

#### Uninstall
There is not additional file that is installed anywhere else. The application is all self-contained in the unzipped folder. Delete the folder to uninstall the SW. 

