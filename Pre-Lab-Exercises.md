## Contents
1. <a href="#ex1">Exercise 1: Moving in a Square</a>
	1. <a href="#ex1_cntrl">The Robot Controller</a>
	1. <a href="#ex1_task">The Task</a>
1. <a href="#ex2">Exercise 2: Colour Detection</a>
	1. <a href="#ex2_cntrl">The Robot Controller</a>
	1. <a href="#ex2_task">The Task</a>

In this section we have put together a couple of _Pre-lab Exercises_ for you to have a go at and which will help you to familiarise yourselves with Webots, how to work with it, and how to program some key robot behaviours.  You won't be assessed on these but, having completed them, you will be much better equipped to tackle the obstacle avoidance challenge.  You can work on these individually, or get together in your tutor groups and work on them as a team to start to get to know one-another and get ahead of the game!

<a name="ex1" />

## Exercise 1: Moving in a Square

_This exercise has been adapted from the Square Path exercise on [robotbenchmark.net](https://robotbenchmark.net/)._

In this first exercise, the aim is to develop a controller that makes a robot **accurately** follow a 0.5x0.5m square path.

Within the Fyger Project Directory (`\fyger\`) there is a world file called `moving_in_a_square`.  From within Webots, open this world file by selecting the `File > Open World...` menu option, then navigate to the `...\fyger\worlds\` folder where you should see the `moving_in_a_square.wbt` file.

![the moving in a square Webots arena](figures/move-square_arena.png)

<a name="ex1_cntrl" />

### The Robot Controller

The robot in this world uses a basic controller called [`square_path.py`](https://github.com/tom-howard/fyger/blob/master/controllers/square_path/square_path.py).  Right click on the robot and select `Edit Controller` to open the python script in the Webots Text Editor.  

**How it Works:**

This controller uses an _open-loop_ method to control the path of the robot: for both moving in a straight line and turning on the spot it enables the wheel motors (at their maximum angular velocity) and then waits until enough time has passed for the robot to have moved the required amount before setting the next motor command.

We can calculate how long each movement should take using some key information about the robot's geometry and the capabilities of its motors:
* The diameter of the wheels is 50mm
* The distance between the two wheels is 90mm
* The maximum (angular) wheel velocity is 3 rad/s

![key robot geometries for equation of motion calculations](figures/robot_geometries.png)

_Have a look at the [`square_path.py`](https://github.com/tom-howard/fyger/blob/master/controllers/square_path/square_path.py) script to find out exactly how this particular controller achieves this._

<a name="ex1_task" />

### The Task

You will notice when you run the simulation that the robot quickly deviates from the desired square path printed on the floor.  This is because the controller is purely time-based: it uses no sensor data to obtain information about the actual amount that its wheels have moved.   

_Can you implement closed-loop control to position the robot more accurately based on a measurement of actual wheel motion?_ 
  
Hint: The robot has **wheel encoders** on each of its wheels, which provide a measurement of how much each wheel has actually rotated.  Using these encoder signals you could calculate the distance it has travelled.  The basic controller doesn't make use of the encoders (which are referred to as [PositionSensors](https://cyberbotics.com/doc/reference/positionsensor) in Webots), but you could enable them using the following Python code (shown here for the right wheel encoder only):
```python
rightWheelEncoder = robot.getPositionSensor('right wheel encoder')
rightWheelEncoder.enable(16) # Refreshes the sensor every 16ms.
```

Then, in the main control loop, the data from the wheel encoders can be accessed with the `getValue()` method.
```python
rightWheelEncoder.getValue()
```

Use this information to help you develop a new robot controller to make the robot follow the square motion path more accurately.

<a name="ex2" />

## Exercise 2: Colour Detection

_This exercise has been adapted from the [camera.wbt](https://cyberbotics.com/doc/guide/samples-devices#camera-wbt) sample application provided within Webots._

In this next exercise, the aim is to improve the colour detection capabilities of a robot equipped with a camera, and use data from this camera to make decisions about where the robot should move within the arena.

Again, within `\fyger\` there is a world file called `colour_detection`.  As before, open this file from within Webots using the `File > Open World...` menu option, navigating to the `...\fyger\worlds\` folder and locating the `colour_detection.wbt` file.

![the colour detection Webots arena](figures/colour-detection_arena.png)

Here, the robot is located in the centre of a small square arena with a different coloured zone in each of the four corners.  The robot is similar to the one in the previous exercise, but this time also has a camera attached to the top so that it can "see" what's in front of it.

<a name="ex2_cntrl" />

### The Robot Controller

This robot uses a basic controller called [`colour_detection.py`](https://github.com/tom-howard/fyger/blob/master/controllers/colour_detection/colour_detection.py).  The controller first makes the robot turn around on the spot.  Whilst doing this it analyses all the images that are obtained from the camera.  As soon as it detects one of the coloured corner zones in the image it stops turning and sends a message to the console to report which colour zone it has detected.  It then starts turning again and looks for the next colour.

**How it Works:**

In the previous exercise we used _Position Control_ to make our robot move.  This time, we want to make the robot move indefinitely, so we set the position command for each motor to _infinity_ to allow use to implement _Velocity Control_ instead:
```python
left_motor = robot.getMotor("left wheel motor")
right_motor = robot.getMotor("right wheel motor")
left_motor.setPosition(float('inf'))
right_motor.setPosition(float('inf'))
```   
Then, we initialise the camera to allow us to capture images with it.  We then get the `width` and `height` variables of the camera which tells us the size of the images (in pixels) that will be captured, based on how the camera has been set up (see the scene-tree):
```python
camera = robot.getCamera("camera")
camera.enable(timestep)
width = camera.getWidth()
height = camera.getHeight()
```
We then start a main control loop, configured to run indefinitely (in contrast to the previous exercise, where the loop was configured to only ever run 4 times):
```python 
while robot.step(timestep) != -1:
```
The controller then uses a case structure to determine whether a colour has been detected, and what to do if it has.  A camera image is obtained using a method from the `camera` object that we set up earlier:
```python
image = camera.getImageArray()
```
A camera image is a grid of pixels, each with a red, green and blue value to describe the colour of each part of the image.  In this controller code, the camera is divided into 3 segments horizontally and four segments vertically, and the controller only analyses the pixel values located within the blue region as shown below: 

![a camera image explained](figures/colour_detection_image_explained.png)

The colour values of any given pixel are obtained from a series of nested python lists (called `image` in the below example), by providing the `x` and `y` coordinate of the pixel that we are interested in, then an index of 0, 1 or 2 for the red, green or blue values respectively:
```python
red = image[x][y][0]
green = image[x][y][1]
blue = image[x][y][2]
```
For a given pixel, the red green and blue values will range from 0-1 based on the intensity of that particular colour present in that pixel.  A pixel containing pure red, for instance, would have the values `[1, 0, 0]`.  A green pixel would have the values `[0, 1, 0]` and blue would be `[0, 0, 1]`.  "Purple" is a mix of both red and blue, each of maximum intensity, i.e.: `[1, 0, 1]`.

_Have a look at the [`colour_detection.py`](https://github.com/tom-howard/fyger/blob/master/controllers/colour_detection/colour_detection.py) script to find out exactly how this particular controller is performing colour detection._

<a name="ex2_task" />

### The Task

There are a couple of problems with the existing controller:
1. The robot seems to occasionally detect the same corner zone twice
2. The robot misses the purple corner zone completely

_Can you improve the colour detection capabilities of the robot by addressing the problems listed above?_ 

If you have done this, then the next step is to try to control the motion of the robot based on the camera images.  This is another form of closed-loop control.  Can you make the robot achieve the following tasks:
1. From its starting position in the centre of the arena, the robot should search for any of the coloured corner zones.
2. Then, it should move towards that corner of the arena and stop in the zone marking on the floor of the same colour.
3. From this point, the robot should then turn to face the next corner by using camera images to search for the correct corresponding colour.
4. Once found, the robot should then move towards the next corner and - once again - stop within the square floor marking.
5. The overall aim is to make the robot move between each corner of the arena clockwise; so following the sequence Red > Blue > Purple > Green... 

<p align="center">
  <a href="Getting-Started">&#8592; Getting Started</a> |
  <a href="The-FYGER-Challenge">The FYGER Challenge &#8594;</a>
</p>