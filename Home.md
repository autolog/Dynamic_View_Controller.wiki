# Overview

The Dynamic View Controller is a generalised plugin for version 7+ (7.1.1+ preferred) of the [Indigo Home Automation system][1]. It facilitates the displaying of images in a control page with actions to page backwards and forwards by number, time and date.

The Dynamic View Controller can traverse any folder structure but has specific processing to support the [Foscam HD Controller plugin][2] (for which it was primarily designed).

The Dynamic View controller enables you to scan back and forth over a range of image files (includes image files in sub-folders). It maintains the current position even when the underlying folders are updated. There are actions to page forward and back: a File at at a time; Half hour at a time and a Day at a time. You can specify the number of files, half-hours and days to page - the input fields are there on actions. The half hour and day paging will first always go to the earliest image in the current half hour or day before moving further backwards or forwards. Missing days or half-hours are ignored i.e when no images have been captured in any particular half-hour or in a day. This allows you to define multiple buttons to do specific paging actions on a Control Page.

It is **strongly recommended** to read the [Wiki Documentation][3] to familiarise yourself with the how the plugin works.

## Installation
### Prerequisites
None.

### Installation
Download and install the plugin as normal for Indigo plugins.

### Plugin Configuration

When the plugin starts for the first time, the Configuration dialogue will be displayed. This dialogue is also available via the main Indigo menu *Plugins > Dynamic View Controller > Configure...*.

![Configure Plugin](wiki_images/configure_plugin.png "Configure Plugin")

The plugin configuration dialogue has a number of options:

* **Update Check**

    Use Update Check to check for a new release of the Foscam HD Controller plugin on Github. Use plugin menu (see later) to update plugin.
    Check tick box to enable checks for updates and select frequency (daily or weekly).

* **Monitoring / debugging**

    These options are to support monitoring and debugging. All logging is now done to Indigo 7 standards and to a separate file that can be accessed by clicking on the Show Events Logs Folder button in the Indigo Event Log window. The log file is *plugin.log* in the *com.autologplugin.indigoplugin.foscamhdcontroller* folder. This folder also contains date stamped logs from the previous five days.
    Logging is not normally required but can be useful for fault finding and debugging.

### Plugin Menu

![Plugin Menu](wiki_images/plugin_menu.png "Plugin Menu")

The plugin menu, in addition to the standard items, has additional items for update checking:

* **Check for Plugin Update**

    Select this item to perform an immediate check for a plugin update

* **Update Plugin**

    Select this item to perform a plugin update. The update will only proceed if there is a newer version available.

* **Force Plugin**

    Select this item to force a plugin update. The update will effectively refresh the current version if there isn't a newer one available or update to a newer one if there is.

### Device Configuration

Each Dynamic View is defined as an indigo device via New... > Type: Dynamic View Controller > Dynamic View

![Configure Dynamic View Device](wiki_images/configure_device.png "Configure Dynamic View Device")

The configuration options are:

* **Processing Mode**

    Select either *Foscam HD* or *Modified File Date Order*

* **Broadcaster Plugin**

    This plugin will listen for broadcasts from the selected plugin. On receiving a broadcast with the selected message type (see next), the plugin will refresh the Dynamic View.
    If viewing Foscam HD images - select *Foscam HD Controller* from list. If another plugin supports Dynamic View broadcasting then you can select that one. 

* **Message Type**

    Specify the message type to listened for to refresh the dynamic view. The *Foscam HD Controller* broadcasts message type *updateDynamicView* (default)

* **Root Folder to Scan**

    Specify the full path to the root folder to be scanned for files e.g. /users/<YOUR NAME>/Documents/CAMERA/FI9826P_001122AABBCC
    This will typically be the camera folder setup under the root folder specified in the Foscam HD Controller camera device.

* **Sym Link To File**

    Specify the full path of a file symlink that will be created by the plugin. You will use this in a Control Page to display the currently selected file. An example Sym link definition is: */Users/<YOUR_USERID>/Documents/CAMERA/image-Camera-02.jpg*. Note that the plugin will create the Sym link, you just have to specify the file name and path. You will use this symlink as the file to display as refreshing image in your Control Page.

* **Default File**

    Specify the full path of an existing file that you want displayed when no file is available to display. The plugin will point the above symlinks to this file when there is no file available.

## Usage

### Overview 

When setting up a control page for browsing, I have found that the best way (so far) is to add a Refreshing Image URL and set its refresh rate to 24 hours. Then setup six buttons to page forwards and back with server actions: skip back, skip forward (for files), time skip back, time skip forward (for time i.e half-hours) and day skip back, day skip forward. For each of these buttons set up a client action to Replace with Control Page - the current control page (you might need to save and close and re-edit to get it in the control page list for the client action). This way you can page backwards and forwards very quickly through the images. Adding in various states e.g. selected number UI, will give you fields such as 'n' of 'n' e.g 27 of 89.

Note that when the Dynamic View Controller receives a broadcast from the Foscam HD controller, it will update the list of files so you will see the file count change. As mentioned previously, the Dynamic Viewer will remember where it was.

### Indigo UI Home Window Device Info

The relevant Device info listed in the Window is as follows:

* **State**

    ![Configure Dynamic View Device](wiki_images/dynamic_view_states.png "Dynamic View States")

    * **waiting...**

        The Dynamic View is waiting to be notified of an update to the images.

    * **... refreshing**

        The plugin has been notified that the images for the Dynamic View have been updated and is refreshing the Dynamic View.

* **Device Name**

    The name of the Dynamic View.

* **Address**

    Not used.

* **Notes**
    User defined.

* **Folder**

    User defined.

* **Model**

    'Dynamic View'

* **Protocol**

    Dynamic View Controller :)

* **Firmware**

    Not used.

### Built-In Indigo Controls

The device is implemented as an Indigo Custom Device and makes no use of built-in Indigo controls

### Actions

* **Initialise Dynamic State**

    This forces an initialisation of the Dynamic View. This is not normally required as it is done when the Dynamic View device is started.

* **Update Dynamic State**

    This will refresh and update the Dynamic View. If The plugin is receiving broadcasts (e.g. from the Foscam HD Controller to update the Dynamic View) then this action will not normally be used. 

* **Skip To Latest**

    This will point the *Sym Link To File* at the latest image. Note that the separate *Sym Link To Latest File* will always point to the latest file.

* **Day Skip Back**

    This will point the *Sym Link to File* at a file that is a number of days previous to the current file as specified by Number of Days To Skip Backward

* **Day Skip Forward**

    This will point the *Sym Link to File* at a file that is a number of days forward from the current file  as specified by Number of Days To Skip Forward

* **Time Skip Back**

    This will point the *Sym Link to File* at a file that is a number of half-hours previous to the current file as specified by Number of Half-Hours To Skip Backward 

* **Time Skip Forward**

    This will point the *Sym Link to File* at a file that is a number of half-hours forward from the current file as specified by Number of Half-Hours To Skip Forward 

 * **Skip Back**

    This will point the *Sym Link to File* at a file that is a number of files previous to the current file as specified by Number to Skip Backward 

* **Skip Forward**

    This will point the *Sym Link to File* at a file that is a number of files forward from the current file as specified by Number to Skip Backward 

### States

The plugin provides the following states:

*To Be Advised*

### Scripting

The LIFX plugin's ID is 'com.autologplugin.indigoplugin.dynamicviewcontroller'.

*Scripting example to follow*

[1]: https://www.indigodomo.com
[2]: http://forums.indigodomo.com/viewforum.php?f=205
[3]: https://github.com/autolog/Dynamic_View_Controller/wiki