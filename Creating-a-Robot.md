## Contents
1. <a href="#robots">Template Robots</a>
	1. <a href="#robot1">Robot 1: "The Egg Man"</a>
	1. <a href="#robot2">Robot 2: "The Egg-zecutive"</a>
	1. <a href="#robot3">Robot 3: "The Egg-sterminator"</a>
	1. <a href="#own_robot">Creating your own robot from scratch</a>
1. <a href="#robot_dev">Working with the robots</a>
1. <a href="#controller">The Python Controller</a>
1. <a href="#considerations">Some Further Considerations</a>
	
Now that you know what to do, it's time to start developing your robot and programming it!  To help you get started we have put together some template robots for you to build on.  You are, of course, welcome to develop your own as well though.  See below for further details.

These robots are all configured to use the same basic obstacle avoidance controller - which you can also use as a template to get started with your robot programming.  	

<a name="robots" />

## Template Robots

To access the robot templates, open up Webots and select `File > Open World...`.  Then, navigate to the `worlds` folder within the Fyger Project Directory.  Here, you should see three `.wbt` files called `robot1.wbt`, `robot2.wbt` and `robot3.wbt`.  Open up any of these files to have a look at the robots and see which you'd like to start working with (if any).

These robots will need to be enhanced upon to give them a fighting chance in the final challenge, but are equipped with the following basic sensors and devices as a baseline:
* Two front-mounted distance sensors
* Motorised wheels with encoders
* A camera
* A compass

Read on to find out a bit more about each of the three robots individually.

<a name="robot1" />

### Robot 1: "The Egg Man"

![screenshot of template robot 1](figures/template_robot1.png)

Specifications:
* Dimensions (LxWxH): 170 x 180 x 130mm
* Distance between wheels: 160mm
* Wheel Diameter: 80mm

<a name="robot2" />

### Robot 2: "The Egg-zecutive"

![screenshot of template robot 2](figures/template_robot2.png)

Specifications:
* Dimensions (LxWxH): 165 x 100 x 80mm
* Distance between wheels: 90mm
* Wheel Diameter: 60mm

<a name="robot3" />

### Robot 3: "The Egg-sterminator"

![screenshot of template robot 3](figures/template_robot3.png)

Specifications:
* Two motorised wheels (front) and two "idlers" (rear)
* Dimensions (LxWxH): 150 x 140 x 70mm
* Distance between wheels: 80mm
* Wheel Diameter: 48mm

<a name="own_robot" />

### Creating your own robot from scratch

