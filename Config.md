# Editing the config file
Wherever the software `.exe` file is a `.config` file will be generated. The format of the config is [`xml`](https://www.w3schools.com/xml/xml_whatis.asp) and a correct format is required for the config to work.
The name of the config file will _always_ be the name of the software .exe file with an `.config` extension.

If the software is running while changes are made to the config, the changes will used the next time the software starts.

### What can/can't I change?
You may edit the `value` tag of all the `<add/>` tags within `<appSettings>` except for the setting with the "config_version" key. You can edit the `value` attribute, example:

`<add key="CANNOT_EDIT" value="CAN_EDIT"/>`


### Config information
**Latest config version:** 0.1

**Current supported settings**
* `ActionFilePath`
  * **Format:** Path
  * **Description:** Path to the file that the software searches for. If no full path is given it looks for the file in the same directory as the software is.
  * **Example:** `C:\Users\your_user\Dropbox\IFTTT\computerAction.txt`
  * **Default:** computerAction.txt
* `FileEditedMargin`
  * **Format:** Seconds*
  * **Description:** The maximum amount of seconds the last-edited timestamp of the `ActionFile` can be _less_ than the datetime. For most this setting can be left as is. This setting is just to make sure the software don't act on old files that for some reason have not be deleted.
  * **Example:** `30` - the age of the `ActionFile` can be no more than 30 seconds
  * **Default:** 30
* `SleepTime`
  * **Format:** Milliseconds*
  * **Description:** The amount of milliseconds the software waits after each search before it starts a new search after the `ActionFile`. A high wait will make the software take less of your computers' resources and a low wait will result in a more smooth (and faster) experience, as the software will detect the `ActionFile` faster and do the action
  * **Default:** 500
* `UnmuteOnVolumeChange`
  * **Format:** Boolean (true or false)
  * **Description:** Whether the PC should be unmuted when the volume is changed via. the software. Example; PC is muted, the software sets the PC volume to _x_ percent, and the PC automatically gets unmuted (if this setting is true, otherwise it will do the opposite)
  * **Default:** true


_* One whole number; no decimals or spaces allowed_