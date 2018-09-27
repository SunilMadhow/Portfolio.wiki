# Monday
I was absent on Monday

# Tuesday
We worked on getting the arm to be able to move the ball from one tower to another on its own. This involved empirically finding which location corresponded well to each tower, and extensive troubleshooting of the `auto()` function. We also had to make a new button that reset the arm, because we learned that the start/stop button is for beginning the automation. 
# Wednesday
We encountered a bug while working on automation, where the raising and lowering of the arm wouldn't happen until we called `setArmPosition()`. To troubleshoot this, we imported time and associated a time with each action (with print statements), and discovered that the Raspberry PI thought it was raising and lowering, but wasn't. This was highly perplexing, and after the entire period we still couldn't find an answer (though we recruited Paul to that end)

# Thursday
We still haven't figured out the issue, but think it has something to do with Slush's `waitMoveFinish()` function. 

# Friday