# Deprecated
The official documentation has been moved to [Readme.io](https://acc.readme.io/docs) - better, more in-depth tutorials, documentation and general knowledge.



-----------------------------------------------------------------------------

This little article is for those, who wish to know what's behind the software; how it works.

**AssistantComputerControl** _(or ACC for short)_ is designed to be the middleman between an virtual assistant like Google Home or Amazon Alexa, and your computer. The software itself has nothing to do with any of the assistants - all it does is execute commands like, shutting down your computer, locking or restarting it; the rest is handled by [IFTTT](http://ifttt.com/) and [Dropbox](https://www.dropbox.com/). Together, these three services brings your voice-commands, to your computer.

Without a service like IFTTT, ACC wouldn't be in contact with your assistant, and without a service like Dropbox, ACC wouldn't _know_ if the assistant wanted to "interact". The _default_ setup, and the original purpose of ACC, is to do it exactly like this, requiring IFTTT and Dropbox to work.

What ACC essentially does, is;
1. Listen for new `.txt` files at a specific folder
2. Read the file
3. Check if the contents match with a supported [action](https://github.com/AlbertMN/AssistantComputerControl/wiki/Actions)
4. Execute the action if recognized

There's not much more to it. The simplicity of this software, and the way it's designed, allows for a lot of customization, "hacking" and user-changes. You could use the software for something completely different than virtual assistants, you could make ACC listen for new files in a OneDrive or Google Drive folder instead of Dropbox or you could use some other service instead of IFTTT - the list of posibilities goes on.

This is opensource software, and _all_ code is available here on GitHub, and may be used in any way the user likes. [Bug-reports](https://github.com/AlbertMN/AssistantComputerControl/issues), feature requests or suggestions are always very welcome!