# javax.microedition.khronos.egl.EGL10
## Description

This interface defines the standard OpenGL ES definitions and methods.
To initialize a display, {@link #eglGetDisplay\(Object)} must be called
where the {@link Object} is an instance of
{@link javax.microedition.lcdui.Display}.
OpenGL ES is utilized by calling
{@link #eglCreateWindowSurface\(EGLDisplay, EGLConfig, Object, int\[]). The
{@link Object} parameter in this call represents a native surface to draw
onto. In this case, it is an instance of
{@link javax.microedition.lcdui.Graphics}.
## Fields
## Methods
## Inheritance
