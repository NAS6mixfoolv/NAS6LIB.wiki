# Welcome to the NAS6LIB wiki!  
  
This wiki provides detailed information about NAS6LIB, including tutorials,  
architecture, advanced features, and detailed technical specifications.  
**Its primary goal is to empower users to leverage NAS6LIB effectively  
and resolve common queries independently, minimizing the need for direct support.**  
  
---  
  
[Support this project](https://github.com/sponsors/NAS6mixfoolv)  
  
---  
  
## Features  
- Reproduces the perihelion precession of Mercury with over 99.9% accuracy  
- Enables verification of relativistic effects, including 2.5PN terms  
  
---  

**Operating environment (Optional)**  
  
NAS6LIB works in major browser environments.  
Currently, we have confirmed that it works with the following libraries as options, although they are not required:  
jQuery 3.7.1  
x3dom 1.8.3  
ThreeJS R177  
  
Related files will be updated in due course.  
  
---  
  
* **Purpose and use cases of NAS6LIB**  
  
NAS6LIB specializes in precise numerical calculations, and many of them encapsulate calculations  
in the fields of 3DCG and physics calculations, making it relatively easy to write them.  
Also, NAS6LIB provides timer control to realize pseudo multi-threading in JavaScript  
in a single-threaded environment, and also provides a method for flexible keyboard input detection.  
  
* **Use cases**  
  
Realization of pseudo multi-threading  
* [N6LTimerMan makes it easy to implement multi-threading in Javascript](Basic-Tutorials#n6ltimerman-makes-it-easy-to-implement-multi-threading-in-javascript)  
  
Customizing keyboard input  
* [Input Handling (Keyboard)](Advanced-Topics#-input-handling-keyboard)  
  
Solar system planetary orbit simulator  
Relativity satellite orbit simulator  
* [Physics Simulations (Kepler & Runge-Kutta)](Physics-Simulations-(Kepler-&-Runge-Kutta))  
  
Expressing the water surface using Fresnel reflection  
* [Custom ThreeJS Shaders](Custom-ThreeJS-Shaders)  
  
---  
  
# Table of contents  
  
---

### Wiki External Links  
  
* [NAS6LIB Repository](https://github.com/NAS6mixfoolv/NAS6LIB)  
  
* [LICENCE.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/LICENCE.md) : GPLv3.0  
* [README.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/README.md) : Introduction  
* [ClassMethod.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/ClassMethod.md) : Class Method Reference  
* [AdvancedReadMe.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/AdvancedReadMe.md) : In-depth information  
* [DeepRelativityDiscussion.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/DeepRelativityDiscussion.md) : Deep Relativity Discussion  
* [Zip Files Links](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/README.md#zip-files-links) : List of frequently updated Zip files  
  
---
  
### Wiki Internal Links  
  
* [Japanese version 日本語版](Home‐Japanese)  
  
* [Release Notes](Release-Notes#release-notes)  
  * [NAS6LIB_2_1_1](Release-Notes#nas6lib_2_1_1)  
  * [NAS6LIB_2_1_2](Release-Notes#nas6lib_2_1_2)  
  

    
* [Study order](Study-order#study-order) : If you would like to see the table of contents for each learning order, please click here.  
  
  * [Project Template and Basic Tutorials](Basic-Tutorials#project-template-and-basic-tutorials) : Introducing the Simple Template  
    * [Installation and Setup Guide](Basic-Tutorials#installation-and-setup-guide)  
    * [Minimal tutorial](Basic-Tutorials#minimal-tutorial)  
    * [Matrices and Vectors (Fundamental Operations)](Basic-Tutorials#matrices-and-vectors-fundamental-operations)  
      * [N6LMatrix & N6LVector basics](Basic-Tutorials#-n6lmatrix--n6lvector-basics)  
        * [Creation, initialization](Basic-Tutorials#-creation-initialization)  
        * [Addition, subtraction, multiplication (vectors and matrices, matrices and matrices), Division (for convenience)](Basic-Tutorials#-addition-subtraction-multiplication-vectors-and-matrices-matrices-and-matrices-division-for-convenience)  
        * [Normalization, Absolute Value](Basic-Tutorials#-normalization-absolute-value)  
        * [Inner product, cross product (Vector)](Basic-Tutorials#-inner-product-cross-product-vector)  
        * [Transpose, inverse matrix (Matrix)](Basic-Tutorials#-transpose-inverse-matrix-matrix)  
        * [Coordinate transformation basics](Basic-Tutorials#-coordinate-transformation-basics)  
          * [Creating and applying rotation, translation, and scale matrices](Basic-Tutorials#-creating-and-applying-rotation-translation-and-scale-matrices)  
          * [Conversion between local and world coordinates](Basic-Tutorials#-conversion-between-local-and-world-coordinates)  
          * [About row-major and column-major arrangement of rotation matrices](Basic-Tutorials#about-row-major-and-column-major-arrangement-of-rotation-matrices)  
          * [Homogeneous Coordinates & the bHomo Flag](Basic-Tutorials#-homogeneous-coordinates--the-bhomo-flag)  
          * [Proof that the special arrangement of homogeneous coordinates in NAS6LIB is computationally problem-free](Basic-Tutorials#proof-that-the-special-arrangement-of-homogeneous-coordinates-in-nas6lib-is-computationally-problem-free)  
        * [Abstraction by type identification in N6L](Basic-Tutorials#abstraction-by-type-identification-in-n6l)  
    * [Quaternions (N6LQuaternion)](Basic-Tutorials#-quaternions-n6lquaternion)  
      * [Quaternion basics](Basic-Tutorials#-quaternion-basics)  
        * [Benefits of quaternions as rotation representation (avoiding gimbal lock, etc.)](Basic-Tutorials#-benefits-of-quaternions-as-rotation-representation-avoiding-gimbal-lock)  
        * [Creation, initialization](Basic-Tutorials#-creation-initialization-1)  
        * [Multiplication, normalization](Basic-Tutorials#-multiplication-normalization)  
        * [Mutual conversion with matrices (cooperation between N6LQuaternion, N6LVector and N6LMatrix)](Basic-Tutorials#-mutual-conversion-with-matrices-cooperation-between-n6lquaternion-n6lvector-and-n6lmatrix)  
      * [Application to animation Slerp (spherical linear interpolation), etc.](Basic-Tutorials#-application-to-animation-slerp-spherical-linear-interpolation-etc)  
      * [Quaternion Spherical Interpolation Display](Basic-Tutorials#-quaternion-spherical-interpolation-display)  
    * [Camera and Projection](Basic-Tutorials#-camera-and-projection)  
      * [Simple Perspective Projection Test](Basic-Tutorials#simple-perspective-projection-test)  
        * [Screen (x,y) to 3D (X,Y,Z) Coordinate Conversion (Picking)](Basic-Tutorials#screen-xy-to-3d-xyz-coordinate-conversion-picking)  
      * [View Matrix](Basic-Tutorials#-view-matrix)  
        * [Constructing the LookAt matrix](Basic-Tutorials#-constructing-the-lookat-matrix)  
        * [Camera movement and rotation](Basic-Tutorials#-camera-movement-and-rotation)  
      * [Projection Matrix](Basic-Tutorials#-projection-matrix)  
        * [Setting Perspective Projection](Basic-Tutorials#-setting-perspective-projection)  
        * [Setting Orthographic Projection](Basic-Tutorials#-setting-orthographic-projection)  
    * [Time Management with N6LTimerMan](Basic-Tutorials#-time-management-with-n6ltimerman)  
      * [Building the main thread](Basic-Tutorials#building-the-main-thread) : Mastering how to create the main thread is paramount.  
      * [N6LTimerMan makes it easy to implement multi-threading in Javascript](Basic-Tutorials#n6ltimerman-makes-it-easy-to-implement-multi-threading-in-javascript)
  * [Mathematical and physical foundations](Mathematical-and-physical-foundations)  
    * [Vector](Mathematical-and-physical-foundations#vector)  
    * [Matrix](Mathematical-and-physical-foundations#matrix)  
    * [Quaternion](Mathematical-and-physical-foundations#quaternion)  
    * [Mathematical Appendix](Mathematical-and-physical-foundations#mathematical-appendix)  
      * [Geometric Interpretation of Imaginary Units and Rotations](Mathematical-and-physical-foundations#geometric-interpretation-of-imaginary-units-and-rotations)  
      * [Relationship between vector dot product, cross product and orthogonal axes](Mathematical-and-physical-foundations#relationship-between-vector-dot-product-cross-product-and-orthogonal-axes)
  * [N6LDate/CalendarLibrary](N6LDate#n6ldate-high-precision-calendar-calculation-class)  
  * [N6LBigFloatCalculator/arbitrary-precision-real-number-calculation-class](N6LBigFloatCalculator#n6lbigfloatcalculator--arbitrary-precision-real-number-calculation-class)  
  * [Physics Simulations (Kepler & Runge-Kutta)](Physics-Simulations-(Kepler-&-Runge‐Kutta))  
    * [Kepler Equations](Physics-Simulations-(Kepler-&-Runge‐Kutta)#kepler-equations)  
    * [Runge-Kutta Method](Physics-Simulations-(Kepler-&-Runge‐Kutta)#runge-kutta-method)  
  * [Integration with 3D Rendering Libraries](Integration-with-3D-Rendering-Libraries)  
    * [Access NAS6LIB with general placement rules](Integration-with-3D-Rendering-Libraries#access-nas6lib-with-general-placement-rules)  
    * [Coexistence with X3DOM](Integration-with-3D-Rendering-Libraries#coexistence-with-x3dom)  
      * [testpoly.htm](Integration-with-3D-Rendering-Libraries#testpolyhtm)  
      * [rottest.htm](Integration-with-3D-Rendering-Libraries#rottesthtm)  
    * [Coexistence with Three.js (3JS)](Integration-with-3D-Rendering-Libraries#coexistence-with-threejs-3js)  
      * [The outline of the collaboration between NAS6LIB and Three.js](Integration-with-3D-Rendering-Libraries#the-outline-of-the-collaboration-between-nas6lib-and-threejs)  
      * [test3JS000.htm](Integration-with-3D-Rendering-Libraries#test3js000htm)  
      * [test3js.htm](Integration-with-3D-Rendering-Libraries#test3jshtm)  
      * [rottest3js.htm](Integration-with-3D-Rendering-Libraries#rottest3jshtm)  
  * [Input Handling (Keyboard)](Advanced-Topics#-input-handling-keyboard)  
    * [Future Implementation Idea: A Unified N6LInput System](Advanced-Topics#future-implementation-idea-a-unified-n6linput-system)  
  * [Custom ThreeJS Shaders](Custom-ThreeJS-Shaders)  
    * [TransparentShader.js](Custom-ThreeJS-Shaders#transparentshaderjs)  
    * [WaterPlane.js](Custom-ThreeJS-Shaders#waterplanejs)  
  * [Advanced Topics](Advanced-Topics)  
    * [Debugging Techniques for Advanced Topics](Advanced-Topics#debugging-techniques-for-advanced-topics)  
    * [Programing tips](Advanced-Topics#programing-tips)  
      * [Synchronization solutions for asynchronous processing](Advanced-Topics#-synchronization-solutions-for-asynchronous-processing)  
      * [Class templates as managed class imitations](Advanced-Topics#class-templates-as-managed-class-imitations)  
      * [Class design is based on the idea of ​​binary operators in managed classes](Advanced-Topics#class-design-is-based-on-the-idea-of-binary-operators-in-managed-classes)  
    * [Optimization Tips](Advanced-Topics#-optimization-tips)  
      * [Use Quaternions for Faster Rotation](Advanced-Topics#use-quaternions-for-faster-rotation)  
    * [Numerical Stability Quaternion and Rounding Error Debugging](Advanced-Topics#-numerical-stability-quaternion-and-rounding-error-debugging)  
      * [Quaternion Normalization and Debugging Pitfalls (SLERP Prerequisites)](Advanced-Topics#quaternion-normalization-and-debugging-pitfalls-slerp-prerequisites)  
      * [Logarithmic Quaternion Normalization and Debugging Pitfalls (Lie Algebraic Spaces)](Advanced-Topics#logarithmic-quaternion-normalization-and-debugging-pitfalls-lie-algebraic-spaces)  
      * [Efficient Solutions to Floating-Point Rounding Errors (Epsilon Snapping)](Advanced-Topics#efficient-solutions-to-floating-point-rounding-errors-epsilon-snapping)  
    * [Customization](Advanced-Topics#-customization)  
  * ■■■ **[FAQ](Advanced-Topics#-faq)** ■■■  
    * [Q: After upgrading Three.js beyond R148](Advanced-Topics#q-after-upgrading-threejs-beyond-r148)  
    * [FAQ about modifying X3DomXXX.js](Advanced-Topics#faq-about-modifying-x3domxxxjs)  
  * [Polygonal approximation of pi Archimedes' and Pythagoras' Figures](Archimedes'%E2%80%90and%E2%80%90Pythagoras'%E2%80%90Figures)  
  
---  
  
[Back to NAS6LIB Repository [Links outside the wiki]](https://github.com/NAS6mixfoolv/NAS6LIB/)  
  
  