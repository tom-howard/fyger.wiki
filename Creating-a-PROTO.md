The [template robots](Creating-a-Robot#robots) that we have provided for you in these lab sessions are contained within Webots _World_ files (`.wbt`).  In order to transfer them out of these files and into other Webots Worlds you, so far, will have been using the manual method of copying the text definition of the robot from one `.wbt` file to another, as explained [here](Creating-a-Robot#robot_dev).  When submitting your robot for the final challenge you **must** convert it to a _PROTO_.

A PROTO is a Webots file with a `.proto` file extension, which allows you to encapsulate the full definition of a robot (or other simulated object) to make it easy to move it from one world to another easily.  This page explains how to do this, and you should use the methods outlined here to create the PROTO of your robot for submission in the FYGER competition.

>**Note:** _You will also need to follow the guidelines [here](Submission-Guidelines#ootbs) to ensure that your PROTO meets the requirements for an "out-of-the-box" submission (to obtain extra points)!_

We will use the `robot1.wbt` world file containing the definition of the Robot 1 template robot as an example here.  Remember that you can locate this in the `\fyger\worlds\` folder.

1. Open the `\fyger\worlds\robot1.wbt` file in a text editor such as notepad (on Windows). 
1. Also, **create a new empty text file** and save this in the `\fyger\protos\` folder with the filename `robot1.proto`.  This new file will contain the definition of your robot, and it must be located in the `\fyger\protos\` folder in order for Webots to be able to find it.
1. Any PROTO file should have the following core structure:  

        PROTO protoName [
          protoFields
        ]
        {
          protoBody
        }

    The `protoName` must be the name of the PROTO file itself (so, `robot1` in this case).  `protoFields` define the parameters of the robot that will be modifiable in the scene tree in Webots.  The `protoBody` is the full definition of the robot, which won't be visible (or modifiable) in the Webots scene tree when you insert the PROTO into a world.
1. We have created a template `.proto` for you to use when creating your own robot definition files, which you can view [here](https://github.com/tom-howard/fyger/blob/master/protos/RobotTemplate.proto).  Copy the contents of this template into the `.proto` file that you created above.
1. Then, go to the `robot1.wbt` file, which should still be open in your text editor, and scroll down until you see a line starting `Robot {...`.  Copy the contents of this Robot field (the bits contained within, but not including, the `Robot {` and final `}`) into the `robot1.proto` file within the `Robot {` and `}` text which should already be present.
1. The contents of the `robot1.proto` file should then look like this:

        PROTO RobotTemplate [
          field SFVec3f translation 0 0 0
          field SFRotation rotation 0 1 0 0
          field SFString controller ""
        ]
        {
          Robot {
            # all the robot fields
          }
        }

1. Change the `protoName` from `RobotTemplate` to match the file name of the PROTO (so, `robot1` in this case). 
    <a name="param_linking_howto" />
1. Next, you need to link the parameters in the `protoFields` section to those in the robot definition section (the `protoBody`):  
	1. The first line of the `robot1.proto` file, underneath the `Robot {` line and before the first `children [` line, should start with `translation`.  If there isn't a `translation` node line in this section create one by adding a new line containing just the text "translation".
	1. In order to link the `translation` parameter in the `protoFields` section to the `translation` parameter in the `protoBody` we will need to use an `IS` statement.  The first `translation` line in the `protoBody` needs to be changed to:

            translation IS translation

	1. Do the same with a `rotation` parameter, which should be below the `translation` line.  Again though, if a `rotation` field doesn't already exist then create a new line here (below `translation` and before the first `children [` line):

            rotation IS rotation

	1. Finally, scroll all the way down in the `robot1.proto` file to a line which should read `controller "basic_obstacle_avoidance"`.  Copy the content within (but excluding) the quotation marks, scroll back up to the top of the file and paste the text within the quotation marks on the line in the `protoFields` section that should currently look like: `field SFString controller ""`.
	1. Scroll back down to the `controller "basic_obstacle_avoidance"` line at the bottom of the file and change this to:

            controller IS controller

1. The `robot1.proto` file should now look something like this:

        PROTO robot1 [
          field SFVec3f translation 0 0 0
          field SFRotation rotation 0 1 0 0
          field SFString controller "basic_obstacle_avoidance"
        ]
        {
          Robot {
            translation IS translation
            rotation IS rotation
            children [ 
             # all the other robot fields
            ...
            controller IS controller
          }
        }
        
    You can view the full file [here](https://github.com/tom-howard/fyger/blob/master/protos/robot1.proto). 
1. **Save the file!**
1. This new PROTO should now be available to insert into any world in the `\fyger\` project:
	1. **In Webots**, open up any of the `.wbt` files located in the `\fyger\worlds\` folder.
	1. Click on the "Add an new object" button in the top toolbar ![the Webots Add button](figures/wb_add.PNG) (or press the `CTRL+SHIFT+A` keyboard shortcut). 
	1. The "Add a node" window should appear.
	1. The robot PROTO should be available under the "PROTO nodes (Current Project)" tree item. Highlight the robot and click the "Add" button to insert it into the world.
	1. Adjust the `translation` and `rotation` fields to position the robot correctly in the world.
1. You should set the `y` axis `translation` parameter _within the `.proto` file_ rather than in the Webots world.  This ensures that your robot is always positioned correctly in the vertical axis so that its wheels touch the floor when inserted into any world.  This will vary based on the design of the robot, so ensure this is adjusted correctly for your own!  Modify the second value in the `field SFVec3f translation [x] [y] [z]` line of the `.proto` file to set this correctly for your robot.