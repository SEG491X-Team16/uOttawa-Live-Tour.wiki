# How to Add Localization to Strings Through Unity Localization Package

These instructions are specific to our project which already has the Localization package set up.

1. Select the `Text(TMP)` object in the Hierarchy.\
![Image of Step 1](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/localize_step1.png)

2. In the Inspector, click Add Component and add a Localize String Event.\
![Image of Step 2](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/localize_step2.png)

3. Click on the plus in the Update String list to add a new callback. Drag the `Text(TMP)` object over into the Gameobject slot and set the callback function to be `TextMeshProUGUI.text`.\
![Image of Step 3](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/localize_step3.png)

4. Now we need to create the text and translations. Go to Window > Asset Management > Localization Tables to open up the translation tables.\
![Image of Step 4](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/localize_step4.png)

5. Click on Add New Entry in the the Key column to create a new translation. Fill in the key and values for each of the translations. (Hint: there's no save button, it saves automatically.)\
![Image of Step 5](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/localize_step5.png)

6. Go back to the Inspector and select the correct key for the translation in the String Reference object.\
![Image of Step 6](https://github.com/SEG491X-Team16/uOttawa-Live-Tour/wiki/images/localize_step6.png)

## Notes:

* We can have multiple different localization tables if we want to divide things up. Tables will load independently as they are needed. SO if we end up with a ton of translations that don't always need to be loaded we can break them up

* Unity sets the language based on the default language detected on the device. It is set up to use English as the default language if the phone's language is set to something other than English or French.