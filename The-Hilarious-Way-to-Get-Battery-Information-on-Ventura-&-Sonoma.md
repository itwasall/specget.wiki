# Goals
Acquire *battery cycle count* and *battery status* information without creating a user on macOS versions 13.x (Ventura) and 14.x (Sonoma)

# The Process
1. Start OS install as usual. This can be from a USB or the recovery partition, doesn't matter.
2. Once OS install is complete, go as far as the "Data & Privacy" screen of macOS setup.
    (If the machine is DEP locked, this will be the "This machine is enrolled to blah blah blah" screen. Again, doesn't matter)
3. Press *control* + *option* + *command* + *c*. This will bring up the "Console" window used for debugging I guess. Crucially it also brings with it a menu bar at the top of the screen.
4. Go to *Help* then *Console Help* from the menu bar. This will bring up the macOS help screen.
5. Back out of *Console Help* by opening the sidebar and selecting *More macOS Help*. 
6. Scroll down to the bottom and click *Resources for your Mac*
7. Find the hyperlink *Find out how to service or repair your Mac.* and click it
8. Find the hyperlink *Open About settings for me* and click it. This will in fact, open the about settings for you.
9. Scroll to the bottom of this page and click *System Report*
10. Get battery information as if you had created a user.