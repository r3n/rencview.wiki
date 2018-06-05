Imports

On today's systems the files for OpenGL are included in the OS already, so no additional files will have to be distributed to support of the View solution chosen.

However the REN-C program must be aware of the solution and this means that the files must be compiled in the runtime. (I mean the REN-C/REBOL console/View here).

Like the imports in C done like on [this project](http://duriansoftware.com/joe/An-intro-to-modern-OpenGL.-Chapter-2:-Hello-World:-The-Slideshow.html):

```
#include <stdlib.h>
#include <GL/glew.h>
#ifdef __APPLE__
#  include <GLUT/glut.h>
#else
#  include <GL/glut.h>
#endif
```

these must be added to the make file that is fed to the compiler.

Added to a file m_imports.c (m = module).
(Perhaps better rename this to imports_view_opengl.c or imports_module_view_opengl.c )
