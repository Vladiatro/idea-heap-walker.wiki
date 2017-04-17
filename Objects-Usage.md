The extension can track object usages. **Not available for arrays**.

## What is the 'Object Usage'
 ___Usage___ is understood here as the **read access** of object's fields (write access isn't recorded as object's usage). For example:

```
class Test {
    int a ;
    
    Test() {} // no usage
    
    Test(int a) { this.a = a; } // no usage - writing
    
    Test(String s) {
        a = s.length(); // no usage - writing
        if (a == 3) { // USAGE - reading
           System.out.println("3");
        }
    }
}
...
Test test = new Test(); // no usage
test = new Test(4); // no usage
test = new Test("asdas"); // usage
test.a = 5; // no usage - writing
System.out.println(test.a); // usage - reading
```

It seems logical since if you don't need class' fields, you probably won't need instances of this class at all: it's better to use static methods in this case. Or if you just write to fields without reading some time after, these assignments can be omitted too.

## Time Handling
* There may be significant time delays, so the given time doesn't precisely represent usage time in a real system.
* It's not counted during breakpoints. That means that if you suspended your program for an hour, objects created before the breakpoint won't be considered as very old ones.
* Behavior may be unexpected when not all threads are suspended during a breakpoint.

## Enabling
Select needed class in the left table ([speed search](Additional-Features#speed-class-search) can be applied):

<img alt="Select class screenshot" src="http://falsetrue.net/prof/SelectClass.png" width="400" />

Enable usage tracking using the first button on the vertical toolbar:

<img alt="Tracking enabling button screenshot" src="http://falsetrue.net/prof/EnableUsageTracking.png" width="400" />

It's better to do as soon as possible, since information about all objects accessed before it will not be available. The best way is to put a breakpoint somewhere in the beginning and do it during the pause. When you're done with the tracking enabling, resume the program.

## Usage
### Viewing the last access time
Put a breakpoint (won't work without it). Hover on an instance - you will see a tooltip with object's last access. The color of the rectangle also represents age: the greener - the younger, the more red/black - the older. The age-color gradient is green-yellow-red-black.

### Aggregation chart
Put a breakpoint. Switch to the 'Usage' tab of the right panel. You will see an aggregation chart:

<img alt="Usage line chart" src="http://falsetrue.net/prof/Usage30sec.png" width="400" />

Hover the cursor on a pie, and you will see the corresponding time interval, and count of objects last used in this interval.

### Black Zone
Black Zone is the time from which an object is considered as an old object. Old objects (as well as objects without usage information) are in the black pie of the chart. All other pies are equal intervals from 0 to BlackZoneTime, where green is the youngest and dark-red is the oldest. E.g. if the black zone is 30 seconds, green will mean objects with last usage time of less than 5 seconds ago, yellower green will stand for [5, 10) seconds and so on. Black zone is used for setting accuracy depending on your application's lifetime. Here is an example of using it:

<img alt="Black zone gif" src="http://falsetrue.net/prof/threshold.gif" width="400" />

The less is this value, the older the objects are considered.

### Filtering

Click on a pie:

<img alt="Filtering screenshot" src="http://falsetrue.net/prof/UsageFiltering.png" width="700" />

You will see only objects accessed in corresponding time (see the rectangles before them). Click again to clear filtering. You can [combine](Additional-Features#multi-filterings) this filtering with other ones.