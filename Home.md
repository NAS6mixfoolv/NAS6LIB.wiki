# Welcome to the NAS6LIB wiki!  
  
This wiki provides detailed information about NAS6LIB, including tutorials, architecture, advanced features, and detailed technical specifications.  
Please read the machine translation.  
  
---  
  
### Table of contents  

### * **Upcoming explanations**  
  * [Basic Tutorials](Basic-Tutorials)  
    * [Minimal tutorial](Basic-Tutorials#minimal-tutorial) **[Already written]**  
    * Matrices and Vectors (Fundamental Operations)  
      * N6LMatrix & N6LVector basics  
        * Creation, initialization  
        * Addition, subtraction, multiplication (vectors and matrices, matrices and matrices), Division (for convenience)  
        * Normalization, finding length  
        * Inner product, cross product (Vector)  
        * Transpose, inverse matrix (Matrix)  
        * Coordinate transformation basics  
          * Creating and applying rotation, translation, and scale matrices  
          * Conversion between local and world coordinates  
          * Homogeneous Coordinates & the bHomo Flag  
    * Quaternions (N6LQuaternion)  
      * Quaternion basics  
        * Benefits of quaternions as rotation representation (avoiding gimbal lock, etc.)  
        * Creation, initialization  
        * Multiplication, normalization  
        * Mutual conversion with matrices (cooperation between N6LQuaternion, N6LVector and N6LMatrix)  
      * Application to animation Slerp (spherical linear interpolation), etc.  
    * Camera and Projection  
      * View Matrix  
        * Constructing the LookAt matrix  
        * Camera movement and rotation  
      * Projection Matrix  
        * Setting Perspective Projection  
        * Setting Orthographic Projection  
    * Time Management with N6LTimerMan  
      * [Building the main thread](Basic-Tutorials#building-the-main-thread) **[Already written]**  
  * Physics Simulations (Kepler & Runge-Kutta)  
    * Kepler Equations  
    * Runge-Kutta Method  
  * [Integration with 3D Rendering Libraries](Integration-with-3D-Rendering-Libraries)  
    * Coexistence with X3DOM  
      * [testpoly.htm](Integration-with-3D-Rendering-Libraries#testpolyhtm) **[Already written]**  
      * [rottest.htm](Integration-with-3D-Rendering-Libraries#rottesthtm) **[Already written]**  
    * Coexistence with Three.js (3JS)  
      * [test3js.htm](Integration-with-3D-Rendering-Libraries#test3jshtm) **[Already written]**  
      * [rottest3js.htm](Integration-with-3D-Rendering-Libraries#rottest3jshtm) **[Already written]**  
  * Input Handling (Keyboard)  
  * Advanced Topics  
    * Optimization Tips  
    * Debugging Numerical Issues  
    * Customization  
  * FAQ  
  
---  
  
  
