<H1><b> This is The Documentation For The Class 'Photo' </b></H1>

<i>Last updated: 2 December 2023 </i><br>
<i>App version: 1 </i>

***

<H2><b>Some Information About The Class</b></H2>

* The code can be found [here](https://github.com/Asher-Ul-Haque/Purrfect-Tube-Downloader/blob/main/Frontend/photo_object.py)

* It uses the following libraries-
  1. os
  2. Image from Pillow
  3. [CTkImage](https://customtkinter.tomschimansky.com/documentation/utility-classes/image) from customtkinter

* Please remember that this was not optimised for general use but for this app. Although optimisation for general use should take at most 5 minutes of coding.

***

<H2><b>The __init__ Method</b></H2>

* It takes into the following parameters when initialised:
  1. imageName: this is to find the image from the imageDirectory. The image directory has been hardcoded
  2. height: this determines the height of the image, set by default to 64
  3. width: this determines the image's width, set by default to 52.8
  4. maintainAspectRatio: this ensures that the image's aspect ratio is not changed. By default, this is false, and the width is set to 150.

***

<H2><b>Other Class Attributes and Methods</b></H2>

* Here are the other attributes-
  1. path: this is the path to image
  2. originalWidth: this is the original width of the image
  3. originalHeight: this is the original height of the image
  4. imageRaw: this is the raw image file
  5. image: this is the image file that can be used in a tkinter app

* Here are all the methods of the class-
  1. getImagePath: this returns the path of the image
  2. getImageName: this returns the image path
  3. getHeight: this returns the height of the image
  4. getWidth: this returns the width of the image
  5. getImageRaw: this returns the raw image file
  6. getImage(height=100, width=100): this returns the image file scaled depending on whether or not the aspect ratio is to be maintained.


***
<H2><b>Example usage</b></H2>

`sun=Photo('sun.png').getImage(64,64)`<br>
now sun can be used as an image in any widget in customtkinter
