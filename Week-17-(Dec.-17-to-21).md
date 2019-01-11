# Monday
We kept troubleshooting the function generator. We tried looking at the values were sending to it via SPI, and the values it was outputting with a logic analyzer and oscilloscope respectively. We saw that good values were being sent out, and initially the output looked okay, but then it flatlined. We saw the start byte we were expecting to, followed by a number according to the frequency we wanted to send.

# Tuesday
Miles discovered that we were simply not exiting the mode for sending the desired frequency. We did, and it worked! Henry and I wrote Mary had a Little Lamb as a (not particularly frontier-breaking) experiment, and are thinking about triggering it as an 'easter egg' in he finished project. We tested the volume and it still wasn't working.

# Wednesday
And then we began trying to get volume to work. We experimented with the code, writing to `range(0, 21)` to make sure that we were hitting it regardless of the port. We also tried accessing Miles' code in different ways, for example using multiple `write_spi_byte()`s instead of `write_data_list()`. We weren't sure that it was equivalent to what we saw when we looked at the Arduino code. `send_vol()` should be a very simple function though, so there's only so much room for error in the code.

# Thursday
We decided to focus on troubleshooting the hardware, since it seemed like the code was probably fine. First we ensured that everything was correctly wired according to the schematics of the digital potentiometer and the MIB. Then we hooked up an oscilloscope to the digital potentiometer, and saw that no signal was going through it. But it was cool to learn about how to use an oscilloscope. 

# Friday
Tried more miscellaneous troubleshooting. Print statements in various places, etc. We got kind of freaked out that `i2cdetect -y 1` wasn't showing our device, befre it was explained to us that that command only works when hooked upvia i2c directly into the board, not through the cyprus-->MIB. 