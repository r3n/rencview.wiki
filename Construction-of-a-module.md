So compiling Ren-C added to the list of tiny successes.

Now it is time to review how to extend Ren-C with the capability to do some graphics work.

If the OpenGL drivers are present in the system we need to talk to them inside the module.

(Note: I am struggling a bit on this.)
If the module is a .reb script how do we do this?
If the module is a compiled unit, how to tie the knot to Ren-C?

How did R2 go about the trick. Know R2 used AGG.

In the repo there is an Atronix (Shixin Zeng, https://github.com/zsx ) clone that is said still has some code for this in it.

Back to find and study that. 

If the OpenGL depends on the drivers on the video card, perhaps going via OpenGL is not the best option after all and using the OS preference (Direct3D11 on Win and Metal on macOS) will be better, letting the OS care about installed drivers/graphics cards.

If you have thoughts about this and like to share them.. go ahead, please be my guest.