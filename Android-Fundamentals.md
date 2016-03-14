## Activity vs Fragment

An Activity is an application component that provides a screen with which users can interact in order to do something, and each activity is given a window in which to draw its user interface. But, a Fragment represents a behavior or a portion of user interface in an Activity. You can combine multiple fragments in a single activity to build a multi-pane UI and reuse a fragment in multiple activities. You can think of a fragment as a modular section of an activity, which has its own lifecycle, receives its own input events, and which you can add or remove while the activity is running. A fragment must always be embedded in an activity and the fragment's lifecycle is directly affected by the host activity's lifecycle. 

So, the main differences are that:
* An activity can contain fragments and not the other way around. I can not put an activity inside another, but a fragment in another.
* The life cycle of both is different.
* I can not put an activity inside another.
* The fragments are useful when you have to change the amount of information in a display according to their size, defining multiple layouts in the resource kit, according to the densities, if it is a tablet or phone.


## 