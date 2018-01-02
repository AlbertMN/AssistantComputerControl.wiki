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
* `mute` **_NEW_**
  * **Description:** Mutes _or_ unmutes current playback device
  * **Parameters:** _optional_:
    * `%bool%`
      * **Description:** Whether to "mute" or "unmute". If no parameter is set the action is a toggle (if muted it unmutes, if unmuted it mutes)
      * **Type:** boolean _(true/false)_
* `set_volume` **_NEW_**
  * **Description:** Sets the volume of the current playback device to _x_ percent
  * **Parameters:** _Required_
    * `%number%`
      * **Description:** the number-percent the volume of the current playback device will be set to
      * **Type:** number
      * **Range:** 0-100
  * _Notice:_ When using [IFTTT](https://ifttt.com/) the parameter (number) has to be the last item in the phrase. So _"... set pc volume to 40 percent"_ will _most likely_ not work, but _"... set pc volume to 40"_ always will*
* `music` **_NEW_**
  * **Description:** 
  * **Parameters:** _Required:_
    * `next`
      * **Description:** Plays the next song in queue
    * `play_pause`
      * **Description:** Toggles between play/pause
    * `previous`
      * **Description:** Plays the previous song
      * _Notice:_ In most cases, this will just go to the start of the current song (replay it)


_* More in-depth explanation: IFTTT will sometimes treat a number-parameter like a word if it isn't the last word in the pickup-phrase. So the if anything comes after the number, like "percent", IFTTT might pick it up as "five" instead of "5"_