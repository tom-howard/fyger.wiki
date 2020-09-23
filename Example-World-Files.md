## Contents
1. <a href="#arena_1">Example Arena 1</a>
1. <a href="#more_envs">More Example Arenas...</a>
1. <a href="#env_mods">Modifying the Environment</a>
	1. <a href="#friction">Configuring Friction (or lack thereof!)</a>
1. <a href="#wrap_up">Wrapping up</a>

<a name="arena_1" />

## Example Arena 1

![Example webots arena 1](figures/example_arena_1.png)

`example_arena_1.wbt` is located in the `\fyger\worlds\` folder.  This is an example of what your robot may be faced with in the final challenge.  The actual arena will contain the same types of obstacles, the track will be the same overall size, the start and finish lines will be in the same positions and the track will have the same North direction as this.  

What **will** be different however is the location, quantity (and colour) of the obstacles as well as the arrangement of the three parking zones behind the finish line.  There will still be three of these (one of each colour: red, green and blue), but they may be arranged differently, so don't rely on them being in the same order as they are here - your robot will need to detect the correct colour to determine where to park rather than just knowing where to expect it! 

In order to start practicing with your robot, you should place it in the arena by following the method outlined on [the previous page](Creating-a-Robot#robot_dev).  In the final challenge we will place your robot behind the finish line by setting its `translation` vector to `x=0`, `y=0` and `z=4.5`, so you can also do the same here to position your robot correctly on the starting point whilst you are practicing.

> **Note:** _For the final competition, we will make sure that your robot is facing forwards (i.e. towards the finish line) before pressing go on the simulation!_

<a name="more_envs" />

## More Example Arenas...

We _may_ release further example arenas for you to experiment with if required.  If there is anything specific that you would like to see then please let us know on the [feedback Padlet](https://padlet.com/thoward45/l2gw74t9ppvywm9i).  Alternatively, you could also [modify any of the existing worlds](#env_mods) that have been provided in the `\fyger\worlds\` folder (just remember to make a copy of the originals before modifying them, or do a "save-as").

<a name="env_mods" />

## Modifying the Environment

If you want to create some more challenging obstacle courses yourselves then you are welcome to!  Please feel free to modify the `example_arena_1.wbt` as you please.  This section provides a few pointers on how to do this.

* Firstly, it's best to leave the original `example_arena_1.wbt` file as it is, so perhaps open it in Webots and then select `File > Save World As...` and create an additional version of this world, call it whatever you want to and then modify it as you please.
* You can re-position any of the obstacles in the arena by holding down `SHIFT`, left clicking on the object and then dragging it to a new position.
* Alternatively, you can left-click on any of the objects to highlight them in the Scene Tree to the left of the screen.  From the Scene Tree you can then change the `translation` and `rotation` parameters to change the object's position and orientation respectively.
* All the obstacles that are present in the arena are bundled together in the Scene Tree in a `Group` node called `OBSTACLES`.  The individual objects are inserted as `children` of the `OBSTACLES Group`. You can highlight any of the individual objects (either by clicking on them in the Scene Tree or in the actual world) and press `Del` (Delete) on your keyboard to remove them.
* To add additional objects:
    * Left click on the `children` field of the `OBSTACLES Group` node
	* Then, click on the "Add an new object" button in the top toolbar ![the Webots Add button](figures/wb_add.PNG) (or press the `CTRL+SHIFT+A` keyboard shortcut)
	* The "Add a node" window should appear.  
	* All of the objects that will be used in the final challenge arena are available as PROTOs for you to insert into the world as you please: expand the "PROTO nodes (Current Project)" item and you should see a list of pre-made items (PROTOs) that can be inserted into the world.  You may find the "cube," "cylinder" and "wall" items useful.  Highlight any of these and click the "Add" button at the bottom of the "Add a node" window.
	* The selected item will be inserted into the world (as a child of the `OBSTACLES` group).  You can then change the position, orientation, size and colour of the item by modifying its relevant fields in the Scene Tree.
	
<a name="friction" />

#### Configuring Friction (or lack thereof!)

You are of course welcome to create any type of world that you want to, but just bear in mind that you _may_ need to configure the `contactProperties` of the world if your robot uses sliding contacts, as **all** of the template robots do (as we discussed [here](Creating-a-Robot#considerations)).

This will already be done for any of the worlds provided in the `\fyger\worlds\` folder, so if you create any of your own based on these (i.e. by doing a save-as as suggested [above](#env_mods)) then you won't need to worry about this.  If you create any new worlds though, you should set the contact properties as follows:
1. Expand the `WorldInfo` node in the Scene Tree.
1. Highlight the `contactProperties` field and click the "Add an new object" button (or press `CTRL+SHIFT+A`).
1. In the "Add a node" window select `ContactProperties` from the "Base nodes" item and click "Add".
1. Expand the `ContactProperties` node that you have just created and you should see that both the `material1` and `material2` parameters are set to `default`.  Change `material2` to `slider`.
1. Expand the `coulombFriction` node node below this and set the value to `0` (i.e. friction=0 for any interactions between the `default` and `slider` materials).

<a name="wrap_up" />

## Wrapping up

You should now have all the tools that you need to develop your robot and controller, and a good understanding of how to work with Webots to complete this work successfully!  It's now up to you **in your tutor** groups to get to work over the three lab sessions and develop the best robot that you can!  We would also encourage you to get together in your groups outside of these scheduled lab times to chat and work on this together.

If you need help, or if there is anything that isn't clear, then please join us for the [Blackboard Collaborate sessions](https://vle.shef.ac.uk/webapps/collab-ultra/tool/collabultra?course_id=_90606_1)* each week to ask questions and get support.  Once again, if there is anything that you would like us to cover in more detail during these sessions then let us know in advance by adding a note to the [feedback Padlet](https://padlet.com/thoward45/l2gw74t9ppvywm9i). 

*You will need to sign in using your university account credentials.

The next page provides some guidance on what you need to submit by the end of week 3 and how to do it properly.

<p align="center">
  <a href="https://github.com/tom-howard/fyger/wiki/Creating-a-Robot">&#8592; Creating a Robot</a> |
  <a href="https://github.com/tom-howard/fyger/wiki/Submission-Guidelines">Submission Guidelines &#8594;</a>
</p>