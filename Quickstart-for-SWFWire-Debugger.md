This guide will give you a brief overview of the SWFWire Debugger capabilities and intended purpose.  If you haven't already, download and install the latest version.

##Start screen

* **Drag and drop** the SWF you want to debug onto the app.  You can do this at any point to switch apps.  
* Pass **FlashVars** to the loaded SWF in a querystring format.
* Use a **cached version** of the SWF.  Since injecting debug info into the SWF is not instant, you can use a cached version if the source SWF hasn't changed.  The debugger creates a file in the format <originalname>.0.swf in the same folder as the source SWF for this purpose.