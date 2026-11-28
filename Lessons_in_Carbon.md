# Lessons learned with Carbon Fiber

Observing what has worked for other frame designs, and where failures tend to happen, I attempted to run some simulations to better understand where and why frames break. Of course, these were completed in Fusion and are limited to isotropic materials, but give an idea where there may be stress concentrations.

![](Images/FrogFrameAnalysis%20v7.gif)

The early versions of the frame had led me to fear potential issues with thin long singular arm designs with substantial strain at the joint where the arm meets the body. To alleviate some of this, a dual arm design was selected to better brace against impacts.

![](Images/StarFrameAnalysis.gif)

However, as Carbon Fiber is an anisotropic composite, much of the strength comes from the direction of the fibers, with most frames being made of bidirectional plates. Because of this, any deviation off the primary axis yields a substantial loss of rigidity, tensile strength and durability in crashes.

![](Images/Carbon%20strength.png)

Basri, E. I., Sultan, M. T., Faizal, M., Basri, A. A., Abas, M. F., Majid, M. A., ... & Ahmad, K. A. (2019). Performance analysis of composite ply orientation in aeronautical application of unmanned aerial vehicle (UAV) NACA4415 wing. _Journal of Materials Research and Technology_, _8_(5), 3822-3834.

With crashes along the plane (frontal/lateral) the two limbs spread the load with one of the arms acting in compression and the other in tension. 

![](Images/CrashStress.png)

However, rarely is a crash perfectly in line with the frame, thus some consideration must be given to deflection perpendicular to the plate. 

In some of my early cuts, I had stacked multiple frames on a carbon plate with improper orientation, however once I rotated the frame 45degrees to better align the frame with the carbon filaments, it definitely felt a lot stiffer when I bent the frame. This can be observed with this crude 3 point bending setup to compare the two. 

![](Images/Carbon%20Deflection.png)

I also had realized that not all carbon fiber plates are alike. From the selection of the carbon, resin type and how the sheets are pressed/vacuum sealed, properties may vary drastically. Some of the early carbon plates I had ordered used a very sub-par layup causing very thick wavy lines and poor durability. Here you can see the fatigue marks and cracking closer to the base on the front most arm. 

![](Images/Frame%20damage.png)

This had led me to consider more of the rigidity losses from the two individual arms being at 12 and 18 degrees off the direction of the carbon.  Judging from some of the data sheets and some of my own observations, this could potentially mean losing 20% or more of the strength carbon fiber has to offer. 

![](Images/ArmAngle.png)

Because of this, one of the new iterations is exploring redesigning the arms to include a primary and secondary arm, where the primary is aligned perfectly along the 45deg, while the secondary provides minimal tensile support. This can be seen in the early tests of the True-X variant, which still needs some work on the pocket holes to allow a bottom strap. Red tape quad is the standard Beta version and the other is the TrueX version.

![](Images/Kumo-Beta+TrueX.jpg)![](Images/Kumo-Beta+TrueX-Bottom.jpg)
