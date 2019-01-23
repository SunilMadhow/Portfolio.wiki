# Monday
We got the audio working! First, we logic analysed the pins going into the ic, and the pins coming out of the Cyprus. We saw that the cyprus was outputting a signal, but nothing was making it to the digital potentiometer. We moved the first connection to the i2c output of the MIB, and still saw nothing. Miles found some problem with the cyprus code that was easily fixable, but didn't fix the whole problem. Miles thought that the problem was likely a faulty connection within the MIB, but our mentor suggested first that we try the other port. And, it turned out that the other port was the correct one. Now it's working, but it doesn't go all the way to mute when we set volume to zero. 

# Tuesday
Since we'd gotten all the parts working independently, we thought we'd integrate them together with the UI now. Previously, we'd had a functioning UI with three sliders, which were successfully controlling the stepper motors. Now when we try to run it, it gives us the error 'SPI communication error; check spi configuration and cables'. We spent the day checking our `main.py` file for any discrepancies from the old version. We'd split the audio, which was previously contained in `main.py` into its own file `audio.py`, but are sure this isn't the issue

# Wednesday
Blake gave us the idea that this is probably an issue with the organization of our files on our pi. We tried using the troubleshooting script: `MotorTesting`, which gave us the same error as our file. This seems plausible, but none of the import statements are creating errors, so I don't see why this would be the issue. We made a new file with _just_ what we needed to create a new stepper, and it gave us the error too. This told us that the issue was definitely not with our code.

# Thursday
We checked the hardware. We mainly wanted to make sure that no cables had come out while we worked on the speaker. All the connections seemed to be in order, but we unplugged and disassembled the hardware unit, and put it together again to ensure that there was no skewed connection or anything. Mr. Harlow told us that there might be an issue with the Slush using up an extra chipselect, and though we found a couple references to chipselects within the Slush code, we didn't know what to change. We doubt this is the problem though, because it's the same library as before, and it worked before.

# Friday
We traced our imports up the file system, and found, unsurprisingly, that the issue was being raised in `Motor.py`. We added a few print statements, and saw that everything was being executed in the order we expected. The if clause that leads to the error clearly has something to do with available chip-selects or something, so maybe it does have to do with the Slush engine using up channels. Who knows!?
