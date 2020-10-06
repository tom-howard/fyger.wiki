## Contents
1. <a href="#whatwherewhen">What, When and Where to Submit</a>
1. <a href="#proto_guide">Further Guidance on Creating a `PROTO`</a>
1. <a href="#ootbs">Defining Your Robot PROTO and Controller Files Correctly</a>
    1. <a href="#fname">File Naming Convention</a>
    1. <a href="#proto_fields">The `protoFields` that your Robot Must Have</a>
    1. <a href="#param_linking">Ensuring `protoField` and `protoBody` Parameters are Linked</a>
    1. <a href="#frefs">Checking File References in your PROTO</a>
    1. <a href="#ypos">Setting your Robot's Vertical Position</a>

<a name="whatwherewhen" />

## What, When and Where to Submit

You will need to submit **two files** for entry into the FYGER challenge: a robot PROTO and a python controller.  The deadline for submission is the end of the week of the last FYGER lab session in Semester Week 4: **Sunday 25th October at 22:00**.

You should submit your robot (as a `.proto` file) and your python controller (as a `.py` file) via the submission portal on the [FYGER area of the EEE126 course page on Blackboard](https://vle.shef.ac.uk/webapps/blackboard/content/listContentEditable.jsp?content_id=_4723614_1&course_id=_90606_1) by the deadline above.

>**Remember:** _The final arena will not be revealed until after the submission deadline!_ 

The submissions will be judged in the week following this deadline, where your robot and accompanying controller script will be run in Webots by Tom Howard on one of the University computers in [Virtual Classroom 1](https://www.sheffield.ac.uk/findapc/rdp/room/30/pcs).  All the machines in this classroom have the same installation of Webots (R2020b Revision 1) and Python (Python 3.8.3) and so your robot and python scripts should run exactly the same on any of them. You should therefore ensure - prior to submission - that your robot functions as intended on these machines by using the [University Remote Desktop Service](https://www.sheffield.ac.uk/it-services/remote/remote-desktop) to log in to one of these machines to test it out (you could use [Example Arena 1](Example-World-Files#arena_1) as a testing ground).  Your submission must be capable of running on these machines without requiring the use of any additional python libraries other than what is already available on the Virtual Classroom 1 machines.

>**Note:** _It is your responsibility to ensure that your group's robot and controller work as intended on the Virtual Classroom 1 machines before submitting them.  Any that don't will be awarded zero marks!_

Your group will be judged based on the scoring criteria outlined on [The Challenge Overview](The-FYGER-Challenge#scoring) page. We'll let you know how your group's robot got on by publishing a league table on Blackboard after all the submissions have been assessed.  We'll also provide each group with a video of your robot completing the challenge so that you can see it in action!

You need to make sure that the `.proto` and `.py` files that you submit for this conform to a certain number of guidelines, which are outlined below.  If you do this then you will also be awarded maximum points for an "out-of-the-box" submission!

<a name="proto_guide" />

## Further Guidance on Creating a PROTO of your Robot

We've put together a guide on how to create a PROTO of your robot, which you can [read here](Creating-a-PROTO).  It is recommended that you read this first, before reviewing the guidelines for defining your robot and controller files correctly in the following section.

<a name="ootbs" />

## Defining Your Robot PROTO and Controller Files Correctly

| # | Criteria | Points | Further Info |
| :---: | :--- | :---: | :--- |
| 1 | Correct file naming convention. | 1 | See [here](#fname) |
| 2 | Correct `protoFields` defined for the robot. | 1 | See [here](#proto_fields) |
| 3 | Correct linking of `protoField` to `protoBody` parameters. | 1 | See [here](#param_linking) |
| 4 | Correct references to the `.proto` and `.py` file names in the PROTO file itself. | 1 | See [here](#frefs) |
| 5 | Correct vertical positioning of the robot | 1 | See [here](#ypos) |
|  | **Total** | **5** |  |

<a name="fname" />

#### 1. File Naming Convention

Your robot and controller files should be named to match the number of your tutor group, and should be of the format `groupX_robot.proto` and `groupX_controller.py`, replacing `X` with your group number.  For example, if you are in Tutor Group 5 then you should name your robot PROTO file: `group5_robot.proto`, and your Python controller file: `group5_controller.py`.  If you're not sure what number your tutor group is, then you can find out [here](https://vle.shef.ac.uk/bbcswebdav/xid-30443147_1). 

<a name="proto_fields" />

#### 2. The `protoFields` that your Robot Must Have

`protoField` parameters are the ones that are defined in the first section of the PROTO file:

    PROTO protoName [
      protoFields
    ]
    {
      protoBody
    }

By defining them here, they will be visible and modifiable from the scene tree within Webots.  You must make sure that the following `protoField` parameters are defined _at a minimum_ (but you are welcome to use others as well, if you want to).  If any of the following three are missing though, you won't be awarded the point here:

    PROTO protoName [
      field SFVec3f translation x y z
      field SFRotation rotation x y z angle
      field SFString controller ""
    ]

<a name="param_linking" />

#### 3. Ensuring `protoField` and `protoBody` Parameters are Linked

In addition to the above, you must make sure that these `protoFields` are linked to the relevant parameters within the `protoBody`.  This ensures that changing the values of these parameters via the Webots scene tree actually changes the associated value for your robot.  If they aren't linked then nothing will happen!  Recall from [here](Creating-a-PROTO#param_linking_howto) that you would need to use `IS` statements to achieve this, i.e.:

    translation IS translation
  
<a name="frefs" />

#### 4. Checking File References in your PROTO

The `protoName` needs to match the name of the `.proto` file itself, otherwise it will fail to load in Webots and cause an error.  You also need to make sure that the _controller file_ is correctly defined in your `.proto` too.

So again, if you were in Tutor Group 5 for instance, your robot PROTO and controller files would be named `group5_robot.proto` and `group5_controller.py` respectively.  These files must also then be referenced correctly in your robot PROTO as shown below: 

    PROTO group5_robot [
      field SFVec3f translation x y z
      field SFRotation rotation x y z angle
      field SFString controller "group5_controller"
    ]
    {
      Robot {
        # all the robot fields
      }
    }

<a name="ypos" />

#### 5. Setting your Robot's Vertical Position

Not all robots are created equal!  The robot's height and the position of its wheels will dictate what its y axis position will need to be in order for it to rest on the floor of the arena.  You therefore need to set the `y` component of your robot's `translation` field correctly so that it doesn't float off the ground or sink into the floor!  You should define this in the `.proto` file so that, by default, whenever it is placed into a Webots world its vertical position will be always be set correctly. 

![y axis position at three settings - too high, too low and just right](figures/robot_y_pos.png)

<p align="center">
  <a href="Example-World-Files">&#8592; Example World Files</a>
</p>