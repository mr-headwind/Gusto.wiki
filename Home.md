## **WHAT IS GUSTO?**

Gusto is an application designed to convert video to individual images. It is possible to convert an entire video, a section of a video or selected frames of a video. Multiple formats for input and output are provided for.

Gusto is free software licensed under the terms of the GNU General Public License. It is essentially a Linux only tool, but could possibly be modified for use under other platforms. The README file contains details of package requirements and installation options.

### **Some Things You Can Do...**

Gusto provides a number of options for grabbing individual images from a video file. Image capture can limited by time (seconds or minutes), selected frames at a given interval or unlimited. 
For example, images could be taken at a regular interval to create a time-lapse effect.
There are numerous video and image formats available. Image output formats are limited to JPG, PNG, PNM and BMP. Video formats can be anything recognizable by GStreamer so long as its possible to determine the video duration, frame rate and whether the the video is seekable. Try it and see!
Output image files are stored in a directory specified by the user. There is a default to start with. A default image prefix is also provided which may be overridden if desired.

### **Screenshots**

Main Screen

![Gusto Main Screen](https://github.com/mr-headwind/Gusto/blob/main/IMAGES/gusto_main.png)

There is only one screen in Gusto.

### **Status**

Gusto is beta software and as such will probably have some bugs. The README file has instructions on how to get started and general project notes.

### **Technical**

Gusto is written in c. The GUI is created using GTK+ 3.0 and video is processed using GStreamer.


