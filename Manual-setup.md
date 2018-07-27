# Deprecated
The official documentation has been moved to [Readme.io](https://acc.readme.io/docs) - better, more in-depth tutorials, documentation and general knowledge.



-----------------------------------------------------------------------------

This guide shows you how to manually set up the ACC software the way you want it.

This program is quite simple. All it does is telling the computer what to do from reading a `.txt` file and execute the action that the file tells it to. Everything with the Google Home is handled [IFTTT](https://ifttt.com/) & [Dropbox](https://www.dropbox.com/).
If you're familiare with IFTTT and have Dropbox installed, you can probably skip the first three steps.

In this setup guide we will setup the shutdown action manually on IFTTT, with the Google Home. If you wish to do this for Amazon Alexa, the steps will be exactly the same.

### Step 1
Register an IFTTT and Dropbox account if you haven't already

**Requirements;**
- An [IFTTT](https://ifttt.com/) account
- A [Dropbox](https://www.dropbox.com/) account


### Step 2
_Creating the applet "this"_
- Go to https://ifttt.com/create to create a new applet
- Press "+this" and type "Google Assistant" or "Amazon Alexa" in the search field. In this guide we'll be using the "Google Assistant" trigger, but if you're using Amazon Echo, use the "Amazon Alexa" trigger instead.
- Click the Google Assistant or Amazon Alexa box and choose "Say a [simple] phrase"

### Step 3
_Creating the trigger_
Here you have to define what Google (or Alexa) will react to. The first three input fields are for the voice-commands that will activate the shutdown sequence, note, on Alexa you only get to pick _one_ phrase.
Below is an example. You can write _whatever_ you want, example: "turn off my computer".
![Trigger example](http://i.albe.pw/eIFbS.PNG)

If you're using Google Assistant, the next field defines what you want the Google Assistant to respond, could be "Okay, turning off your computer" or "Alright boss" - anything. On the Echo you don't get to set the response, it will always say "OK, sending that to IFTTT"

When you're finished, press "Create Trigger"

### Step 4
Now we've defined what will trigger the computer-shutdown, next press "+that".
- Search for "Dropbox"
- Select "Create a text file"

Once again we have a few input fields that we need to fill out, but now it's important that we put the _right_ content into these inputs.

The first field, "File name" can be anything, for the sake of simplicity, we use the filename `computerAction` for these guides. The "Content" field below needs to be `shutdown` - this is the `action` that AssistantComputerControl will do.
Now, the last field, "Dropbox folder path" can be anything you like. This is just the folder in your Dropbox the file will be created in. In this setup guide we're gonna go for "IFTTT/".

!["Create a text file" through Dropbox on IFTTT](http://i.albe.pw/cglcw.PNG)

When you're done, press "Create action".

### Step 5
The next input that pops up is just the title / description for your applet, it can be anything you like. To finish the applet press "Finish".
Now we're done on the IFTTT-side. To test your applet you can say "Hey Google -" and then the trigger you entered in _Step 3_. For me it's "Hey Google, shut down my computer" and Google will respond "Turning off your computer". This should create a file called `computerAction.txt`, containing `shutdown`, in the folder you specified.

### Step 6
Grab the latest `AssistantComputerControl.exe` from [Releases](https://github.com/AlbertMN/AssistantComputerControl/releases) and place the file in the same Dropbox-folder that the `computerAction.txt` file is being generated in. As this is a new ".exe" file that Windows hasn't seen before, your anti-virus will most likely be protesting against you downloading and opening the file, simply ignore the warnings and proceed with the download if it lets you. _Note if **you** are having doubts about this software, the entire source-code can be found [here](https://github.com/AlbertMN/AssistantComputerControl/tree/v0.3/AssistantComputerControl)_

![Dropbox folder example (how it should look)](http://i.albe.pw/DWs0q.PNG)

### Done!
Now open the `AssistantComputerControl.exe` file and you're good to go!
Try tell your (Google) assistant to shut down your computer now, and it will do it!


## How to implement the other actions
The setup just showed how to shutdown your computer, not restart, sleep, logout etc. These setups are almost _exactly_ the same as shutdown. All you have to do is type any of the following lines instead of `shutdown` in the "Content" field. The complete list of supported actions can be found in [this](https://github.com/AlbertMN/AssistantComputerControl/wiki/Actions) wiki article.


For info on how to use parameters, visit the ["Parameters"](https://github.com/AlbertMN/AssistantComputerControl/wiki/Use-of-parameters) article in the wiki.