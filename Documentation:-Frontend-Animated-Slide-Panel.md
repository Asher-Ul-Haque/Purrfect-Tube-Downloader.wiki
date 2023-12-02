<H1><b> This is The Documentation For The Class 'AnimatedSlidePanel' </b></H1>

<i>Last updated: 2 December 2023 </i><br>
<i>App version: 1 </i>

***

<H2><b>Some Information About The Class</b></H2>

* The Code can be found [here](https://github.com/Asher-Ul-Haque/Purrfect-Tube-Downloader/blob/main/Frontend/animated_sliding_panel.py) 

* It inherits from the class CTkFrame found in customtkinter library. The documentation for CTkFrame can be found [here](https://customtkinter.tomschimansky.com/documentation/widgets/frame)

* It was previously used in a much cruder form in [Purrfect URL](https://github.com/Asher-Ul-Haque/Purrfect-Link). The original idea came from a youtuber called [Clear Code](https://www.youtube.com/@ClearCode).

* Please note that this was not optimised for general use but for this app. Although optimisation for general use shouldn't take more than 5 minutes of coding.

***

<H2><b>The __init__ Method</b></H2>

* It takes into the following parameters when initialised:
    1. parent: which determines where the widget shall be placed.
    2. startPos: the relative start position of the widget
    3. endPos: the relative end position of the widget
    4. orientation: determines whether the panel would be sliding on the x-axis or the y-axis.

* When the parent is initialised, the master is set to the parent, the height is set by default to 50, the corner radius is set to 10, and the foreground colour is set to red

***

<H2><b>Other Class Attributes and Methods</b></H2>

* Here are the other attributes-
    1. pos: this is the position of the widget
    2. atStart: this determines whether the widget is at the startPos or not
    3. width: this determines the relative width of the widget
    4. height: this determines the relative height of the widget

* Here are all the methods of the class-
    1. animateLeftwards: this takes the widget leftwards with a certain speed.
    2. animateRightwards: this takes the widget rightwards with a certain speed.
    3. animateUpwards: this takes the widget upwards with a certain speed.
    4. animateDownwards: this takes the widget downwards with a certain speed.
    5. animateY: this animates the widget in the y direction and takes care of animateDownwards 
       and animateUpwards itself
    6. animateX: this animates the widget in the x direction and takes care of animateLeftwards 
       and animateRightwards itself
    7. animate: this animates the widget and takes care of animateY and animateX itself.
    8. getRelPos: returns the relative position of the widget with respect to its master

***

<H2><b>Example Usage</b></H2>

`urlPanel=AnimatedSlidePanel(root, 1, 0.4)`
