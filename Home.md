# Overview

The Dynamic View Controller is a generalised plugin for version 2022.1+ of the [Indigo Home Automation system][1]. It facilitates the displaying of images in a control page with actions to page backwards and forwards by image number, event, time (half-hour) and date.

The Dynamic View Controller can traverse any folder structure. It has specific processing to support the [Foscam HD Controller plugin][2] (for which it was originally primarily designed). 

The Dynamic View controller enables you to scan back and forth over a range of image files (includes image files in sub-folders). It maintains the current position even when the underlying folders are updated. There are actions to page forward and back: a File at at a time; event at a time, Half hour at a time and a Day at a time. You can specify the number of files, half-hours and days to page - the input fields are there on actions. The event, half hour and day paging will first always go to the earliest image in the current half hour or day before moving further backwards or forwards. Missing days or half-hours are ignored i.e when no images have been captured in any particular half-hour or in a day. This allows you to define multiple buttons to do specific paging actions on a Control Page.

It is **strongly recommended** to read this [Wiki Documentation][3] to familiarise yourself with the how the plugin works.

## Installation
### Prerequisites
Requires Indigo 2022.1+.

### Installation
Download and install the plugin as normal for Indigo plugins.

### Plugin Configuration

When the plugin starts for the first time, the Configuration dialogue will be displayed. This dialogue is also available via the main Indigo menu *Plugins > Dynamic View Controller > Configure...*.

![Configure Plugin](wiki_images/configure_plugin.png "Configure Plugin")

The plugin configuration dialogue has the following options:

* Plugin / Indigo Event Log Logging and Debug
    ![logging_level_options](./wiki_images/logging_level_options.png)

    Specify the required logging level for logging plugin output to the Indigo Event Log and the plugin's Plugin Event Log file (which  can be accessed by clicking on the *Show Events Logs* Folder button in the Indigo Event Log window. The log file is *plugin.log* in the *com.autologplugin.indigoplugin.dynamicviewcontroller* folder. This folder also contains date stamped logs from the previous five days.
    Debug logging is not normally required but can be useful for fault finding.

### Plugin Menu



![Plugin Menu](wiki_images/plugin_menu.png "Plugin Menu")



The plugin menu, in addition to the standard items, has an additional item for displaying plugin information in the Indigo Event Log.:

* **Display Plugin Information**

    For example, the following output will be shown:

    ![display_plugin_information](../../../Zigbee2mqtt/Wiki/images/display_plugin_information.png)


Each Dynamic View is defined as an indigo device via New... > Type: Dynamic View Controller > Dynamic View

![Configure Dynamic View Device](wiki_images/configure_device.png "Configure Dynamic View Device")

The configuration options are:

* **Processing Mode**

    Select either *Foscam HD* or *Modified File Date Order*. The plugin can dynamically manage folders and files that follow a) the FoscamHD naming standard or b) last modified file date.

* **Event Seconds**

    If the time between two images is greater that Event Seconds, then a new event will be created which can be skipped through.

* **Enable Broadcaster Receipt**
    Tick this to enable Broadcaster Receipt (typically from the FoscmHD plugin). Then complete the **Broadcaster Plugin** and **Message Type** fields.
    
* **Broadcaster Plugin**

    If This plugin will listen for broadcasts from the selected plugin. On receiving a broadcast with the selected message type (see next), the plugin will refresh the Dynamic View.
    If viewing Foscam HD images - select *Foscam HD Controller* from list. If another plugin supports Dynamic View broadcasting then you can select that one. 

* **Message Type**

    Specify the message type to be listened for to refresh the dynamic view. The *Foscam HD Controller* broadcasts message type *updateDynamicView* (default)

* **Root Folder to Scan**

    Specify the full path to the root folder to be scanned for files e.g. /users/\<YOUR NAME>/Documents/CAMERA/FI9826P_001122AABBCC

    This might typically be the camera folder setup under the root folder specified in the Foscam HD Controller camera device or a folder where for example, Security Spy is saving captured images.

* **Default File**

    Optionally, specify the full path of an existing file that you want displayed when no file is available to display. This will override the plugin default file used when there is no image to display.

## Usage

### Overview 

