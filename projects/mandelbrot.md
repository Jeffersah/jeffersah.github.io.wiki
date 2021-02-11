The Mandelbrot project consists of two visualizers, one which renders the [Mandelbrot Set](https://en.wikipedia.org/wiki/Mandelbrot_set), and one which renders [Julia Sets](https://en.wikipedia.org/wiki/Julia_set).

You can click+drag and zoom in and out, as well as middle-click on the Mandelbrot set to change the Julia set. The actual rendering process is fairly straight forward, just iterate and then map them to colors.

One thing I did want to do, however, was make sure when you click+drag or zoom that you can actually see what's happening. To do this, I implemented a small `ProgressiveRepaint` class. 

Instead of calculating each pixel left-to-right, top-to-bottom, it instead renders pixels in squre blocks 2^n in size. It starts at the largest power of 2 that fits in the canvas, and then paints each block. Once all the blocks have painted, it halves the size and starts over, until every pixel is rendered. This provides a fast rough approximation of the render which gets more and more exact (until you move the viewport again).

The only other thing of interest is that if you zoom in far enough, the visualization breaks down. This is because you end up exceeding the precision of floating point values used in the calculations. Interestingly, different areas have a deeper "max-depth" before they break down than other areas. This is a handy visualization of how floating point values are not evenly distributed.

[[Back to Project List|projects-list]]