## Contents
1. <a href="#installing">Installing Webots</a>
1. <a href="#first_sims">Creating Your First Simulations</a>
1. <a href="#proj_dir">Downloading the FYGER project directory</a>
1. <a href="#next">Next Steps</a>

> **Pre-Lab Work:** _You **must** complete the steps on this page before the first lab session in week 2._

While you will be working on the FYGER challenge in your tutor groups, we recommend that you complete the steps on this page **individually** to ensure that you each have access to the Webots software, and have a common understanding of how to work with it.

<a name="installing" />

## Installing Webots

Ideally you should each install Webots on your own personal computers so that you have a dedicated space to use the software and contribute to the group work.  We understand however that some of you may not have your own personal machines or a machine that is capable of running the software.  If this is the case then there are options for [accessing Webots via a University of Sheffield computer](Remote-Access) instead*.

> ***Note:** _We're currently still awaiting final details on the University Remote Desktop Service.  In the meantime, please try to run this on your own machines in the first instance or identify someone in your tutor group who can._

Webots is free and open-source software and there are versions available for Windows, Mac and Linux operating systems.  It does require a machine with reasonable hardware however, including a decent amount of RAM, a good CPU and a capable graphics card.  A lot of new-ish computers should fulfill these requirements, however - if you do want to install this on your own machine - then you should check [here](https://cyberbotics.com/doc/guide/system-requirements) to make sure that you have the right system requirements. 

If you're good to go, then you can follow the steps on the Webots website to [download](https://cyberbotics.com/#download) and [install](https://cyberbotics.com/doc/guide/installing-webots) the software on your machine.

You will also need to have Python installed on your machine too.  The Webots website also provides guidance on how to do this, so follow the steps [here](https://www.cyberbotics.com/doc/guide/using-python#installation) to get the correct version of python installed and working with webots.  We would recommend that you install Python 3.7. 

<a name="first_sims" />

## Creating Your First Simulations

There are a number of [really good tutorials](https://cyberbotics.com/doc/guide/tutorials) on the Webots website, designed to help beginners get up to speed with Webots quickly.  To get you started you should _at least_ have a go at [Tutorial 1](https://cyberbotics.com/doc/guide/tutorial-1-your-first-simulation-in-webots?tab-language=python) and [Tutorial 4](https://cyberbotics.com/doc/guide/tutorial-4-more-about-controllers?tab-language=python) now, which should each take about 30 minutes to complete.  Feel free to do as many of the other tutorials as you want to as well: there are 8 in total and Tutorials 1-7 would all help for the FYGER challenge (don't worry about Tutorial 8 though, as it isn't really relevant for what you will be doing).  

> **Note:** _For FYGER, we expect you to program your robots using Python, so please refer to the python-specific code examples in any of the tutorials on the Webots website._ 

<a name="proj_dir" />

## Downloading the FYGER project directory

You will have learnt how to create and work with a _Webots Project Directory_ in the Tutorials above, and you should have created your own called `my_first_simulation`.  We have put together our own _"Fyger Project Directory"_ for these lab sessions, which contains a number of worlds, robots and code samples for you to work with as you develop your robot.  We will refer to the various resources within this directory throughout this wiki, so it's important that you make sure that you can access this.  The Fyger Project Directory will be referred to throughout this wiki as `\fyger\`.  Follow the steps below to download and start working with it:
1. Click on the `Code` tab above (or click [here](https://github.com/tom-howard/fyger)) to view the code repo.  
![the github tabs bar](figures/gh_tabs.png)
1. Click on the ![github code download button](figures/gh_code_button.PNG) button to open a dropdown menu.  Select the "Download ZIP" option.
1. This will download a `fyger-master.zip` archive to your computer.  Once downloaded, extract this (on Windows - for instance - right click on the `.zip` file and select "Extract All...") to a location of your choosing.
1. **Create a new folder** on your computer in a location where you would like to store and work with the Fyger Project Directory.  Name this folder "fyger".
1. Navigate through the fyger-master archive that you have just extracted until you arrive at a directory containing "controllers", "protos" and "worlds"  folders (as well as a couple of other files).  Copy these folders into the "fyger" folder that you have just created.  This is your `\fyger\` directory, and it should now have the following contents (in the location of your choosing):

        [a_location_of_your_choosing]\fyger\controllers\...
        [a_location_of_your_choosing]\fyger\protos\...
        [a_location_of_your_choosing]\fyger\worlds\...

These folders contain all the extra resources that we have put together to help you throughout these sessions.  

<a name="next" />

## Next Steps

You should now have access to the Webots software, and have become familiar with how to use it from working through some of the on-line tutorials.  You should also now have the Fyger Project Directory downloaded too, so you're ready to move on to the next steps.

<p align="center">
  <a href="https://github.com/tom-howard/fyger/wiki#Welcome">&#8592; Welcome</a> |
  <a href="https://github.com/tom-howard/fyger/wiki/Pre-Lab-Exercises">Pre-Lab Exercises &#8594;</a>
</p>