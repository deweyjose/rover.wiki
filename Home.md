Welcome to the rover wiki!

This was a simple project to see if I could get a robot/rover to "rove" about the house without breaking anything.

The control module is written in Python. It can be embedded in an interactive script like [drive.py](https://github.com/deweyjose/rover/blob/master/drive.py) or it can hosted and run within a webserver. Currently I have a [Flask](http://flask.pocoo.org/docs/0.10/) based webapp that can drive the rover. It implements simple commands like forward, turn left, turn right, reverse, spin and stop. The code for this can be found in [ui.py](https://github.com/deweyjose/rover/blob/master/ui.py).

That was phase 1... 
The next set of Phases...
1. Forward crash avoidance
2. Forward/Reverse crash avoidance
3. Autonomy... it roams where it wants to
4. Multiple sonic range finders mounted to servo platform - range detection multiple angles
5. Speech recognition
6. Computer Vision - object detection, facial detection
