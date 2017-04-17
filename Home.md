This is an educational plugin for profiling Java application, which will help you to find memory leaks. It has the following set of runtime metrics:

* [Object creation place](Object-Creation-Places): one can view the stack frame which was when the object was created.
* [Object last access time](Objects-Usage): when one of the object's fields was last time accessed.

Also there are features like [finding an object in the heap](Additional-Features#show-in-heap) from the IDEA's debug view, and [multi-filterings](Additional-Features#multi-filterings).

Read more on the corresponding pages.

### Installing the plugin
* Download the plugin [here](http://falsetrue.net/prof/idea-profiler.jar).
* Settings > Plugins > Install plugin from disk... OR copy the file to the .IntelliJIDEAxx/config/plugins folder, and then (re)start the IDE.
* Select File | Settings.
* Under IDE Settings, click Plugins.
* In the Plugins area, open the Installed tab, and then select the check-box next to 'Simple Java Profiler'.
* Click OK, restart the IDE.
* If you can't see any panels in the project, just click a small button in the left-bottom corner of the IDE.

You can disable the plugin using the same way - just un-select that check-box.