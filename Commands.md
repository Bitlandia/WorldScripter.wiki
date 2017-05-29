Here is a list of all the commands you can use in the console or in your scripts, and how to use them. For where to put files, and what types of file to use, see [[Paths and Files|Paths and Files]]. Some commands may only work in the latest commit.
# All inputs
## create
create (primitive or path to obj file) (x) (y) (z) (scalex) (scaley) (scalez) (name) [(only if mesh) skin depth]

Creates an object. If your are using a .obj mesh, you should try 0 on skin depth first, then start from 0.01 and up.
## create_raycast
create_raycast (primitive or path to obj file) (scalex) (scaley) (scalez) (name) [(only if mesh) skin depth]

Creates an object where the camera is looking. If your are using a .obj mesh, you should try 0 on skin depth first, then start from 0.01 and up.
## list
list takes no arguments.

List takes all objects and their locations, and prints them to the console.
## color
color (name of obj) (r) (g) (b)

Colors an object.
## destroy
destroy (name of obj)

Destroys an object.
## echo
echo (string)

Prints a string to console.
## run
run (script path)

Runs a script.
## rotate
rotate (name of object) (x) (y) (z)

Rotates an object.
## scale
scale (name of object) (x) (y) (z)

Rotates an object.
## add_texture
add_texture (name of object) (path to texture)

Adds a texture to an object.
## del_texture
del_texture (name of object)

Removes a texture from an object.
## add_comp
add_texture (name of object) (name of component)

Adds a component (ex: rigidbody) to an object.
## del_comp
del_comp (name of object) (name of component)

Removes a component from an object.
## add_sound
add_sound (name of object) (path to sound)

Adds a sound to an object.
## del_sound
del_sound (name of object)

Removes a sound from an object.
## clear
clear takes no arguments.

Clears all objects in the map.
## add_particle
add_particle (name of object) (path to texture)

Adds a particle to an object.
## add_button
add_button (name of object) (command, can have spaces) or add_button (name of object) (command1,command2,command3,...)

Makes an object trigger a command or commands when E is pressed on it.
## del_button
del_button (name of object)

Makes an object no longer be a button
## add_sound_local
add_sound_local (path to sound)

Makes the player play a sound.
# Button Only
## self_destruct
self_destruct takes no arguments.

Destroys the object the button was triggered on.
## replace_with
replace_with (primitive or path to obj file) [(only if mesh) skin depth]

Replaces an object with a different object.