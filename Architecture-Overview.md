# Purpose:

The purpose of this page is to explain the overall architecture of the app and provide more detail on sections that may require it. This document attempts to provide the background info necessary to understand the functions of the app and how it works.

# Summary/Introduction:

The uOttawa Live Tour App is made with Unity. As such its architecture differs from the standard architecture found in Android/iOS apps. The app is formed of scenes. There are scenes for: the main menu, settings menu, tour start directions, and the tour path. Other scenes provided in the code base are used for testing purposes. The scenes can be found [here](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki).

**TODO: update the links and add the photos**

The app starts on the main menu scene. Users can then either navigate to the settings scene or the tour start directions. The settings menu allows them to modify things like language and view GPS and Camera permissions. The tour start directions will help navigate users to the start of the tour. Once they are close enough to the start, the app automatically switches to the tour path scene. The tour path scene contains everything to do with the actual tour from start to end.

Switching between scenes is handled by the scene switcher script. 

Scripts which need to run but are not attached to any specific object in the scene (such as the scene switcher or GPS Singleton) are attached to an Empty in the scene with the same name as the script. All scripts in the repo have a short description at the top to explain their purpose and relation to other scripts and objects in the app.

# The Scenes:

## Main Menu

## Settings Menu

## Tour Start Directions:

## Tour Path Scene: