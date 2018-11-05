# Monday
absent

# Tuesday 
We worked on getting the seal to work. We were clearly able to get a signal to it, but it was very jittery. We know we need to close the acryllic to make the rubber expand and seal the tube, but aren't managing to do this. I also did a pretty rough calculation of steps/unit length so that wqe could represent tube_length in terms of how long the tube is in inches instead of in some unknown stepper unit. We empirically solved for the real-world value kind of sloppily, so we'll probably redo this, but for now it is a decent representation of the quantity which actually matters in the physical context. We thought about adding a graphic to show the standing wave to the GUI if we ever actually get anything working.

# Wednessday
Since we were stuck with the sealer, we decided to try to get the sound working. It turned out that the circuit was a complete enigma though, and we had no clue what we were supposed to do. We used a diagram of the MIB to try to rig it up but it didn't work at all. We spent the day rewiring indiscriminately to no  avail. 

![This is the bane of our existence](https://cdn.sparkfun.com/assets/learn_tutorials/1/9/0/thumb.jpg)
_The bane of our existence_

# Thursday
We looked at Emmi and Anjali's project in order to get a better idea of how to wire the Function Generator and Amp. Their setup is slightly different to ours, because they have two speakers and their amp has a built in signal attenuator, but we were able to get a slightly better understanding about how the system comes together. We also looked at their repo to see an example of they use the speaker.py file and `Amp()` class. We emulated this to the best of our ability, but we still weren't generating sound. This is probably a hardware problem.

# Friday
Absent