As mentioned above, you are also welcome to create your own robot from scratch.  If this is the case then we would definitely recommend that you have a look at [Tutorial 6](https://cyberbotics.com/doc/guide/tutorial-6-4-wheels-robot?tab-language=python) on the Webots website for the basics on how this is done.  You should also consider the information in the section [below (TODO)]() when designing your robot for the competition. 

<a name="robot_dev" />

## Working with the robots

The template robots that have been provided to you have all been defined within a very small square arena, and so there is very little you can do here to test it out and put it through its paces as you develop it further.  You may therefore want to place your robot in a larger world such as the example arena, so that you can develop and test out your controller code in a more representative environment.  The best way to do this is by creating a `PROTO` of your robot, which allows you to create multiple instances of a robot and move between worlds easily.  You will need to do this when you come to submit your robot at the end of lab session 3 (see [here(TODO)]()) and there is [another good tutorial](https://cyberbotics.com/doc/guide/tutorial-7-your-first-proto) which explains exactly how to do this.  However, this is generally only useful for a fully developed robot and - when inserted into a world as a PROTO - it's not as easy to work on it and make changes.  In the interim then, you can insert your robot into a new environment by copying the source code:

1. Open up the `.wbt` file containing your robot (i.e. `robot1.wbt`) **in a text editor** (such as notepad).
1. Do the same for the `.wbt` file containing the Webots world that you want to place your robot within. 
1. In the first file scroll down until you see a line starting `Robot {...`
1. Highlight this and all the text that follows it within the file, all the way to the final `}` (in the case of the `robot1.wbt` file, this is around 250 lines of text!)
1. Copy all the text, then move to the second `.wbt` file (the one that you want to copy your robot into).  Again, you should be viewing this in a text editor.
1. Locate the very bottom line in this second file (there should be nothing on this line at all and a single `}` on the line above it.  If not, then create a new line yourself).
1. Paste the robot definition (the 250-odd lines that you just copied starting with `Robot {` and ending with `}`) into the bottom of the second file and save it.
1. Open up the second file in Webots, and you should be presented with the arena and your robot located in the centre of it.  You can then use the robot translation fields to position your robot wherever you want to.
 
<a name="controller" />

## The Python Controller

Each of the three template robots above have been configured to use a basic obstacle avoidance controller called `basic_obstacle_avoidance.py` which is located in the `\fyger\controllers\` folder.

This uses the data from the two distance sensors at the front of the robot to directly control the velocity of the two wheels.  This just about works at a low speed, but the robots can move faster than this!  Have a look at how the controller works and see what you can do to speed things up whilst still avoiding obstacles effectively.

You may also notice that the controller doesn't cope very well when driving straight towards a wall!  _Could this be improved by adding more distance sensors and leveraging the additional data in the controller?_

Finally, when using this controller the robot will also struggle with any dead-ends that may be present in the arena, and may end up going back towards the start line!  Each of the robots have been equipped with a compass, which could be used to inform the robot of its direction and keeps it heading towards the finish line.  The compass can be enabled using the following code:

```python  

# get the robot's Compass device and enable it:
compass = robot.getCompass("compass")
compass.enable(timestep)

# access the compass data:
values = compass.getValues()
```
See [here](https://www.cyberbotics.com/doc/reference/compass) for further details on using a compass in Webots.

<a name="considerations" />

## Some Further Considerations

Whether you are creating your robot entirely from scratch **or** modifying one of the templates that we have provided, there are a few things that you should consider.

Firstly, remember to make sure that your robots body is either red green or blue, otherwise you will instantly rule yourself out of obtaining the "Parking" points as mentioned [here](The-FYGER-Challenge#Scoring)!

There are many ways that you could improve on the robots and controller that have been provided as templates here.  As discussed above, you might want to consider enabling the on-board compass and working out how to use the data from this device to your advantage.  You might also want to think about how you might be able to obtain the "Parking" points, perhaps by using data from the camera or by adding other devices to the robot to detect the coloured stop zones behind the finish line.  There is no limit to the number of sensors you can use on your robot, so feel free to get creative with distance sensors and other devices as you please!  There is a lot of information available in the [Webots Reference Manual](https://cyberbotics.com/doc/reference/index) to explain how the various sensors and devices within Webots work.  A few pages which may be helpful are as follows:
* [Cameras](https://cyberbotics.com/doc/reference/camera)
* [Compasses](https://cyberbotics.com/doc/reference/compass)
* [Distance Sensors](https://cyberbotics.com/doc/reference/distancesensor)
* [Position Sensors (Encoders)](https://cyberbotics.com/doc/reference/positionsensor)
* [Rotational Motors](https://cyberbotics.com/doc/reference/rotationalmotor)
* See [here](https://cyberbotics.com/doc/reference/nodes-and-api-functions) for the full list!

Also have a look at the some of the tips that we have listed [here (CHECK)](Some-Webots-Tips) to help you when working with Webots. 

All the robot templates that have been presented above have idler wheels or casters in addition to the motorised wheels that make it move.  Theses idlers are to stop the robot from falling over.  In the real world these would be freely rotating components like wheels or ball bearings, but (for the purposes of simplifying the simulations) they have been modeled here as rigid bodies which don't actually spin or rotate.  Instead, we have set a `contactMaterial` for the robot, so that these solid bodies can slide freely without restricting the robot's motion.  We have simply called this contact material `"robot"`, and there is a corresponding `contactProperties` parameter in the `WorldInfo` node that allows us to configure the frictional behavior between this and the default material used by everything else in the simulated world (more on this on [the next page (TODO)]()).  If you're designing your own robot, then you may want to do a similar thing as well, if you want to create a sliding contact.

Also, when designing your robot, remember to consider the [Competition Rules(TODO)]() so as to ensure that you are not disqualified! 

<p align="center">
  <a href="https://github.com/tom-howard/fyger/wiki/The-FYGER-Challenge">&#8592; The FYGER Challenge (The Labs)</a> |
  <a href="https://github.com/tom-howard/fyger/wiki/Submission-Guidelines">Submission Guidelines &#8594;</a>
</p>