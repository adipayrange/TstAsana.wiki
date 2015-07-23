# PayRange Android App

###  Prerequisites:###

debug.keystore:**
backup ~/.android/debug.keystore file
Copy <PayRange>/android/debug.keystore to ~/.android/debug.keystore
Otherwise you will need to generate keys for facebook and g+ SDKs and add them to their respective
	developer accounts

### Enable Developer Options on Android devices:
- On your phone, go to Settings, if you can't see Developer Options do these steps:
- System-->About phone
- Scroll down to the build number and tap it 7 times.  This enabled developer features.
- Go back to System settings and now you will see 'Developer Options'
- Check the box next to 'USB debugging', and return to home page
- Plug in your Android 4.3+ device via USB
- Windows found the Samsung Galaxy 5 USB drivers.  
- For Google Nexus 5 the drivers were installed in the Android SDK Manager step (#3) but they were not recognized in our test.  Investigating. 



====================================================================================================

## GitHub:
https://github.com/PayRange/Android

### Android Environment Setup:

- Clone the PayRange/Android folder from GitHub link
- The Android sdk can be downloaded from http://developer.android.com/sdk/index.html
- Windows-->Android SDK Manager, install any updates.  
	Requires:
	- Android SDK Tools 23.02 or newer
	- Android SDK 8, 10, 18, 19
	- Extras/Android Support Library 20
	- Extras/Google Play services for Froyo
	- Extras/Google Play services


### Importing The Project:
- Open Eclipse and select a workspace.
- File-->Import-->General-->Existing Projects into Workspace, click "Next"
- Browse for root directory and select the directory containing the PayRange repository <PayRangeRepo>/android/ 
- Click "Open"
- In the Projects Box, there should be 4 projects listed: FacebookSDK, google-play-services_lib, HotIce, PayRange
- Make sure all projects are checked and click "Finish"
- Once the projects are all imported, go to PackageExplorer in Eclipse and find the PayRange project.
- Right click on PayRange project and click on Properties
- In "Properties for PayRange" window:
	- click on Android item on the left
	- In the Library box towards the bottom make sure the following projects are properly added:
		- ../google_play_services/libproject/...
		- ../FacebookSDK
		- ../HotIce
		

### Building:
- In the default Eclipse install, the project will automatically build. 
- Select the PayRange project in Eclipse, and hit the Run button, select Android application.
- App should install and launch on the phone.


### Server configuration:
-In HotIce.java modify the static variable ENVIRONMENT to Debug, AdHoc, or Production.  
	Debug points to the staging server and AdHoc and Production points to the live/production server.