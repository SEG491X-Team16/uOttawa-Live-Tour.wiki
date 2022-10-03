It's rather simple to build the app on Android as it can be done directly from Unity, however, building for iOS requires the use of Xcode and a MacBook.

*NOTE:* Building for iOS requires a MacBook

1. Go to File > Build Settings. In the Platform box, select iOS as the platform then click the Switch Platform button on the bottom right of the Window. (This only needs to be done the first time.) It may need to install some libraries  for building iOS if they weren't selected for install when Unity was originally installed.

2. Still in the Build Settings now there should be 'Build' and 'Build And Run' buttons. Just clicking build will only build the project as and Xcode project, while clicking build and run will build the project and open Xcode. 

2a. Build

a. After clicking Build, Unity will ask for a folder to save it in. Create a folder in the same level as the main unity project and call it Xcode_builds.
 ![Image of Step 2a](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/build_ios_step2a.png)

b. If the project has been built more than once, Unity will ask if it should replace or append to the current folder. Select replace. 
![Image of Step 2b](https://raw.githubusercontent.com/wiki/SEG491X-Team16/uOttawa-Live-Tour/images/build_ios_step_2b.png)

c. Once the build is complete, navigate to the xcode_builds folder in the Finder. Open the .xcodeworkspace file and not the .xcodeproj file. Opening the .xocdeproj file will cause the build to fail. 

![Image of Step 2a-c](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/build_ios_step2a_c.png)

2b. Build and Run

a. After clicking Build and Run, Unity will ask for a folder to save it in. Create a folder in the same level as the main unity project and call it Xcode_builds. 
![Image of Step 2a](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/build_ios_step2a.png)

b. If the project has been built more than once, Unity will ask if it should replace or append to the current folder. Select replace. 
![Image of Step 2b](https://raw.githubusercontent.com/wiki/SEG491X-Team16/uOttawa-Live-Tour/images/build_ios_step_2b.png)

c. Unity may ask for permission to control Xcode. Click yes.

3. Once the project opens, select Unity-iPhone on the left-hand pane. Then select Signing & Capabilities. Then enable Automatically manage signing. ![Image of Step 3](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/build_ios_step3.png)

4. Select Team, then select Add an Account. Then you will need to sign in to your Apple ID. If you have already added you Apple ID, you can just select it from the drop down. (This will get rid of the error about not being signed.)

5. Now select Pods from the left-hand pane, then select ARCore-ARCoreResources from the inner left-hand pane. Go to Signing & Capabilities, enable automatically managing signing and select your Apple ID for the team again.

6. Now select Pods from the *inner* left-hand pane (Pods inside Pods, not the root Pods), then select Build Settings. Scroll down to Build Options and set Enable Bitcode to Yes. ![Image of Step 6](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/build_ios_step6.png)

7. Now from the inner left-hand pane again, select PromisesObjC, make sure its setting for Enable Bitcode is also set to yes. (These last two steps fix errors about not having bitcode for FLBPromises.) ![Image of Step 7](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/build_ios_step7.png)

8. Connect the iPhone to the MacBook and make sure it has Developer Mode enabled. (On the phone go to Settings > Privacy & Security and scroll down to Developer Mode. Select it and use the toggle button to enable it.) The phone should show up as the destination across the top.

9. Click the play button on the top to build the app.


