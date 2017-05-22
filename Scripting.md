There are some very basic guidelines to scripting.
1. The first line **HAS** to be name-(what you want the GUI to show the script being). For example, if I made a script called test.txt and I wanted the game to call it "Test Script", I would have the first line be "name-Test Script".
2. Any console command can be run, how ever C# commands cannot be run.

For example, here is a script that shows up as "Portal Radio", which creates an mesh, adds a rigid body and adds a sound file:

    name-Portal Radio
    create portalradio/model.obj 0 10 0 1 1 1 portalradio 0
    add_comp portalradio rigidbody
    add_sound portalradio portal-radio.wav