### General info

The volume rendering in BVV is made through creating shaders in [GLSL](https://learnopengl.com/Getting-started/Shaders) (OpenGL Shader Language), wrapped in [JOGL](https://jogamp.org/jogl/www/) (Java wrapper around OpenGL), wrapped in BVV interface.

Shaders code usually consists from two components: vertex shader (.vp) and fragment shader(.fp) ([more on that](https://learnopengl.com/Getting-started/Shaders)). Corresponding code for them is located in [resorces/scene](https://github.com/ekatrukha/BigTrace/tree/main/src/main/resources/scene) folder.
To use them in BVV, there is an interface [Shader](https://github.com/tpietzsch/jogl-minimal/blob/ce777e516afe11c197985fe7b49d4da3ac48be68/src/main/java/tpietzsch/shadergen/Shader.java#L33) that wraps them.

A basic example of a shader with texture used to generate cubes in BVV can be found [here](https://github.com/tpietzsch/jogl-minimal/blob/master/src/main/java/tpietzsch/scene/TexturedUnitCube.java). 

You can pass some info (matrices/vectors in JOGL format, coordinates of rendered vertices) to shader programs and they will do some specified math calculations on GPU. For example, usually, it is the [vertex shader](https://www.khronos.org/opengl/wiki/Vertex_Shader#:~:text=The%20Vertex%20Shader%20is%20the,object%20by%20a%20drawing%20command.&text=There%20must%20be%20a%201,input%20vertices%20to%20output%20vertices.) where calculations of individual coordinates "inside frame of an object" to the coordinates of "scene/projection/rendering" happen (per vertex). So you pass to it world/model transformation matrix and coordinates in the frame of volume/object and it calculates world coordinates, taking into account current position/rotation/scaling of volume/object.
 
Rasterization (final drawing) happens in the [fragment shader](https://www.khronos.org/opengl/wiki/Fragment_Shader#:~:text=A%20Fragment%20Shader%20is%20the,after%20a%20primitive%20is%20rasterized.&text=Fragment%20shaders%20take%20a%20single,a%20single%20fragment%20as%20output.), i.e. this is a program responsible for details of drawing around the current vertex. Here texture mapping occurs and anything else that includes more than one vertex.


At this moment, BigTrace uses two simple shaders: one to draw a point and one to draw a polyline. They are not perfect and there is a lot of space for improvements, but at the current stage they work, so that is that.

### Polyline render

[Polyline class](https://github.com/ekatrukha/BigTrace/blob/main/src/main/java/bigtrace/scene/VisPolyLineSimple.java) uses probably the most simplest [vertex](https://github.com/ekatrukha/BigTrace/blob/main/src/main/resources/scene/simple_color.vp) and [fragment](https://github.com/ekatrukha/BigTrace/blob/main/src/main/resources/scene/simple_color.fp) shaders. In this case we just calculate render coordinates on screen in the vertex shader using input projection matrix (see `uniform mat4 pvm`) and store them in special OpenGL variable `gl_Position`. In the fragment shader using input float vector `uniform vec3 coloring` we just specify render color in the OpenGL variable `fragColor`.

Method `draw` of this class uses OpenGL context provided by BVV for the render and requires a projection/transformation matrix `pvm` (we can also get it from BVV). Then it passes this matrix to the shader for calculations.

In the `init` section we allocate a vertex array (coordinates of each node of a polyline).

In general, rendering 3D polylines in OpenGL is [not so trivial](https://blog.mapbox.com/drawing-antialiased-lines-with-opengl-8766f34192dc). At the current moment polyline's render happens using GL.GL_LINE_STRIP primitive (in the `draw` method). It is pretty basic and has a set of downsides. First of all, the thickness of lines can be regulated only in the range of 0 to 7-10 pixels. It depends on OpenGL implementation at the current platform. Individual segments of polylines are rendered as bars, so their adjacent edges/caps are not really connected.
To render more fine and smooth and maybe even antialiased polylines, there is a set of solutions out there, so I will just put them here for future reference: [3D curve shader](https://github.com/vicrucann/shader-3dcurve), [polyline by tesselation](https://www.codeproject.com/Articles/226569/Drawing-polylines-by-tessellation) [vaser](https://github.com/tyt2y3/vaserenderer).

### Point render

Again, 3D point render in OpenGL is not so trivial.