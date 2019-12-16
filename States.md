## States and how to use them

We use states in order to control the robot in autonomous. Each state is a method, and the methods run one after another in a specified list. Each state has a name and function. When a state reaches the end or an event is triggered within the state, it "pops" to the next state in the list.

For example, we can tell the robot to move forward 300, turn 90, collect a brick, forward 800, and spit it out:

``` java
{"init", "forward", "turn", "collect", "forward", "out"};
{0,      300,       90,     0,         800,       0};
```

The first list calls the states by name, and the second list specifies the input for each corresponding state. I spaced the second table out to show the correlation clearer.

There are actually three lists. The states, the arguments, and a third table specifying if there is an argument. The third is kinda counter intuitive but it made programming each state easier.

``` java
// an example
public String[] states = new String[]{"init", "collect", "strafeTo", "rest"};
private double[] args = new double[]{0, 0, 500, 0};
private boolean[] isArgs = new boolean[]{false, true, true, false};
```

## List of states

* rest
  * used at the end of autonomous. turns off motors.

* init
  * initializes global x, y, and angle. resets encoder.

* forward
  * moves forward (+) or backward (-) the specified amount.
  * takes an amount of clicks as parameter, can be negative

* forwardTo
  * moves to specified global y position
  * takes y coordinate as parameter

* turn
  * turns the specified number of degrees
  * takes number of degrees as parameter

* strafeLeft
* strafeRight

* strafe
  * moves left (+) or right (-) the specified amount.
  * takes an amount of clicks as parameter, can be negative

* strafeTo
  * moves to specified global x position
  * takes x coordinate as parameter

* seek
  * method used to find a skystone
  * uses vuforia

* collect
  * method used to collect a stone
  * forward, collectors on until distance sensor triggered

* out
  * used to spit out a block, reverses collectors

* lift
  * moves scissor lift
  * what the heck is it doing rn gotta fix that


## Stuff to fix

* get rid of strafeleft and straferight, replace with strafe
* collect and seek, need args? remove
* scissor lift method

December 15, 2019
Carlo Mehegan


