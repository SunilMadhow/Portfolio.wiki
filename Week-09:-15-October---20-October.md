# Monday
On Monday, I started working on clarifying the Board.py file from slushengine. In order to understand it, I had to look up how to read hexadecimal, refresh myself on binary numbers, learn about bitwise operators, briefly google SPI, and read extensively on I2C. I was also surprised by how bitwise operators were used in the context of the program, and had them explained to me by Paul (the use of XOR to switch a bit was pretty cool!) 

![](https://cdn.sparkfun.com/r/600-600/assets/learn_tutorials/2/1/0/hex_digits_02.png)
_hex is cool!_

# Tuesday
On Tuesday, I finished commenting the Board.py file. After having `setIOState()` explained to me, I was able to move through the rest of the file relatively quickly, commenting as needed. I had to look at documentation for `smbus2` to figure out exactly what was happening (with start signals, etc.). I learned a lot while doing this, and saw the actual point of bitwise operators and binary for the first time. I was confused about the distinction between "address" and "register," but this was an easy point to clarify.  

![](https://cdn.sparkfun.com/assets/6/4/7/1/e/51ae0000ce395f645d000000.png)
_The I2C protocol showing all how the master controls the timing_

# Wednesday - Thursday
On Wednesday, we worked on commenting the examples in the Slush engine. These were already fairly well documented, but we added a few comments. The examples were about controlling the slush engine based on a switch. I learned about NC vs NO switches. On Thursday, we commented different examples,but these were also fairly clear already. 

# Friday
We started Friday by clearing out the setup in P-3, and dispersing the projects across it. I've been assigned to the Kundts Tube. I just spent the time we weren't moving tables around familiarizing myself with the objectives of the project, and what needed to be done. It seems like the hardware needs to change substantially, and the code needs to be converted into Python. Henry and I will probably either start small, with making the UI, or go straight into changing the hardware. 