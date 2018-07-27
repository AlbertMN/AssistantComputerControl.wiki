# Deprecated
The official documentation has been moved to [Readme.io](https://acc.readme.io/docs) - better, more in-depth tutorials, documentation and general knowledge.



-----------------------------------------------------------------------------

The use of parameters for actions. The setup guide shows you how to use actions that don't require a parameter, but some actions either support or require the use of parameters. In this guide you will learn how to use them.

The quick explanation is that a parameter is just **`action:parameter`** in the "Create a file" > "Content" field in IFTTT.

_This guide requires that you understand the initial setup guide, you can find it [here](https://github.com/AlbertMN/AssistantComputerControl#setup)._

## Using parameters
Let's use the `set_volume` action for this guide. This action requires a parameter _[[as seen here]](https://github.com/AlbertMN/HomeComputerControl/wiki/Actions)_. This parameter has to be a whole number between 0-100.
All the setup required will be done in IFTTT.

### Step 1
Upon creating the applet we want to choose _"Say a phrase with a number"_ instead of _"Say a simple phrase"_
This step is a bit different than the _"... simple phrase"_ one. In the _"What do you want to say?"_ field(s) you can use the `#` symbol as a placeholder for where the number is supposed to be.


**_IMPORTANT NOTICE:_** Use the `#` symbol as the _last_ thing in the sentence. "... set pc volume to 40 percent" will most likely not work, but "... set pc volume to 40" always will*

![Creating the trigger](http://i.albe.pw/fTAbX.PNG)

### Step 2
In the _"+this"_ step we will select "Dropbox" again and choose "Create a text file", fill in the file name ("computerAction") and in ¨the _Content_ field it becomes interesting.

The field has a placeholder, `NumberField ({{NumberField}})` which represents the number we are going to use as parameter.

All you have to do is type in _"set_volume:"_ before the placeholder and you're set!

![Dropbox file content](http://i.albe.pw/KYhdK.PNG)

### Done
That's how you use number-parameters!


* More in-depth explanation: IFTTT will sometimes treat a number-parameter like a word if it isn't the last word in the pickup-phrase. So the if anything comes after the number, like "percent", IFTTT might pick it up as "five" instead of "5"