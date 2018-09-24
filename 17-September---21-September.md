Note: I had been doing Tuesday - Monday on my previous portfolios instead of Monday to Friday. Since I'm changing to the latter now, Monday is duplicated between this and the previous entry.

## Monday
We spent Monday working on the code for the Robotic Arm, which involved significant changes to paths within files, and trying to determine which directories where properly updated. We learned about the include function in Python, which allows you to import from other directories. Navigating the files and troubleshooting gave me a really good idea of how full projects are organized, with reusable assets in an external folder, and just the python and Kivy file in the main directory. This helps eliminate redundance between projects.

## Tuesday 
We worked on getting the magnet on the arm to work. For awhile, the magnet wouldn't turn on at all. This turned out to be a hardware problem, which was easily amended. We then realized, however, that the magnet would remain on even if we terminated the program, which led to it getting very hot. For this reason, we added a line to turn it off when the program is exited. We hadn't realized that the correct button to close the button was the 'x' instead of the escape key until we made this modification.

## Wednesday - Thursday
We worked on getting the movement of the arm to be more smooth. In Stepper, we empirically determined that the variables to change to this end were `micro_steps` and `steps_per_unit`. We are not exactly sure what exactly these denote, and found the documentation for the slush engine insufficient. However, we eventually found a combination of these that led to  very smooth action of the arm. We also set up the air to work with all the robotic arms across the room. 


## Friday
We worked on getting the piston to actuate. After connecting the air, we were still encountering issues. This was due to a line in the `toggle_arm()` function that would reset micro steps. We found that removing this fixed the issue, but didn't know why. One problem we encountered was that if we lowered to the arm to the ball, and turned on the magnet, it wasn't strong enough to pick it up. The only solution we could think of was filing down the plastic housing of the magnet, since PWM was already at maximum.


### Goals
_One of my goals for next week is understanding the wiring for this main board, because as of now I have no clue what controls what, leading to confusion while coding_
![My goal for next week is to understand the wiring of the arm better](https://github.com/SunilMadhow/Portfolio/blob/master/IMG_2239.JPG)