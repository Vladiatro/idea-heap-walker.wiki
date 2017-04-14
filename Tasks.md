# Tasks
## Task 1. Incredible List
You love writing your own library implementations because you judiciously think that existing ones are buggy, so you created the CoolArrayList class which implements List interface. Then you've added it to your e-commerce website to contain items you have (class com.example.list.Item). It contains item's name and its count.

You wrote a simple test program that measures average occupied memory when using some kind of a list. Unfortunately, the results are sad: standard ArrayList occupies less space than your amazing CoolArrayList. Where is the problem? Try doing it  using existing debugger, this profiler, and combination of them.

### What to do
* Download the [sources](http://falsetrue.net/Task1_List.zip) and create an IDEA project from them.
* Run the com.example.list.Main class, remember the result. You may do it several times.
* Comment line 46 and uncomment line 47 in the Main.java file. Run the program again.
* Compare the results.
* Start debugging session with commented line 46 and uncommented 47. Put a breakpoint somewhere in the beginning.
* Enable usage tracking on com.example.list.Item class:
    * Open 'Memory content' tab on the bottom.
    * Select the class from the left table. 
    * Click on the button 'Track usage' with a clock (right to this list).
* Put a breakpoing on Main.java:35.
* Resume the program.
* When the breakpoint reached, open 'Memory content' tab, and open 'Usage' tab there. What do you see?
* Try changing the threshold, clicking on darker colors' pies to filter instances.
* Do the same with initial code version. What's the difference between them?
* Right-click on bad instances, then 'Show referring objects'. Use this information to find a possible solution.