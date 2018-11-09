# Monday 

# Tuesday

# wednessday

# Thursday

# Friday
After running numerous pieces of example code, in addition to our own very simple test code, it seems that the `seal_motor` is broken. In troubleshooting, we messed with the hold current, because it seemed like the seal was bouncing out after going in, but that didn't help. We ran code on external motors as well as inside, and the results were very different. `simple_move.py` from the Slush examples showed that two other motors (the piston and the external motor) work perfectly, but the seal struggles to move more than half a revolution. We'll probably have to replace the motor.