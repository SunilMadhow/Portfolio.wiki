# Monday
I was absent on Monday

# Tuesday
We worked on getting the arm to be able to move the ball from one tower to another on its own. This involved empirically finding which location corresponded well to each tower, and extensive troubleshooting of the `auto()` function. We also had to make a new button that reset the arm, because we learned that the start/stop button is for beginning the automation. 

# Wednesday
We encountered a bug while working on automation, where the raising and lowering of the arm wouldn't happen until we called `setArmPosition()`. To troubleshoot this, we imported time and associated a time with each action (with print statements), and discovered that the Raspberry PI thought it was raising and lowering, but wasn't. This was highly perplexing, and after the entire period we still couldn't find an answer (though we recruited Paul to that end)

# Thursday
We still haven't figured out the issue, but think it might have something to do with Slush's `waitMoveFinish()` function. 

# Friday
We worked on the issue some more, and finally gave up on it. Doug says its something with the hardware (or at least source code) of Slush, as Emmy and Anjali were having the same problem. I started working on transferring our setup to one of the new frameworks. The wiring was much more clear to me when this was done (where power is coming from, etc.). We also messed around a bit with odrive, which is awesome.

_The new setup for the robotic arm. Rewiring it more simply gave me a better understanding of each component’s function_
![The new setup for the assembled arm](https://github.com/SunilMadhow/Portfolio/blob/master/image.jpg)