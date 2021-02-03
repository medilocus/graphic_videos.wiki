# Quick Start
This page provides instructions to export your first video.

## File Setup
Move your files to match this layout:
```
graphics (the folder in the repository)
main.py (the file you will run)
```
Download the latest zip file [here][download].

# Code
First, import the module:
```
import graphics
```
Next, define a scene. A scene is a section of your video. You can have many scenes in one video.
Scenes are initialized with `__init__(frame_start, frame_end, frame_step)`, which controls the frame range of the scene.
```
import graphics

scene = graphics.Scene(0, 60, 1)
```
Next, define an element. Elements are objects that go into your scene. 
The graphics module has many pre-defined elements, such as a rectangle, which we will be using:
Rectangles are initialized with `__init__(location, size, border_width, color)`
```
import graphics

scene = graphics.Scene(0, 60, 1)

rect = graphics.elements.simple.Rect((10, 10), (300, 100), 0, (255, 255, 255))
```
Next, we can add keyframes to animate the rectangle.
```
import graphics

scene = graphics.Scene(0, 60, 1)

rect = graphics.elements.simple.Rect((10, 10), (300, 100), 0, (255, 255, 255))
rect.loc.keyframe((10, 10), 0)
rect.loc.keyframe((500, 100), 0)
```
Last, we can add the rectangle as an element to the scene and export the final video.
```
import graphics

scene = graphics.Scene(0, 60, 1)

rect = graphics.elements.simple.Rect((10, 10), (300, 100), 0, (255, 255, 255))
rect.loc.keyframe((10, 10), 0)
rect.loc.keyframe((500, 100), 0)

scene.add_element(rect)
graphics.export.export_sc((1280, 720), 30, [scene], "video.mp4")
```
After running this file and waiting a few seconds, you should see the final animation!


[download]: https://github.com/medilocus/graphic_videos/archive/main.zip