When setting up a control page for browsing, I have found that the best way (so far) is to add a Refreshing Image URL with say a 1 second refresh. Having a short refresh will mean that the image will get updated soon after images are updated. Then setup buttons to page forwards and back with server actions: skip back, skip forward (for files), time skip back, time skip forward (for time i.e half-hours) and day skip back, day skip forward. For each of these buttons set up a client action to Replace with Control Page - the current control page (you might need to save and close and re-edit to get it in the control page list for the client action). This way you can page backwards and forwards very quickly through the images. Adding in various states e.g. selected number UI, will give you fields such as 'n' of 'n' e.g 27 of 89.

Note that when the Dynamic View Controller receives a broadcast from the Foscam HD controller, it will update the list of files so you will see the file count change. As mentioned previously, the Dynamic Viewer will remember where it was.

### Control Page Images ###

The previous version of the Dynamic View controller used to use Sym Links to point at the image to be displayed. This has changed in this plugin version.

The plugin now serves images to a Control Page using Indigo's Web Server 3. To display an image in a control page, define a Refreshing Image URL as follows:

http://\<INDIGO IP ADDRESS>:\<INDIGO PORT>/message/com.autologplugin.indigoplugin.dynamicviewcontroller/dynamic/\<DYNAMIC VIEW DEVICE ID>?api-key=\<INDIGO API KEY>

where:

- **INDIGO IP ADDRESS** is the IP address of indigo e.g. **192.168.100.2** or **localhost** or **127.0.0.1**
- **INDIGO PORT** is the port setup when you start Indigo e.g. typically **8176**
- **DYNAMIC VIEW DEVICE ID** is the device ID of the dydnamic view controlling the set of images you want to display using this refreshing URL
- **INDIGO API KEY** is an API key for your Undigo server, setup in the Authorizations section of your Indigo account.

### Indigo UI Home Window Device Info

The relevant Device info listed in the Window is as follows:

* **State**

    * **idle**

        The Dynamic View is idel and waiting to be notified of an update to the images.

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

As already described, the plugin is controlling the view of a set of images in a folder and sub-folders. It maintains separate indexes to Day, Time (half-hours), Event and individual image. These can be skipped on using the listed actions below. 

* **Initialise Dynamic State**

    This forces an initialisation of the Dynamic View. This is not normally required as it is done when the Dynamic View device is started.

* **Update Dynamic State**

    This will refresh and update the Dynamic View. This would typically be used by a trigger that occurs for some external event, such as Security Spy snap image update. If the plugin is receiving broadcasts (e.g. from the Foscam HD Controller to update the Dynamic View) then this action will not normally be used. 

* **Skip To First**

    This will point all indexes (Date, Time, Event and Image) to their first occurrence.

* **Skip To Latest**

    This will point all indexes (Date, Time, Event and Image) to their latest occurrence.

* **Day Skip Back**

    This set the Day index back a number of days previous to the current Day index, as specified by Number of Days To Skip Backward (Default 1).

* **Day Skip Forward**

    This set the Day index forward a number of days from the current Day index, as specified by Number of Days To Skip Forward (Default 1).

* **Event Skip Back**

    This set the Event index forward a number of half-hours from the current Event index, as specified by Number of events To Skip Forward (Default 1).

* **Event Skip Forward**

    This set the Event index forward a number of half-hours from the current Event index, as specified by Number of events To Skip Forward (Default 1).

* **Time Skip Back**

    This set the Time (half-hour) index back a number of half-hours previous to the current Time index, as specified by Number of half-hours To Skip Backward (Default 1).

* **Time Skip Forward**

    This set the Time (half-hour) index forward a number of half-hours from the current Time index, as specified by Number of half-hours To Skip Forward (Default 1).

* **Skip Back**

 * This will set the Image index backwards a number of images from the current Image index, as specified by Number of images To Skip Backward (Default 1).

* **Skip Forward**

    This will set the Image index forward a number of images from the current Image index, as specified by Number of images To Skip Forward (Default 1).

### States

The plugin provides the following states:

*Still to Be Advised*

### Scripting

The Dynamic View plugin's ID is 'com.autologplugin.indigoplugin.dynamicviewcontroller'.

*Scripting example to follow*

[1]: https://www.indigodomo.com
[2]: http://forums.indigodomo.com/viewforum.php?f=205
[3]: https://github.com/autolog/Dynamic_View_Controller/wiki