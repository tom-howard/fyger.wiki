Want to see what your robot sees?  There are a number of ways (in Webots) to view/analyse the data that is being measured by your robot's sensors in real-time (while a simulation is running).  This is useful for understanding what your robot can "see" within its environment, and so that _you_ can understand how to program your Python controllers to act appropriately based on the data that is obtained.

Here are some tips and tools that you might find useful.

<a name="robot_window" />

## Using the robot window

The _"Robot Window"_ in Webots provides a graphical representation of the data obtained by all the sensors on-board your robot.  With a simulation running, double click on your robot and the Robot Window will be displayed in a side-bar to the left-hand side of the screen.

![Illustrating how to access the webots robot window](figures/robot_window.gif)

<a name="py_print" />

## Using the Python `print()` statement

While not really a Webots trick the _print statement_ is available in most programming languages and is a tool that is widely used by developers as a way to see what is going on at a particular point in some code.

You can use the Python `print()` statement at any point in your robot controller in Webots, and the output will be displayed in the console window at the bottom of the screen.  Have a go with some of the examples that follow.

A simple print statement is constructed as follows.  This could be placed on a new line in your code after all your robot setup code (before your main loop), to indicate that everything has been set up correctly (i.e. without any errors).  The `print()` statement requires a string as an input, so make sure everything you type inside the brackets is within quotation marks (`" "`).
```python
print("Hello. I am your robot and I'm ready to go.")
``` 
![using the print statement, example 1](figures/print1.gif)  

You can also include _variables_ in your print statements.  You can do this by using the `format()` method, which is available on any python string. 
```python
robot_name = robot.getName()
print("Hello. I am your robot, {}, and I'm ready to go.".format(robot_name))
```
![using the print statement, example 2](figures/print2.gif)  

Here, the `format()` method looks for a `"{}"` in your string and replaces it with the variable `robot_name`.

To make this even more concise, you could even achieve the same thing like this:
```python
print("Hello. I am your robot, {}, and I'm ready to go.".format(robot.getName()))
```

Print statements can therefore be handy to use within your main control loop to display data from your sensors.  Assuming, that you have two distance sensors on your robot, which you have called `ds0` and `ds1`, and you have enabled them as follows:

```python
ds0 = robot.getDistanceSensor("ds0")
ds1 = robot.getDistanceSensor("ds1")
ds0.enable(timestep)
ds1.enable(timestep)
```

You could print the distance sensor values to the console using the print statement within your main loop as follows: 
```python
print("ds0 = {}, ds1 = {}.".format(ds0.getValue(), ds1.getValue()))
```
![using the print statement to show distance sensor values (example 3)](figures/print3.gif)  

Because this is in the main loop, the print statement will execute on every loop iteration, which is pretty fast and may be a bit too quick to digest!  You may therefore want to implement some sort of counter and an `if` statement, so as to only print to the console every so often:
```python
counter = 0
# Main loop:
while robot.step(timestep) != -1:
    counter = counter + 1
    if counter >= 10:
        print("ds0 = {}, ds1 = {}.".format(ds0.getValue(), ds1.getValue()))
        counter = 0
``` 
![using the print statement within a conditional wait block (example 4)](figures/print4.gif)  

Here, on each loop iteration the counter is incremented by 1, and then only when this is greater than or equal to 10 will the print statement execute.  Once this condition is met, the counter is also reset back to zero and the process starts again.

Finally, you can neaten up your print statements by using _format specifications_.  The following, for instance, will always print the distance sensor values from sensor `ds0` to 3 decimal places, and the distance sensor values from sensor `ds1` to 1 decimal place:
```python
print("ds0 = {:.3f}, ds1 = {:.1f}.".format(ds0.getValue(), ds1.getValue()))
```
![using format specifiers on strings within the print statement (example 5)](figures/print5.gif)  

You can read more about using strings in Python [here](https://docs.python.org/3.7/library/string.html#module-string), and more about format strings in particular [here](https://docs.python.org/3.7/library/string.html#format-string-syntax).  