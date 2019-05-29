I spent my senior year on the programming team working mainly on two projects: Kundt’s Tube and Light Mixing. At the beginning of the year, we got acquainted with python, raspberry pi, and kivy. Compared to how much I learned about these topics ‘on the job,’ the amount of material in these opening weeks was insignificant. However, they were very useful for formalizing and codifying our group’s preexisting understanding of computer science in a python context (use pep 8 format, etc.)

# The Kundts Tube
The most significant aspects of our work on the Kundt’s tube were the sound, the motors, and the GUI. We had trouble with all of the above at some point or another.

## The Sound
We play sound by writing to a function generator via SPI and to a digital potentiometer by I2C. Getting these protocols to work properly with the Cypress chip was not easy: it took a solid month’s work with Miles (the Cypress daddy) to finally get a good sound setup. I came away from this experience with  new understandings of communication protocols, and the processes for troubleshooting wacky signal problems. Using the logic analyzer to view the outputs of every pin *at different points in the circuit* helped me learn to visualize circuitry, and the transfer of information along a single bus. When we had the rest of the project completed, we decided to experiment with reading midi files into the Kundt’s Tube. This was extremely simple. We converted every note of melody into a frequency and sent them in order followed by an appropriate delay. We selected discriminatingly from the curated midi files available from the Air Guitar repo, and were happy with the results.

## The Motors 
Getting the motors to work was probably the least complicated part of the process. In a Python shell, it was as simple as calling the `go_to_position()` function. Inside of `main.py`, it became a question of keeping current position updated with our GUI, which I’ll discuss below. After disassembling and reassembling the Kundt’s Tube a couple times so that we could adjust the sensor on the seal, we had a pretty functional version of the motor code. 

## The GUI
The sharp vicissitudes of fortune that we endured throughout our relationship with Kivy render a full account of our noteworthy problems outside the scope of this portfolio (or, indeed, my memory). Conceptually, however, we faced two challenges:
* That of keeping variables updated between the kivy code and the python code
* That of ‘child proofing’ our GUI against the caprice of the user

The former was a simple matter of staying organized with our variables by storing slider values as instance variables within our python code. This let us manipulate values, and then check that they hadn’t changed before executing whatever function the user chose. 
The latter consideration was more difficult to address. We tried things such as freezing the program while the mechanisms worked, restricting user input under certain circumstances, and queueing up actions to be executed by a seperate button press. We eventually landed on a system where all actions occur in their own thread, and mechanical operations (read: slider) did not freeze user input during action.


The Kundt’s tube taught me how hard it can be to make a (seemingly) simple system work in a foolproof and smooth way.

# Light Mixing
6 motors, 3 knobs, 3 analog joysticks, 3 leds. We never got a fully assembled version of the final product, but succeeded in using every aspect independently at some point. We began controling a single gimble with a USB joystick through pygame. This only tooks us about three periods. Using the larger Slush engine to control six motors, though, was much more problematic -- Mr. Harlow discovered that it was poorly designed and had to show us how to configure the registers so that it worked. PWMing the LEDs was straightforward also: we ended up using the EaseLib library on github. Using the IO to control the motors and the leds has been the hardest part so far. There is a lot of noise from the analog peripherals, and we had to normalize the data to allow significant cushioning because of this. Currently, the entire project is in a state of flux: we can have all of the x-axis motors on the gimble working with the joysticks and lights, but when we add more, it breaks. 

***

We still need to document our code for both projects so that future programmers will be able to troubleshoot the bugs that remain (especially for Light Mixing). We will also probably try to restructure our code so it can be more easily interpreted (Kundt’s Tube is especially convoluted currently).

As a programmer this year, I learned a lot about how to write code with specific hardware in mind. Though I learned a bit about programming (GUI making, threads, etc), where I made real strides was in taking my computer knowledge outside of the totally sterilized environment of a traditional computer science class to create something that *actually does something*. That’s pretty cool. 
