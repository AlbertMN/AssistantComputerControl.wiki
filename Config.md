# Deprecated
The official documentation has been moved to [Readme.io](https://acc.readme.io/docs) - better, more in-depth tutorials, documentation and general knowledge.



-----------------------------------------------------------------------------

# OBSOLETE;
### This Wiki page is obsolete as of version 1.0.0

# Editing the config file
Wherever the software `.exe` file is a `.config` file will be generated. The format of the config is [`xml`](https://www.w3schools.com/xml/xml_whatis.asp) and a correct format is required for the config to work.
The name of the config file will _always_ be the name of the software .exe file with an `.config` extension.

If the software is running while changes are made to the config, the changes will used the next time the software starts.

### What can/can't I change?
You may edit the `value` tag of all the `<add/>` tags within `<appSettings>` except for the setting with the "config_version" key. You can edit the `value` attribute, example:

`<add key="DON'T_EDIT" value="EDIT_THIS"/>`


### Config information
**Latest config version:** 0.3

**Current supported settings**
* `CheckForUpdates`
  * **Format:** Boolean (true or false)
  * **Description:** Whether the ACC software should automatically check for updates and notify you when a new update is out _(if update is found you can chose if you wish to update or not)_
  * **Default:** true
* `ActionFilePath`: _changed in v0.3_
  * **Format:** Path _(no filename/extension)_
  * **Description:** The path where the ACC should look for generated action-files
  * **Default:** _empty_ (current location)
* `ActionFileExtension`: _new in v0.3_
  * **Format:** File extension _(no path or `.`)_
  * **Description:** The extension ACC should search for in the `ActionFilePath` folder. If the value is `txt`, ACC will look for any new *.txt files in the `ActionFileExtension` folder
  * **Default:** txt
* `FileEditedMargin`
  * **Format:** Seconds*
  * **Description:** The maximum amount of seconds the last-edited timestamp of the `ActionFile` can be _less_ than the datetime. For most this setting can be left as is. This setting is just to make sure the software don't act on old files that for some reason have not be deleted.
  * **Example:** `30` - the age of the `ActionFile` can be no more than 30 seconds
  * **Default:** 30
* `UnmuteOnVolumeChange`
  * **Format:** Boolean (true or false)
  * **Description:** Whether the PC should be unmuted when the volume is changed via. the software. Example; PC is muted, the software sets the PC volume to _x_ percent, and the PC automatically gets unmuted (if this setting is true, otherwise it will do the opposite)
  * **Default:** true


_* One whole number; no decimals or spaces allowed_