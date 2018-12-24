# Examples

## Base Image

The examples on this page are applied to the following base image, rendered in Deep:

![](https://github.com/charlesangus/DeepC/blob/master/examples/images/base.jpg)

## DeepCPMatte and DeepCGrade

Because our masks are generated and applied in Deep, DeepC can grade motion blur perfectly:

![Plays nice with motion blur](https://github.com/charlesangus/DeepC/blob/master/examples/images/pmatte_motion_blur.jpg)

![Plays nice with motion blur](https://github.com/charlesangus/DeepC/blob/master/examples/images/pmatte_motion_blur_bg.jpg)

## Flat Masks and DeepCGrade

You can also use basic flat masks (i.e. non-Deep masks) with DeepCGrade:

![](https://github.com/charlesangus/DeepC/blob/master/examples/images/flat_mask.jpg)

## DeepCPNoise and DeepCPMatte

DeepCPNoise and DeepCPMatte can also be used to mask each other. These are, of course, Deep masks, and play nicely with motion blur/transparency/etc.

![](https://github.com/charlesangus/DeepC/blob/master/examples/images/noise_masked_by_pmatte.jpg)

## DeepCPNoise in 4D

DeepCPNoise works in 4 dimensions when generating Simplex noise (i.e. "improved Perlin"). This means you can make a 3D noise mask which evolves along the 4th dimension over time:

![Put on your 4D glasses now.](https://github.com/charlesangus/DeepC/blob/master/examples/images/noise_evolution.gif)