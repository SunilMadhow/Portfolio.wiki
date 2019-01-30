# Monday
On Monday we kept troubleshooting the problem with spi communication. We asked for a new image from Paul, because Blake suggested that our problem was linked to badly organized files. Paul said it would take about a period to make the new image, so we just looked real' hard at the code to check for dumb errors on our part for the whole day. We didn't find anything off.

# Tuesday
Paul gave us our new image. We went and...procured... peripherals and a monitor so that we could use it without VNC/ssh which wasn't configured. It was really nice to have a well organized image, so we resolved to keep it nice. We cloned our repo, and it still didn't work. But we were able to eliminate many of our hypotheses thanks to the new image (e.g. multiple different versions of same library causing issues, etc.)

# Wednesday
We determined with the help of Mr. Harlow that the problem arose because of conflicting chip selects with the function generator and motors. This all seemed in order. Mr. Harlow pointed out that `spi.openSPI(int)` should take `1` instead of `0`, so we changed this but it didn't solve the problem We logic analyzed the two chip selects to make sure they were both being pulled low at the right time. We also analyzed the data channels. 

# Thursday
Mr Harlow replaced the MIB. Though this didn't get rid of the error message, our program actually ran as intended. We're not sure exactly what step ended up fixing the problem, but it works. Since all relevant functions were now in one directory, we began cleaning up our code and running through the command line to make sure everything works. Some problems were that our function naming was really confusing, and function overloading apparently doesn't exist in python (you use *args instead)

# Friday
Since our project's structure is now changed (separate file for audio, main, etc.), we encountered a couple of small errors that we were able to fix pretty easily. Kivy was lagging a lot, but we discovered that Kivy just lags when we encounter a runtime error. This helped us pinpoint a lot of problems. The piston response to slider movement is very slow, which we tried to fix by increasing the slider speed. We think this made it slightly better, but it didn't solve the problem. We also will have to re-calibrate the home on the seal, because right now it's not going in far enough to create a good seal.