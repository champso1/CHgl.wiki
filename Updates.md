# < 11 Januray
I am doing this starting on the 11th of January, so I will try and recap as best as I can the general state of the project before the updates I am making on this day.

- GLFW-related things are essentially set. Figuring out how to lend more control to the user for callback functions and such is something to consider.
- Can render a grid to the screen given an array of colors. The API for this is a little clunky, but it works (as of January 10).
- Rectangles have been sidelined at the moment due to considerations about batch rendering, which is still in the works.
    - The general idea behind the batch rendering system at the moment is that I group everything related to rendering an object into what I've dubbed a `RenderObject` (RO). When the user calls something like `DrawRectangle()`, this adds an RO to the batch, and each loop, we render the RO via a function pointer attribute that defines how it should be rendered (i.e. binding to VAO's and calling `glDrawElements` or something).
    - One main failure of this is that it is very costly to copy data back and forth to the GPU, and we have to consider how to handle calling `DrawRectangle()` within the render loop itself since this would fill up the batch with identical rectangles each loop.
    - I am currently experimenting with instanced rendering and only storing minimal data like vertices in the batch, which is far easier to just clear at the end of each loop, removing any need for checking for duplicates, for instance. This will likely be implemented soon.
- Final API that the user would call in terms of initialization and other things like that is pretty good, I think.


# 11 January
- Added a super simple Hash Map to the project which I can store shaders like in the LearnOpenGL tutorial online. The Hash Map only handles keys which are `const char*`'s and values which are `int`'s (which should be changed, in principle, to `unsigned int`'s, but it's okay for now). This way we can reference shaders with a descriptive string name like "rect" or "default" rather than having to `#define` ID's or something, which is roughly what I was doing before.