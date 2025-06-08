# Welcome to the NAS6LIB wiki!  
  
This wiki provides detailed information about NAS6LIB, including tutorials, architecture, advanced features, and detailed technical specifications.  
Please read the machine translation.  
  
---  
  
### Table of contents  

### * **Upcoming explanations**  
* [README.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/README.md)
* [ClassMethod.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/ClassMethod.md)
* [AddvancedReadMe.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/AddvancedReadMe.md)
* [DeepRelativityDiscussion.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/DeepRelativityDiscussion.md)
  
* [Study order](#study-order)
  * [Basic Tutorials](Basic-Tutorials)  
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
          * [Homogeneous Coordinates & the bHomo Flag](Basic-Tutorials#-homogeneous-coordinates--the-bhomo-flag)  
    * [Quaternions (N6LQuaternion)](Basic-Tutorials#-quaternions-n6lquaternion)  
      * [Quaternion basics](Basic-Tutorials#-quaternion-basics)  
        * [Benefits of quaternions as rotation representation (avoiding gimbal lock, etc.)](Basic-Tutorials#-benefits-of-quaternions-as-rotation-representation-avoiding-gimbal-lock)  
        * [Creation, initialization](Basic-Tutorials#-creation-initialization-1)  
        * [Multiplication, normalization](Basic-Tutorials#-multiplication-normalization)  
        * [Mutual conversion with matrices (cooperation between N6LQuaternion, N6LVector and N6LMatrix)](Basic-Tutorials#-mutual-conversion-with-matrices-cooperation-between-n6lquaternion-n6lvector-and-n6lmatrix)  
      * [Application to animation Slerp (spherical linear interpolation), etc.](Basic-Tutorials#-application-to-animation-slerp-spherical-linear-interpolation-etc)  
    * [Camera and Projection](Basic-Tutorials#-camera-and-projection)  
      * [View Matrix](Basic-Tutorials#-view-matrix)  
        * [Constructing the LookAt matrix](Basic-Tutorials#-constructing-the-lookat-matrix)  
        * [Camera movement and rotation](Basic-Tutorials#-camera-movement-and-rotation)  
      * [Projection Matrix](Basic-Tutorials#-projection-matrix)  
        * [Setting Perspective Projection](Basic-Tutorials#-setting-perspective-projection)  
        * [Setting Orthographic Projection](Basic-Tutorials#-setting-orthographic-projection)  
    * [Time Management with N6LTimerMan](Basic-Tutorials#-time-management-with-n6ltimerman)  
      * [Building the main thread](Basic-Tutorials#building-the-main-thread)  
  * [Physics Simulations (Kepler & Runge-Kutta)](Physics-Simulations-(Kepler-&-Runge‐Kutta))  
    * [Kepler Equations](Physics-Simulations-(Kepler-&-Runge‐Kutta)#kepler-equations)  
    * [Runge-Kutta Method](Physics-Simulations-(Kepler-&-Runge‐Kutta)#runge-kutta-method)  
  * [Integration with 3D Rendering Libraries](Integration-with-3D-Rendering-Libraries)  
    * [Coexistence with X3DOM](Integration-with-3D-Rendering-Libraries#coexistence-with-x3dom)  
      * [testpoly.htm](Integration-with-3D-Rendering-Libraries#testpolyhtm)  
      * [rottest.htm](Integration-with-3D-Rendering-Libraries#rottesthtm)  
    * [Coexistence with Three.js (3JS)](Integration-with-3D-Rendering-Libraries#coexistence-with-threejs-3js)  
      * [test3js.htm](Integration-with-3D-Rendering-Libraries#test3jshtm)  
      * [rottest3js.htm](Integration-with-3D-Rendering-Libraries#rottest3jshtm)  
  * [Input Handling (Keyboard)](Advanced-Topics#-input-handling-keyboard)  
  * [Custom ThreeJS Shaders](Custom-ThreeJS-Shaders)  
    * [TransparentShader.js](Custom-ThreeJS-Shaders#transparentshaderjs)  
    * [WaterPlane.js](Custom-ThreeJS-Shaders#waterplanejs)  
  * [Advanced Topics](Advanced-Topics)  
    * [Optimization Tips](Advanced-Topics#-optimization-tips)  
    * [Debugging Numerical Issues](Advanced-Topics#-debugging-numerical-issues)  
    * [Customization](Advanced-Topics#-customization)  
  * [FAQ](Advanced-Topics#-faq)  
  
[Back to NAS6LIB Repository](https://github.com/NAS6mixfoolv/NAS6LIB/)  
  
---  
  
# Study order  
  
* **Beginner documentation**  
  * [Minimal tutorial](Basic-Tutorials#minimal-tutorial)  
  * [Building the main thread](Basic-Tutorials#building-the-main-thread)  
  * [Integration with 3D Rendering Libraries](Integration-with-3D-Rendering-Libraries)  
  * **Related articles**  
    * [README.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/README.md)
    * [ClassMethod.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/ClassMethod.md)
    * [Matrices and Vectors (Fundamental Operations)](Basic-Tutorials#matrices-and-vectors-fundamental-operations)  
    * [Quaternions (N6LQuaternion)](#-quaternions-n6lquaternion)  
    * [Camera and Projection](#-camera-and-projection)  
    * [Input Handling (Keyboard)](Advanced-Topics#-input-handling-keyboard)  
    * [FAQ](Advanced-Topics#-faq)  
  
* **Intermediate documentation**  
  * [Physics Simulations (Kepler & Runge-Kutta)](Physics-Simulations-(Kepler-&-Runge‐Kutta))  
  * **Related articles**  
    * [AddvancedReadMe.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/AddvancedReadMe.md)
    * [DeepRelativityDiscussion.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/DeepRelativityDiscussion.md)
  
* **Advanced documentation**  
  * [Custom ThreeJS Shaders](Custom-ThreeJS-Shaders)  
  * **Related articles**  
    * [Advanced Topics](Advanced-Topics)  
  
---  
  
[Back to Table of contents](#table-of-contents)  
[Back to NAS6LIB Repository](https://github.com/NAS6mixfoolv/NAS6LIB/)  
  
