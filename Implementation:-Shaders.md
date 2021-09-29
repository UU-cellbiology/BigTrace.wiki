### General info

The volume rendering in BVV is made through creating shaders in [GLSL](https://learnopengl.com/Getting-started/Shaders) (OpenGL Shader Language), wrapped in [JOGL](https://jogamp.org/jogl/www/) (Java wrapper around OpenGL), wrapped in BVV interface.



Currently, BigTrace uses two simple shaders: one to draw a point and one to draw a polyline.