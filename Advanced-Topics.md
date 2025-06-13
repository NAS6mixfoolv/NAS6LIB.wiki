#  * Advanced Topics  
  
# Debugging Techniques for Advanced Topics  
  
When dealing with complex coefficients or "magic numbers" in advanced mathematical and physics simulations,  
understanding their precise numerical characteristics is crucial. A highly effective debugging technique  
involves **substituting extreme values (e.g., very large, very small, zero, or near-zero values)**  
**into these coefficients** and meticulously observing the system's behavior.  
  
This approach allows you to:  
  
* **Identify numerical instabilities:**  
See how the system reacts under stress, revealing potential overflow, underflow, or division-by-zero issues.  
  
* **Isolate component effects:**  
Understand the specific contribution of each coefficient to the overall simulation by pushing it to its limits.  
  
* **Validate theoretical assumptions:**  
Confirm if the real-world numerical behavior aligns with the mathematical theory behind the coefficients.  
  
By deliberately pushing your simulation to its numerical boundaries, you gain deeper insights into its robustness  
and the intricate interplay of its components, which is invaluable for refining complex algorithms.  
  
---  
    
#    * Optimization Tips  
[Back to Table of contents](Home#table-of-contents)  
  
# Use Quaternions for Faster Rotation  
  
If you want to achieve faster speeds and better optimization,  
use quaternions rather than matrices for rotation transformations.  

Matrix rotation transformations are implemented using Rodrigues' rotation formula, and since the Maclaurin expansion  
in the two trigonometric function calls required to derive sin and cos is a heavier process than rotation using quaternions,  
it is more efficient to avoid rotation using matrices and use quaternions instead.  
  
```JavaScript

//Before optimization
var m0 = new N6LMatrix(4).UnitMat();
var az = new N6LVector(4, true).UnitVec(3);//global z-axis
var ay = new N6LVector(4, true).UnitVec(2);//global y-axis
var ax = new N6LVector(4, true).UnitVec(1);//global x-axis
var mWK = m0.RotAxis(az, 10 * Math.PI / 180.0);//10 degree rotation around z-axis
mWK = mWK.RotAxis(ay, 20 * Math.PI / 180.0);//20 degree rotation around y-axis
var ansM0 = mWK.RotAxis(ax, 30 * Math.PI / 180.0);//30 degree rotation around x-axis
console.log(ansM0.x);
var ansV0 = ansM0.Vector()//Rotation vector;
console.log(ansV0.x);
// The corresponding XYZ Euler angles for this rotation are 30, 20, 10 degrees.
var fr = 1000; // Factor for rounding Euler angles to a certain decimal place
// Extract Euler angles (XYZ order: 1=X, 2=Y, 3=Z) from matrix ansM0.
var ea = ansM0.EulerAngle(1,2,3);
// Format Euler angles as a comma-separated string, converted to degrees and rounded.
var str = String(Math.floor(ea.x[1]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[2]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[3]*(180.0/Math.PI)*fr)/fr);
console.log(str);

//After optimization
var m1 = new N6LMatrix(4).UnitMat();
var q0 = new N6LQuaternion().UnitQuat();//Rotation quaternion
var az1 = new N6LVector(4, true).UnitVec(3);//global z axis
var ay1 = new N6LVector(4, true).UnitVec(2);//global y axis
var ax1 = new N6LVector(4, true).UnitVec(1);//global x axis
var qWK = q0.RotAxisQuat(az1, 10 * Math.PI / 180.0);//10 degree rotation around z axis
qWK = qWK.RotAxisQuat(ay1, 20 * Math.PI / 180.0);//Rotate 20 degrees around the y axis
qWK = qWK.RotAxisQuat(ax1, 30 * Math.PI / 180.0);//Rotate 30 degrees around the x axis
var ansM1 = m1.Mul(qWK.Matrix());//Apply rotation
console.log(ansM1.x);
var ansV1 = ansM1.Vector()//Rotation vector;
console.log(ansV1.x);
// The corresponding XYZ Euler angles for this rotation are 30, 20, 10 degrees.
// Extract Euler angles (XYZ order: 1=X, 2=Y, 3=Z) from matrix ansM1.
var ea1 = ansM1.EulerAngle(1,2,3);
// Format Euler angles as a comma-separated string, converted to degrees and rounded.
var str1 = String(Math.floor(ea1.x[1]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea1.x[2]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea1.x[3]*(180.0/Math.PI)*fr)/fr);
console.log(str1);

//Equivalence check//result : "Success!"
if(ansV0.EpsEqual(ansV1, 1e-6)) console.log("Success!");
else console.log("Error!");

```
  
---  
  
#    * Debugging Numerical Issues  
  
---  
  
# Quaternion Normalization and Debugging Pitfalls  
[Back to Table of contents](Home#table-of-contents)  

Debugging quaternions can be tricky, as seemingly minor deviations can lead to significant issues.  
In earlier versions of my implementation (VB+C#+XNA), most normalization-related bugs were already ironed out.  
However, during the porting to JavaScript, I found that removing normalization, especially in addition operations,  
made the calculations conceptually easier to understand.  
This, unfortunately, introduced **latent bugs related to quaternion normalization**.  
  
Quaternion interpolation methods like LERP (Linear Interpolation) and SLERP (Spherical Linear Interpolation)  
heavily rely on the **dot product of their vector components** for efficient calculation.  
In my N6LQuaternion.Slerp2() method, a common approach is to solve SLERP  
by leveraging vector addition (or subtraction, depending on the specific algorithm).  
  
**The critical issue arises here: if the quaternions involved in these addition (or similar) operations**  
**are not properly normalized, it leads to fatal errors in the interpolation.**  
While non-normalized quaternions might seem more intuitive for basic addition operations,  
they pose a significant risk when used in contexts like SLERP where accurate normalization is paramount.  
Therefore, **even if additions with non-normalized quaternions appear conceptually simpler,**  
**they are dangerous for rotation-based calculations.** Always ensure quaternions are normalized  
when their magnitude is critical for operations like rotation or interpolation.  
  
---  
  
# Effective solutions to floating-point rounding errors  
[Back to Table of contents](Home#table-of-contents)  
  
Floating-point arithmetic introduces inevitable **rounding errors** that can silently accumulate and lead to significant bugs,  
especially in complex calculations like those involving quaternions and matrices. A highly effective technique to combat  
these errors and enforce mathematical precision is to **explicitly force values to their theoretical ideal**  
**when they are within an acceptable error margin.**  
  
Consider the following code snippet:  
  
```JavaScript  

if ((NUM - eps < P) && (P < NUM + eps)) {
    P = NUM;
}

```  
  
Here, NUM represents the theoretically correct value, P is the computed value, and eps (epsilon) is a small tolerance value (e.g., 1e-6).  
This code checks if P falls within a small interval around NUM. If it does, **P is snapped directly to NUM.**  
  
This seemingly simple operation wields immense power against rounding errors. It prevents tiny discrepancies from propagating  
and causing issues like NaN (Not-a-Number) in functions such as Math.acos(), which demand arguments strictly  
within a -1.0 to 1.0 range. By ensuring that values like dot products, which should theoretically be  
1.0, are clamped to 1.0 when they are infinitesimally close, it dramatically enhances the robustness of  
your numerical computations, preventing subtle yet critical bugs from manifesting.  
  
---  
  
  
#    * Customization  
  
---  
  
#  * Input Handling (Keyboard)  
# N6LKeyBoard: Advanced Keyboard Input Management  
[Back to Table of contents](Home#table-of-contents)  
  
The N6LKeyBoard class provides advanced features for managing keyboard input in JavaScript,  
going beyond basic event handling. It's designed to support complex input patterns and user customization,  
especially useful in games and intricate applications.  
  
**Core Concepts of N6LKeyBoard**  
N6LKeyBoard handles keyboard input based on three main concepts:  
  
**1. Real ID:**  
This is the **actual identifier assigned to a physical keyboard key.**  
Examples include "VK_N1" (numpad 1) or "VK_A" (A key).  
These are the most fundamental key IDs recognized by the system.  
  
**2. Alias ID:**  
You can assign **multiple "aliases" or "meanings"** to a single Real ID or even another Alias ID.  
For instance, if you want both the spacebar and the 'W' key to trigger a "JUMP" action, you can map  
both their Real IDs to a "JUMP" Alias. This way, your program only needs to check if the "JUMP" Alias is active.  
  
**3. Unity Alias ID:**  
This concept allows you to **group multiple Alias IDs into a single logical entity.**  
For example, "Left Shift" and "Right Shift" are distinct physical keys,  
but their respective aliases (e.g., both "SHIFT") can be unified under a single "SHIFT_MODIFIER" Unity Alias.  
This simplifies checks like "is any Shift key pressed?".  
It's also useful for confirming when all associated keys for a command have been released.  
  
**N6LKeyBoard Functionality Overview**  
N6LKeyBoard offers a set of methods to interact with these concepts and efficiently retrieve keyboard states:  
  
* **Initialization and Callbacks:**  
  
  * **N6LKeyBoard Constructor (via initKeyBoard function):**  
  Initializes the keyboard manager, linking it with N6LTimerMan and a keyboard state checking method (func).  
  func is regularly called by the timer to monitor key states.  
  * **N6LKeyBoard.setfunc(func):**  
  Assigns or changes the keyboard state checking method after initialization.  
  * **N6LKeyBoard.setenable(b):**  
  Enables or disables keyboard input processing.  
  
* **ID Conversion and Information Retrieval:**  
  
  * **N6LKeyBoard.indexof(str):**  
  Retrieves the internal numeric index (ID) for a given Real ID string,  
  allowing efficient access to key states in KeyB.keystate.  
  * **N6LKeyBoard.ToAlias(str, ret):**  
  Converts a Real ID or Alias ID into a list of associated Alias IDs,  
  returning the deepest Alias ID in the hierarchy.  
  * **N6LKeyBoard.ToReal(str):**  
  Converts an Alias ID back to its corresponding Real ID (physical key identifier).  
  
* **Alias and Unity Alias Management:**
  
  * **N6LKeyBoard.addAlias(ary):**  
  Adds a new alias mapping. ary is typically [sourceID, newAliasID],  
  assigning an alternate name to an existing ID.  
  * **N6LKeyBoard.delAlias(str):**  
  Removes alias definitions associated with a specified Real ID or Alias ID.  
  * **N6LKeyBoard.addUnityAlias(ary):**  
  Links multiple IDs (Real IDs, Alias IDs, etc.) to a single Unity Alias ID.  
  ary is typically [associatedID, unityAliasID, ...]  
  * **N6LKeyBoard.delUnityAlias(str):**  
  Deletes the definition of a specified Unity Alias ID.  
  
* **State Retrieval:**  
  
  * **KeyB.keystate:**  
  A property (array or object) holding the current pressed state of all keys.  
  You can check KeyB.keystate[KeyB.indexof("VK_A")] to see if a specific key is pressed.  
  * **N6LKeyBoard.UnityAlias(str):**  
  Gets the Unity Alias ID that a given Alias ID belongs to.  
  * **N6LKeyBoard.isPressUnityAlias(str):**  
  Returns a boolean indicating whether a specific Unity Alias ID is currently active  
  (i.e., if any key associated with that Unity Alias is pressed).  
  This simplifies checking for complex key combinations or variations using a single logical name.  
  
The N6LKeyBoard class goes beyond simple key detection.  
It provides a layer of abstraction and flexible management,  
empowering application developers to build sophisticated input systems.  
  
---  
  
#  * FAQ  
  
# FAQ Regarding Three.js Version Upgrades Beyond R148  
[Back to Table of contents](Home#table-of-contents)  
  
# Q: **After upgrading Three.js beyond R148**,  

my previously working JavaScript code is now throwing errors.  
  
**A: Three.js underwent significant changes with R148 (released in December 2022)**,  
primarily driving the full adoption of **ES Modules (ESM)**. This is a fundamental shift:  
any JavaScript file that uses the Three.js library or its add-ons must now be loaded using ＜script type="module"＞ in your HTML.  
This change means that code relying on the global scope, which was common in older versions,  
will no longer work by default. Functions and variables defined within a module are not automatically exposed globally. 
  
Below are common errors resulting from this change and their solutions.  
  
**1. Changes in Import Path Resolution**  
ESM uses import statements for module loading. With Three.js R148 and later, path resolution, especially for the core library, has become stricter.  
  
**Solution**  
Before importing, it's highly recommended to define module paths using an **importmap** within your HTML. 
This allows for cleaner and more concise import statements in your JavaScript files, making your code easier to read and maintain.  
  
```HTML

<script type="importmap">
  {
    "imports": {
      "three": "./javascripts/threejs/build/three.module.js",
      "three/addons/": "./javascripts/threejs/examples/jsm/"
    }
  }
</script>

```
  
With this importmap, you can now import modules simply in your JavaScript files:  
  
```JavaScript

import * as THREE from 'three'; // Resolves to "./javascripts/threejs/build/three.module.js"
import { OrbitControls } from 'three/addons/controls/OrbitControls.js'; // Resolves to "./javascripts/threejs/examples/jsm/controls/OrbitControls.js"

```
  
**Note on importmap support:** importmap is a relatively new Web standard. While widely supported by modern browsers,  
some older browser versions might not support it. In such cases, you may need to use a module bundler  
(like Vite, Webpack, or Rollup) or specify direct relative/absolute URLs in your import statements.  
For larger or more complex projects, adopting a module bundler  
is generally recommended for better dependency management and optimization.  
  
**2. Deprecation of Inline Scripts**  
In a ＜script type="module"＞ environment, directly embedding JavaScript functions within HTML attributes like onclick  
or onload is no longer recommended. Functions defined within a module are **not exposed to the global scope,**  
meaning calling them directly from HTML attributes will lead to **"function not defined"** errors.  
  
**Solution**  
Remove inline script attributes from your HTML elements and register event handlers within your JavaScript module using addEventListener.  
This is the modern and robust way to handle DOM events.  
  
Before (HTML):  
  
```HTML

<input type='button' value='BTN' id='IDBTN' onclick='BTNFUNC();'>

```
  
After (HTML):  
  
```HTML

<input type='button' value='BTN' id='IDBTN'>

```
  
JavaScript (within ＜script type="module"＞ or a separate .js file):  
  

```JavaScript

// Execute initialization code after the DOM is fully loaded
window.addEventListener("DOMContentLoaded", init);

function init() {
  // Get the button element
  const ELMBTN = document.getElementById('IDBTN');

  // If the button exists, add an event listener
  if (ELMBTN) {
    ELMBTN.addEventListener('click', () => {
      BTNFUNC(); // Call the function defined within or imported into the module
    });
  }

  // Add other initialization code here (e.g., Three.js setup)
}

// Definition of BTNFUNC (must be within this module or a properly imported module)
function BTNFUNC() {
  console.log("Button clicked!");
}

```  
  
---  
  
[Back to Table of contents](Home#table-of-contents)  
[Back to NAS6LIB Repository [Links outside the wiki]](https://github.com/NAS6mixfoolv/NAS6LIB/)  
