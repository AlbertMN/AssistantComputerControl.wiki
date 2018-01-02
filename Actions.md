Here you will find a list of all the current supported actions & parameters in this program as well as planned ones. `Actions` is what the software reacts to. The program searches for a specific file on your computer, if that file contains one of the supported actions it will then execute that action. Some actions have `parameters`, something that the action (may) need to be executed.

## Supported actions
* `shutdown`
  * **Description:** Shuts down the computer
  * **Parameters:** _none_
* `restart`
  * **Description:** Restarts the computer
  * **Parameters:** _none_
* `sleep`
  * **Description:** Puts the computer in hibernate state (sleep)
  * **Parameters:** _none_
* `logout`
  * **Description:** Logs out of the current user
  * **Parameters:** _none_
* `lock`
  * **Description:** Locks the current user (password, if set, will be required again)
  * **Parameters:** _none_
* `mute`
  * **Description:** Mutes _or_ unmutes current playback device
  * **Parameters:** _optional_: **bool** _(true / false)_ - whether it's "mute" or "unmute". If no parameter is set the action is a toggle (if muted it unmutes, if unmuted it mutes)
* `set_volume`
  * **Description:** Sets the volume of the current playback device to _x_ percent
  * **Parameters:** _Required_: **number** (0-100) - the percent the volume will be set to
  * _Notice:_ When using [IFTTT](https://ifttt.com/) the parameter (number) has to be the last item in the phrase. So _"... set pc volume to 40 percent"_ will _most likely_ not work, but _"... set pc volume to 40"_ always will*


_* More in-depth explanation: IFTTT will sometimes treat a number-parameter like a word if it isn't the last word in the pickup-phrase. So the if anything comes after the number, like "percent", IFTTT might pick it up as "five" instead of "5"_