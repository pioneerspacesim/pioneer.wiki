## I'm getting "ARB_vertex_buffer_object not supported" error on startup
Your graphics card should support at least OpenGL 1.5 to run Pioneer in Legacy (non-shaders) mode. If your hardware is not hopelessly old, it could be just that the drivers supplied with your operating system are out of date.
* [Nvidia](www.nvidia.com/Drivers)
* [AMD (ATI)](http://support.amd.com/us/gpudownload/Pages/index.aspx)
* [Intel](http://downloadcenter.intel.com/)

## I'm getting graphical issues, such as wrong textures on the intro screen
Try turning off "Use shaders" in the options screen. Try updating your drivers.

## The game freezes at the intro screen
If you cannot start the game at all, edit the configuration file and change value DisableShaders to 1.

## My joystick is "drifting"
The game has a deadzone setting, but it is only accessible through the configuration file. Open config.ini and raise the JoystickDeadzone value.

## Where is the configuration file?
On Windows, config.ini is found under My Documents/Pioneer/.

On Linux, it is found under /home/your_username/.pioneer.

## I'm getting poor performance
The heaviest part of the game is planetary terrain generation. Turn down the "Detail distance" and "Fractal detail" settings, they have the most impact for performance.

## The game is frozen after loading a save
It's just paused :)

## I've enabled anti-aliasing in the config file, but it does not work
Make sure the AA settings are not overridden by your graphics card settings, on NVidia AA should be set to "application controlled" mode.