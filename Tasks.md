# Tasks

Read the [wiki](Home) before beginning. Put answers and feedback in this [Google form](https://goo.gl/forms/eSx7KFmsXszyORL02). Thank you!

## Task 1. Incredible List
You like writing your own library implementations because you judiciously think that existing ones are buggy, so you created the CoolArrayList class which implements List interface. Then you've added it to your e-commerce website to contain items you have (class com.example.list.Item). It contains item's name and its count.

You wrote a simple test program that measures average occupied memory when using some kind of a list. Unfortunately, the results are sad: standard ArrayList occupies less space than your amazing CoolArrayList. Where is the problem? Try doing it using existing debugger, this profiler, and combination of them.

### What to do
* Clone the [task sources repository](https://github.com/Vladiatro/Task1_List) and create an IDEA project from them.
* Run the com.example.list.Main class, remember the result. You may do it several times.
* Comment line 46 and uncomment line 47 in the Main.java file. Run the program again.
* Compare the results.
* Start [two debug sessions](Additional-Features#several-debug-sessions): with initial sources and with commented line 46 and uncommented 47. Put a breakpoint somewhere in the beginning.
* For both sessions enable [usage tracking](Objects-Usage) on com.example.list.Item class:
    * Open 'Memory content' tab on the bottom.
    * Select the Item class from the left table. 
    * Click on the button 'Track usage' with a clock (right to this list).
* Put a breakpoing on Main.java:41.
* Resume both sessions (switch between debug tabs for it).
* When the breakpoints reached, open 'Memory content' tab, and open 'Usage' tab there. What do you see?
* Try [changing the threshold](Objects-Usage#black-zone) (make it the same for both sessions).
* What's the difference between sessions' usage charts? Instance counts?
* Right-click 'extra' instances, then 'Show referring objects'. Use this information to find a possible solution.

## Task 2. Strings 4ever

You will [track](Object-Creation-Places) strings in [this](https://pastebin.com/pbTXsuMX) code. Some suggestions can be found in comments.
1. Which methods generate most persistent (keeping in memory on the last line) strings?
2. Which generate no new strings?
3. Which generate very few strings?
4. What's the key difference between methods fillSix() and fillSeven() (except different strings)?

Put answers and feedback in this [Google form](https://goo.gl/forms/eSx7KFmsXszyORL02).