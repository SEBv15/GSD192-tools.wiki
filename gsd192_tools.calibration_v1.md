### `gsd192_tools.calibration_v1`

This is a very bare library that contains a `Pixel` class which can be used to calibrate strips based on known peak energies. Since there is a considerable amount of code needed to get it working, it is a good idea to look at the [calibration example notebook](https://github.com/SEBv15/GSD192-tools/blob/master/example_notebooks/Calibration.ipynb) in `example_notebooks`.

#### `Pixel` class

The class methods are pretty well documented in python. The general idea is that every pixel is represented by an instance of that class and then,  using dynamic time warping, aligned with a predetermined reference pixel for which the known peak energies are manually entered. Then using the location of the known energy peaks in every pixel, a transformation function from detector to real energy units is fitted for every pixel.
