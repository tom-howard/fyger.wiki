## Contents
1. <a href="#example_arena">The FYGER Challenge Example Arena</a>
1. <a href="robots">Template Robots</a>

To help you with the challenge we have put together some template robots for you to start experiementing with, a basic obstacle avoidance controller and an example world (as shown on the previous page).  	

<a name="example_arena" />

## The FYGER Challenge Example Arena

quick instructions on how to open up the arena

<a name="robots" />

## Template Robots

Also available in the fyger project directory are three pre-made robots.  Within your groups select the one that you like the look of the most and use this as a template to get you started.  These will need to be enhanced upon to give them a fighting chance in the challenge, but are equipped with the following basic sensors:
* Two front-mounted distance sensors
* Two wheel motors, each fitted with encoders
* A camera
* A compass

These can all be accessed from the `protos` folder of the webots project directory.  From within the `fyger_challenge_example` world in Webots, press the add button look under `PROTO nodes (Current Project)`.  The three robots detailed below should be listed there, and you can select which ever you want to drop it into the arena.

<a name="robot1" />

### Robot 1: [name]

<a name="robot2" />

### Robot 2: [name]

<a name="robot3" />

### Robot 3: [name]

<a name="controller" />

Alternatively, you are also welcome to create your own robot from scratch.  We'd recommend that you have a look at [Tutorial 6](https://cyberbotics.com/doc/guide/tutorial-6-4-wheels-robot?tab-language=python) on the webots website to learn how this is done.  Remember to make sure your robots body is either red green or blue though, otherwise you will instantly rule yourself out of obtaining the "stopping in the correct zone" points as mentioned [here](https://github.com/tom-howard/fyger/wiki/The-FYGER-Challenge#Scoring)!  If you do this though, be sure to follow the submission guidlines to make sure that your robot does not break any of the rules of the competition. 

## The Python Controller

Each of the three robots above have been configured to use a basic obstacle avoidance controller called `XXX.py` which is located in the `\fyger\controllers\` folder.

This uses the data from the two distance sensors at the front of each robot to directly control wheel velocity.  This just about works at a low speed, but the robots can move faster than this!  Have a look at how the controller works and see what you can do to speed up the robot whilst stil avoiding obstacles evffectively.

You may also notice that the controller doesn't cope very well with somer of the dead-ends that are present in the arena, and the robots can often end up going backwards.  Each of the robots have been equipped with a compass, which could be used to inform the robot of it's direction to make sur ethat it keeps heading toeards the finish line.  The compass can be enabled using the following code:

```python  

# get the robot's Compass device and enable it:
compass = robot.getCompass("compass")
compass.enable(timestep)

# access the compass data:
values = compass.getValues()
```

## Modifying the Template Robots

there are many ways that you could improve on the robots and controller that have been provided as templates here.  As discussed above, you might want to consider enabling the on-board compass and working out how to use the data from this device to your advantage.  You might also want to think about how you might be able to obtain the "stopping in the correct zone" points, perhaps by using data from the camera, or adding another device to the robot to detect the coloured stop xzoneas.  The number of distacne sensors on board the template robots is also failry limited, and so you may want to consider adding more to imporve your robots abiulity to detect obstacles in it's surreounidng. 

In any case, you will need to be able to modify the robot that you have added into the arena (as a proto)it and add sensors etc.  By insterting a robot into a worlks as a proto, you can't then do any modifications, so you will need to copy the robot source code into the webots world file to enable this.  See the [Webots Tips Page(TODO)]() for how to do this.



See [here](https://www.cyberbotics.com/doc/reference/compass) for further details on using a compass in Webots.

<p align="center">
  <a href="https://github.com/tom-howard/fyger/wiki/The-FYGER-Challenge">&#8592; The FYGER Challenge (The Labs)</a> |
  <a href="https://github.com/tom-howard/fyger/wiki/Submission-Guidelines">Submission Guidelines &#8594;</a>
</p>