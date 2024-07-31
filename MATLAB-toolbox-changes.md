# Migrating from RVC2 to RVC3

RVC3 uses, as much as possible, MATLAB supported tooling. Many functions used are from MATLAB 23a and later releases.  A small number of functions still have no MATLAB equivalents and are provided in the [RVC3 Toolbox](https://github.com/petercorke/RVC3-MATLAB/wiki/Relationship-to-the-old-Robotics-Toolbox-for-MATLAB).

## Utility functions

| RVC2 function | MathWorks replacement | RVC3 toolbox | Notes |
| --- | --- | --- | --- |
| colnorm | [vecnorm](https://www.mathworks.com/help/matlab/ref/vecnorm.html) | | |
| ctraj | [transformtraj](https://www.mathworks.com/help/robotics/ref/transformtraj.html) | | |
| lspb | [trapveltraj](https://www.mathworks.com/help/robotics/ref/trapveltraj.html) | | MathWorks function doesn't have visualization, but example visualizations are in documentation |
| mplot | [stackedplot](https://www.mathworks.com/help/matlab/ref/stackedplot.html) | | mplot(t, q, "label", {..}) can be replaced with stackedplot(t, q, "DisplayLabels", \[...\], "GridVisible", 1) | |
| mstraj | [trapveltraj](https://www.mathworks.com/help/robotics/ref/trapveltraj.html) | | |
| mtraj | [quinticpolytraj](https://www.mathworks.com/help/robotics/ref/quinticpolytraj.html), [trapveltraj](https://www.mathworks.com/help/robotics/ref/trapveltraj.html) | | MathWorks function doesn't have visualization, but example visualizations are in documentation |
| numcols(a) | [size](https://www.mathworks.com/help/matlab/ref/size.html)(a,2) | | |
| numrows(a) | [size](https://www.mathworks.com/help/matlab/ref/size.html)(a,1) | | |
| Polygon | [polyshape](https://www.mathworks.com/help/matlab/ref/polyshape.html) | | Introduced in 17b, has similar functionality |
| randinit | [rng](https://www.mathworks.com/help/matlab/ref/rng.html)("default") | |
| tpoly | [quinticpolytraj](https://www.mathworks.com/help/robotics/ref/quinticpolytraj.html) | | |


## Spatial Math operations: transforms, triple angles, quaternions etc.

| RVC2 function | MathWorks replacement | RVC3 toolbox | Notes |
| --- | --- | --- | --- |
| angvec2r | [axang2rotm](https://www.mathworks.com/help/robotics/ref/axang2rotm.html) | | `angvec2r(theta, v) ~ axang2rotm([v theta])` |
| delta2tr | | delta2tform | Renamed in RVC3 to use "tform" for 4x4 transform used in other functions |
| e2h | [cart2hom](https://www.mathworks.com/help/robotics/ref/cart2hom.html) | e2h | `e2h(x) ~ cart2hom(x')'` |
| eul2r | [eul2rotm](https://www.mathworks.com/help/robotics/ref/eul2rotm.html) | | `eul2r(a,b,c) ~ eul2rotm([a,b,c], "ZYZ")`| 
| eul2tr | [eul2tform](https://www.mathworks.com/help/robotics/ref/eul2tform.html) | | |
| h2e | [hom2cart](https://www.mathworks.com/help/robotics/ref/hom2cart.html)| h2e | `h2e(x) ~ hom2cart(x')'` |
| isrot2 | | isrotm2d | Renamed in RVC3 to use "rotm" for rotation matrix used in other functions |
| oa2r | | oa2rotm | Renamed in RVC3 to use "rotm" for rotation matrix used in other functions |
| oa2tr | | oa2tform | Renamed in RVC3 to use "tform" for transform matrix used in other functions |
| plot_circle | | plotcircle | |
| plot_ellipse | | plotellipse | | 
| plot_ellipse | | plotellipsoid |
| plot_homline | | plothomline | |
| plot_point | | plotpoint | |
| plot_vehicle | | plotvehicle | |
| plot_poly | | plotpoly | An alternative in MATLAB is [polyshape/plot](https://www.mathworks.com/help/matlab/ref/polyshape.plot.html) |
| Plucker | | Plucker | |
| Quaternion | [quaternion](https://www.mathworks.com/help/robotics/ref/quaternion.html) | | methods are different |
| r2t | [se3](https://www.mathworks.com/help/robotics/ref/se3.html) and [rotm2tform](https://www.mathworks.com/help/robotics/ref/rotm2tform.html) | | |
| rt2tr | [se3](https://www.mathworks.com/help/robotics/ref/se3.html) and [rotm2tform](https://www.mathworks.com/help/robotics/ref/rotm2tform.html) | | `rt2tr(R,t) ~ se3(R,t)` |
| rot2 | | rotm2d | |
| rotx | | rotmx | |
| roty | | rotmy | |
| rotz | | rotmz | |
| SE3.Ad | | tform2adjoint | |
| SE3.velxform | | velxform | |
| rpy2r | [eul2rotm](https://www.mathworks.com/help/robotics/ref/eul2rotm.html) | | `eul2rotm([a,b,c], 'xyz') ~ rpy2r(c,b,a, 'xyz')` |
| rpy2tr | [eul2tform](https://www.mathworks.com/help/robotics/ref/eul2tform.html) | | `eul2tform([a,b,c], 'xyz') ~ rpy2tr(c,b,a, 'xyz')` |
| skew | | vec2skew | |
| skewa | | vec2skewa | |
| tr2angvec | [tform2axang](https://www.mathworks.com/help/robotics/ref/tform2axang.html) | | HTM case: tr2angvec returns 2 arguments, theta and v. tform2axang returns a single 4-vector, which is a concatenation of [v, theta] |
| tr2angvec | [rotm2axang](https://www.mathworks.com/help/robotics/ref/rotm2axang.html) | | RM case: tr2angvec returns 2 arguments, theta and v. rotm2axang returns a single 4-vector, which is a concatenation of [v, theta] |
| tr2delta | | tform2delta | |
| tr2eul | [tform2eul](https://www.mathworks.com/help/robotics/ref/tform2eul.html) | | For HTM case: `tr2eul(T) ~ tform2eul(T, "ZYZ")`|
| tr2eul | [rotm2eul](https://www.mathworks.com/help/robotics/ref/rotm2eul.html) | | For RM case: `tr2eul(R) ~ rotm2eul(R, "ZYZ")` |
| t2r | [tform2rotm](https://www.mathworks.com/help/robotics/ref/tform2rotm.html) | | |
| tr2rpy | [rotm2eul](https://www.mathworks.com/help/robotics/ref/rotm2eul.html) | | HTM case: `tr2rpy(T,'abc') ~ flip(tform2eul(T,"abc"), 2)` |
| tr2rpy | [rotm2eul](https://www.mathworks.com/help/robotics/ref/rotm2eul.html) | | RM case: `tr2rpy(R,'abc') ~ flip(rotm2eul(R,"abc"), 2)` |
| tr2rt | [tform2trvec](https://www.mathworks.com/help/robotics/ref/tform2trvec.html.html), [trvec2tform](https://www.mathworks.com/help/nav/ref/trvec2tform) | |[`R,t]=tr2rt(T)` `R=tform2rotm(T), t=tform2trvec(T)` |
| tranimate | | animtform | |
| tranimate2 | | animtform2d | |
| transl | [trvec2tform](https://www.mathworks.com/help/robotics/ref/trvec2tform.html) | | `transl(t) ~ trvec2tform(t)` |
| transl | [tform2trvec](https://www.mathworks.com/help/robotics/ref/tform2trvec.html) | | `transl(T) ~ tform2trvec(T)` |
| trexp | [expm](https://www.mathworks.com/help/matlab/ref/expm.html) | | `trexp` is efficient analytical form, but is actually slower than `expm` |
| tripleangle | | tripleangleApp | |
| trlog | [logm](https://www.mathworks.com/help/matlab/ref/logm.html) | | `logm` is slower than `trlog` |
| trnorm | | tformnorm | |
| trot2 | | tformr2d | |
| trotx | | tformrx | |
| troty | | tformry | |
| trotz | | tformrz | |
| trplot | | plottform | |
| trplot2 | | plottform2d | |
| Twist | | Twist2d | For SE(2) |
| Twist | | Twist | For SE(3) |
| vex | | skew2vec | |
| vexa | | skewa2vec | |

## Robotics Functionality
| RVC2 function | MathWorks replacement | RVC3 toolbox | Notes |
| --- | --- | --- | --- |

## Vision Functionality
| RVC2 function | MathWorks replacement | RVC3 toolbox | Notes |
| --- | --- | --- | --- |

All angles are in radians. The "deg" option (angles in degrees instead of radians) does not exist for any replacement functions. Use [deg2rad](https://www.mathworks.com/help/matlab/ref/deg2rad.html) or [rad2deg](https://www.mathworks.com/help/matlab/ref/rad2deg.html) if required.

RVC3 function names conform to MathWorks naming and argument conventions.
