# Getting Started

* [Installing Webots](#installing-webots)
* [Creating Your First Simulation](#creating-your-first-simulation)
* [Downloading the FYGER project directory](#downloading-the-fyger-project-directory)
* [Some Initial (Optional) Mini-Challenges](#some-initial-optional-mini-challenges)
	* [Moving in a Square](#moving-in-a-square)
	* [Colour Detection](#colour-detection)

While you will be working on the FYGER challenge in your tutor groups, we recommend that you complete the steps on this page **individually** to ensure that you each have access to the Webots software, and have a common understanding of how to work with it.

As mentioned on the welcome page, we recommend that you follow the steps here before the first lab session in Week 2, if you can.

## Installing Webots

Ideally, you should each install Webots on your own personal computers so that you have a dedicated space to contribute to the group work.  We understand however that some of you may not have your own personal machines, or a machine that can run the software.  If this is the case then there are options for [accessing Webots via a University of Sheffield computer(TODO)](LINK) instead.

Webots is free and open-source software, and there are versions available for Windows, Mac and Linux operating systems.  It does require a machine with reasonable hardware however, including a decent amount of RAM, a good CPU and a capable graphics card.  A lot of new-ish computers should fulfill these requirements, however - if you do want to install this on your own machine - then you should check [here](https://cyberbotics.com/doc/guide/system-requirements) to make sure that you have the right system requirements. 

If you're good to go, then you can follow the steps on the Webots website to [download](https://cyberbotics.com/#download) and [install](https://cyberbotics.com/doc/guide/installing-webots) the software on your machine.

## Creating Your First Simulation

There are a number of [really good tutorials](https://cyberbotics.com/doc/guide/tutorials) on the Webots website, designed to help beginners get up to speed with Webots quickly.  To get you started, we recommend that you at least have a go at [Tutorial 1](https://cyberbotics.com/doc/guide/tutorial-1-your-first-simulation-in-webots?tab-language=python) and [Tutorial 4](https://cyberbotics.com/doc/guide/tutorial-4-more-about-controllers?tab-language=python), which should each take about 30 minutes to complete.  Feel free to do as many of the other tutorials as you want to as well: there are 8 in total and Tutorials 1-7 would all help for the FYGER challenge (don't worry about Tutorial 8 though, as it isn't really relevant for what you will be doing).  

**Note:** _For FYGER, we expect you to program your robots using Python, so please refer to the python-specific code examples in any of the tutorials on the Webots website._ 

## Downloading the FYGER project directory

You will have learnt how to create and work with a _Webots Project Directory_ in the Tutorials above, and you should have created your own called `my_first_simulation`.  We have put together our own `fyger` project directory for you to work with during these lab sessions, which contains a number of worlds, robots and code samples for you to work with as you develop your robot.  We will refer to the various resources within this directory throughout this wiki, so it's important that you make sure that you can access this.  Follow the steps below to download and start working with the `fyger` project directory:
1.  TODO...

## Some Initial (Optional) Mini-Challenges

### Moving in a Square

In this first mini-challenge, the aim is to develop a controller that makes a robot **accurately** follow a 2x2m square path.

Within the _`fyger` project directory_ there is a world file called `TODO`.  From within Webots, open this world file by selecting the `File > Open World...` menu option, then navigate to the `worlds` folder within the _`fyger` project directory_ to locate the `XXX.wbt` file.

[SCREENSHOT OF THE WEBOTS WORLD]

The robot in this world uses a basic controller called `XXX.py`.  Right click on the robot and select `Edit Controller` to open the python script in the Webots Text Editor.  This controller uses an _open-loop_ method to control the path of the robot: for both moving in a straight line and turning on the spot it sets a motor speed, and then waits until enough time has passed for the robot to have moved the required amount before setting the next motor velocity command. 

_Can you implement closed-loop control to control the position of the robot more accurately based on a measurement of actual wheel motion?_ 
  
Hint: The robot has **wheel encoders** on each of it's wheels, which provide a measurement of how much the each wheel has rotated.  Using these encoder signals, and the following information about some key geometries of the robot, you could calculate the distance it has travelled:
* The diameter of the wheels is XXXmm.
* The distance between the two wheels is XXXmm.
   
The basic controller does not make use of the Robot's wheel encoders (which are referred to as [PositionSensors](https://cyberbotics.com/doc/reference/positionsensor) in Webots), but you could enable them using the following Python code (shown here for the right wheel encoder only):
```python
rightWheelEncoder = robot.getPositionSensor('right wheel encoder')
rightWheelEncoder.enable(16) # Refreshes the sensor every 16ms.
```

Then, in the main control loop, the data from the wheel encoders can be accessed with the `getValue()` method.
```python
rightWheelEncoder.getValue()
```

Use this information to help you develop a new robot controller to make the robot follow the square motion path more accurately.


### Colour Detection