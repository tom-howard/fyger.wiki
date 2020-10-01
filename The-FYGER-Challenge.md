## Contents
1. <a href="#overview">The Challenge (an Overview)</a>
    1. <a href="#rules">The Rules</a>
    1. <a href="#scoring">Scoring</a>
    1. <a href="#design">Design Considerations</a>
1. <a href="#planning">Planning and Working as a Team</a>
    1. <a href="#test_plan">Designing a Test Plan</a>

And now for the labs themselves...

Over the course of the [three FYGER lab sessions](Home#The-Lab-Sessions) you will work together **in your tutor groups** to develop a robot to compete in an _obstacle avoidance challenge_ using Webots.  The challenge is introduced in more detail below.  At the end of the third lab session you will submit a robot (as a `.proto` file) and some python code to control it (as a `.py` file), more on this [later](Submission-Guidelines).  We (or, more specifically, me - Tom Howard - aka "the Judge") will then run the competition remotely on a Diamond Computer Room 3 PC and rank each of your group submissions based the time taken to cross the finish line!  We will publish the results as a league table on Blackboard and will also provide you each with a video of your robot completing the challenge.

<a name="overview" />

## The Challenge (an Overview)

The challenge is to develop and program a robot to race down a 1x8m track and be the quickest to cross the finish line.  The arena, however, is scattered with obstacles, and so you will need to program your robot with robust obstacle avoidance capabilities so as to navigate around the obstacles and over the finish line successfully.  

The actual configuration of the final arena will not be revealed until after you have submitted your robot and controller at the end of lab session 3.  So that you know roughly what to expect, your robot will be faced with an arena something along the lines of that illustrated in the figure below, but please note that this is just to illustrate the nature of the task and the final track _will_ be different to this, so you will need to develop a robust navigation behavior to ensure that your robot can succeed in an unknown environment!

![Example webots arena 1](figures/example_arena_1.png)

The example arena shown above is actually provided to you in the `\fyger\worlds\` folder that you should have already downloaded, to give you something to practice with.  See [here](Example-World-Files) for further details. 

<a name="rules" />

#### The Rules
* Your robot must complete the challenge in **2 minutes or less**.
* Your robot cannot touch any obstacles or the corridor walls along the way (penalty points will be incurred if it does)

There are also some additional rules relating to how you develop or modify your robot:
* The **size** of your robot must not exceed 200mm in any direction 
* You can't set a maximum wheel velocity greater than 10rad/s
* The robot that you develop **must** be a wheeled robot and must contact the floor at all times. _You cannot submit a flying robot!_

<a name="scoring" />

#### Scoring
There are 30 points available in total for this challenge:

| Criteria | Points | Notes |
| :--- | :---: | :--- |
| An "out-of-the-box" submission | 0-5 | For submitting your robot and controller files according to the [submission guidelines](Submission-Guidelines). |
| Progress along the track | 0-10 | Your robots progress will be measured using the distance markers printed on the arena floor at 10% increments.  Points will be awarded at these increments only (i.e. no fractional points), and the **whole** of your robot must have crossed the progress marker in order to be awarded the associated percentage of the total available points. |
| Finish time (2 minutes maximum) | 0-5 | Points will be awarded on a linear scale ranging from 0 points for 2 minutes or longer, to maximum points for a finish time of 30 seconds or less (fractional points available). |
| An incident free run | 5 (or less) | If your robot completes the challenge (or the two minutes elapses) without it making contact with any of the arena walls or obstacles then you will be awarded the maximum points here.  Points will be deducted for each wall/obstacle touch to a minimum of 0 (i.e. the minimum you can get here is 0, no negative points).  **Your robot must at least cross the start line to be eligible for these points!** |
| Parking | 5 | If your robot passes the finish line and "parks" in the stop zone that is the same colour as its body (red, green or blue) then you will be awarded the full points here.  If not, then you get 0 for this one. |
| **Total** | **30** |  |

<a name="design" />

#### Design Considerations

The [next page](Creating-a-Robot) will give you some guidance on how to stat developing your robot (or working from a template that we have provided).  When defining your robot and its sensors you should consider the following regarding the arena and the obstacles within it:
* "Wooden Panels" (walls) will always be 140mm high and 20mm thick, but may vary in length.
* Any coloured objects (boxes, cubes, cylinders) will always be at least 100m tall.

<a name="planning" />

## Planning and Working as a Team

This lab will be performed remotely, and so part of the challenge here will be to work out how best to work together amongst your tutor groups.  As a starting point, we have created an individual online area for each tutor group on Blackboard, which you should all be able to access via the EEE126 course page under The Labs > FYGER > Group Workspaces (or click [here](https://vle.shef.ac.uk/webapps/blackboard/content/listContentEditable.jsp?content_id=_4769585_1&course_id=_90606_1))*.  This provides you with an online environment which is shared only amongst you and the other members of your tutor group, and gives you access to a shared discussion board and a place to exchange files and communicate with one another via email.  In addition to this, you can also create Blackboard Collaborate sessions (virtual classroom/meeting spaces) allowing you to meet virtually amongst your groups, video chat, screen share and work on the FYGER challenge together.   

> _*Don't see your group workspace on the link above?_  Fill in [this google form](https://forms.gle/9NqNJUyQb1Po8g5h7) and we'll get it sorted for you (University sign-in required).

These spaces have been set up to help you communicate and work together throughout these lab sessions, but you are of course free to use whatever other meeting/collaboration tools that you want to!  At the very least, you can use this space to make initial contact with the rest of your team, exchange contact details (if you haven't already) and decide how you'd all prefer to communicate moving forward.  It's up to you!

If you can't see your group space on Blackboard, or have been put with the wrong team then please let the lab leader know as soon as you can! 

<a name="test_plan" />

#### Designing a Test Plan

When engineers approach a challenge, they first need to look at what the individual sub-tasks are, and decide on a method to complete them. There are several tasks to be performed during this lab, and it is up to you how you distribute them within your team. Ensure that you share the workload fairly, and play to your team's strengths!

Each of the sub-tasks should have a way of measuring success – _how do you know if the subtask has been completed?_ _What tests will you create to check that the sub-task is successful?_ This is all part of the engineering **"design cycle"** – after defining the problem that needs to be solved, engineers separate out a big challenge into smaller steps and work out how they will approach each smaller operation. Each individual operation needs to be measurably successful, so that when the smaller sections are combined and an optimal solution is reached. The design _cycle_ is _cyclic_ because engineers iterate through successive potential solutions until they find one that fully meets all of their criteria.

The next step is to start developing your robot!...

<p align="center">
  <a href="Pre-Lab-Exercises">&#8592; Pre-Lab Exercises</a> |
  <a href="Creating-a-Robot">Creating a Robot &#8594;</a>
</p>