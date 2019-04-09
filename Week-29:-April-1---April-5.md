# Monday
Monday we started lengthening cables on the light mixing project. We flipped over the frame so that we could have access to the gimble, and brought over soldering materials. On a piece of paper (to protect the surface of the project!) we lengthened the motor cables. We both soldered at once, which as logistically complicated but definitely more efficient.  Over the course of the week, whenever we ran out of things to do, we returned to light mixing to lengthen all the others, like sensor wires, LED leads, etc. 

# Tuesday
We had a few ideas to make the tube more baby-proof. One of our ideas for keeping the user from pressing multiple buttons before an action completed was to have a global variable and check and set it according to whether we wanted to allow the tube to start a new action. The problem, though, was that before the variable was reset at the end of a given function, a new one could have been started. The solution was to thread every one of these functions, so that we can continuously check whether a new action should be allowed. This made the tube much harder to break. We also made a bunch of other miscellaneous changes (e.g. stopping a song from playing while the tube is moving, etc.) We showed Shaeer the status of the project, and he made a couple suggestions: that we make the UI bigger and easier to read, and that we fix an issue where the seal motor would spontaneously change step-size without a change in the code. 
Here's an example of the threading we did.


    ` def attempt_reset(self):`

        `        if self.ready:`

            `            r = Thread(target = self.reset)`

            `            r.start()`

`# Wednesday
Shaeer told me that we should try to get the panels onto the project as soon as possible, and to recruit a machine-shop student to help fit them. I found Aaron, who came over to measure the sides of the table. He said that he didn't need help, so I went around to help with random tasks (screw sorting, measuring something for the kinetic maze). I came in for a couple minutes after school, and Henry had implemented Shaeer's aesthetic changes.

# Thursday - Friday
We helped Aaron to disconnect the table top from the frame. The frame needed to be adjusted because it was skewed out of tolerance. First I helped him unscrew the wood screws, and then, with the help of __JACK PEARSON__ we lifted it and inserted pieces of wood that we got from behind the machine shop to keep it elevated. The wiring was kept intact. We worked more on the light mixing cables that remained in our spare time. 

