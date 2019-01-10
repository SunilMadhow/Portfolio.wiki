# Monday - Tuesday
In order to compare the waveform from the i2c transfer, we connected an arduino mega to the tube, and uploaded the old C code onto it. It took a bunch of troubleshooting to get the code to execute properly, as there are a bunch of files that have to work together, but Ken (who worked on the project extensively) was able to do it. When we got everything properly connected, we connected a logic analyzer to the SCL and SDA lines, and saw what we expected to: a steady clock pulse before each transaction, and an encoded value between 0-63. We took a photo of these, planning to compare them with whatever waves we see when trying to use the pi.

_the waves we got over SDA and SCL on Arduino. Ignore the handsome devils in the background_
![](https://github.com/SunilMadhow/Portfolio/blob/master/EF057A3D-ADDA-4B3E-8B0E-D4EBDB04FC90.jpeg)
# Wednesday
We reconnected the pi to the Kundt's tube. When we ran a program to do the same test as we'd used on the Arduino (2 secdonds full vol, 2 seconds mute), we saw that there were no signals passing over the SDA and SCL lines. We checked our wiring to make sure it wasn't a problem with our hookup (not accidentally connected to ground or something), but it was all correct. 

# Thursday
I put print statements throughout the `Cyprus_Commands_RPI.py` file, to help trace through the file and make sure we were accessing every function in the correct order and way. Everything looked as it should, which led me to believe it was either a problem with one of the low-level commands like `write_i2c_daya_byteI()`, which interestingly calls `spi_write_word()` (unlikely), or with our use of the file. I know that the Cyprus chi[ uses SPI to interface through the MIB, so I'm pretty convinced the Cyprus file is correct.

_some of the prints we used_
![](https://github.com/SunilMadhow/Portfolio/blob/master/FDE4200E-4E86-44A6-A959-C4A65C619B58.jpeg)