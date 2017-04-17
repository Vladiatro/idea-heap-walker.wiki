The extension can track stack traces when objects are created. **Not available for arrays**.

## Enabling
Select needed class in the left table ([speed search](Additional-Features#speed-class-search) can be applied):

<img alt="Select class screenshot" src="http://falsetrue.net/prof/SelectClass.png" width="400" />

Enable instance creation tracking using the second button on the vertical toolbar:

<img alt="Tracking enabling button screenshot" src="http://falsetrue.net/prof/EnableCreationTracking.png" width="400" />

It's better to do as soon as possible, since information about all objects created before it will not be available. The best way is to put a breakpoint somewhere in the beginning and do it during the pause. When you're done with the tracking enabling, resume the program.

## Usage
### Stack Frames
Select an object. If information is present, you will see the stack trace on the moment of an object's constructor invoking:

<img alt="Stack screenshot" src="http://falsetrue.net/prof/ViewStack.png" width="700" />

### Aggregation chart
Switch to the 'Creation' tab of the right panel. You will see an aggregation chart:

<img alt="Creations line chart" src="http://falsetrue.net/prof/ViewLinePie.png" width="400" />

Hover the cursor on a pie, and you will see where these objects were created.

******Creation place****** is the first (going from the top) stack frame which is in your project, i.e. it won't show you places inside libraries etc.

You can switch to ___methods___ aggregation, and creation places will be grouped by method:

<img alt="Method aggregation screenshot" src="http://falsetrue.net/prof/ViewMethodPie.png" width="400" />

Also you can disable N/A item for more detailed view:

<img alt="N/A enabled screenshot" src="http://falsetrue.net/prof/na-on.png" width="400" />

<img alt="N/A disabled screenshot" src="http://falsetrue.net/prof/na-off.png" width="400" />

### Filtering

Click on a pie:

<img alt="Filtering screenshot" src="http://falsetrue.net/prof/CreationFilter.png" width="700" />

You will see only objects created in corresponding place. Click again to clear filtering. You can [combine](Additional-Features#multi-filterings) this filtering with other ones.