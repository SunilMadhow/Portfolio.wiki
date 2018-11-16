# Monday 
Messed around with trying to get the amp to work some more. We're not getting any explicit errors while trying to use the function generator, but we're not generating any frequency. We think this probably ahs to do with the wiring of our I2C connector, but the diagram Molly gave us doesn't give the specific locations of every wire. The SPI is a very simple connection, so we think that this is probably correct, but have no way to test this. 

![](https://github.com/hurschel/Portfolio/wiki/images/speaker_schematic.JPG)
_the schematic we followed in assembling the speaker system_
# Tuesday
We decided to go back to troubleshooting the seal, because we were totally stuck on the FG. We replaced the button for toggling the seal with a slider, just so it would be easier to see what was happening. We discovered that even though the seal was barely moving in the `x` direction, the motor was definitely rotating in the net right direction. The problem was that it was so jittery that it seemed to not be moving at all and just making noise

# Wednesday
We didn't get much done on Wednesday. We began to suspect that the problem was mechanical, but weren't even sure how the mechanical aspect of the project worked. There're also some clear and externally visible hardware problems that we'll have to open the Kundt's tube up to fix. For example, the axles that extend to the end of the piston are crooked.

# Thursday
We began messing with external motors, because we started to suspect that the `seal_motor` was broken. We found an KL17H247 stepper motor, which was very similar to the KL27H249 in the project. We found that it was easily controllable externally. To eliminate the possibility that the Slush Engine's port was broken, we swapped the connections. The results were the same. Unless there's some physical barrier to the motor inside the project (unlikely, because this worked for the developers of the project when they were using Arduino).

# Friday
After running numerous pieces of example code, in addition to our own very simple test code, it seems that the `seal_motor` is broken. In troubleshooting, we messed with the hold current, because it seemed like the seal was bouncing out after going in, but that didn't help. We ran code on external motors as well as inside, and the results were very different. `simple_move.py` from the Slush examples showed that two other motors (the piston and the external motor) work perfectly, but the seal struggles to move more than half a revolution. We'll have to replace the motor!