# Welcome to the NAS6LIB wiki!  
  
This wiki provides detailed information about NAS6LIB, including tutorials, architecture, advanced features, and detailed technical specifications.  
  
---  
  
### Table of contents  
* Basic Tutorials
  * [Minimal tutorial](#minimal-tutorial)
  * [Building the main thread](#building-the-main-thread)
  
---  
  
# Minimal tutorial  
  
* **Quick Start**  
  
  * **1. Load the Library**  
  
Include the necessary JavaScript files in your HTML. You'll typically need `vector.js` as core components.  
Add other modules like `matrix.js`, `quaternion.js`, `planet.js`, etc., as needed for your specific use case.  
  
HTML  
```HTML  
  
<script src="https://nas6mixfoolv.github.io/NAS6LIB/javascripts/nas6lib/vector.js"></script>  
  
  
```  
    
  * **2. Minimum Sample (2D Vector Addition)**  
Here's a simple JavaScript example to get started:  
  
JavaScript  
```JavaScript  
  
var v1 = new N6LVector([1, 2]);  
var v2 = new N6LVector([3, 4]);  
var v3 = v1.Add(v2);  
console.log(v3.x); // Result: [4, 6]  
  
```  
  
---  
  
# Building the main thread  
  
HTML  
```HTML    
  
<script src="https://nas6mixfoolv.github.io/NAS6LIB/javascripts/nas6lib/timer.js"></script>  
  
  
```  
  
JavaScript  
```JavaScript  
  
// You do not usually need to wait for DOMContentLoaded to instantiate N6LTimerMan, but  
// If there is processing that depends on other DOM elements, execute it in DOMContentLoaded.  
var TMan = new N6LTimerMan(); // Assumes it is defined in NAS6LIB/javascripts/nas6lib/timer.js  
var GLoopID = -1; //ID of Main Thread  
  
//N6L initialization processing  
function initializeN6L() {  
  // Write the main processing for N6L initialization here.  
  // For example, initializing calculations using N6LMatrix, obtaining Canvas and preparing drawing context.  
  console.log("DOM is fully loaded. Initializing N6L...");  
  
  GLoopID = TMan.add(); // Add a new timer to the timer manager  
  GLoop(GLoopID); // Start the main thread by running it for the first time  
}  
  
//Main thread  
function GLoop(id){  
  // Write the main thread processing here.  
  
  // Finally, reset the main thread to continue the thread, but if you do not reset it with an end condition, the thread will stop.  
  TMan.timer[id].setalerm(function() { GLoop(id); }, 50); // Reset the main thread after 50 milliseconds.  
}  
  
// Add a DOMContentLoaded event listener  
// It is standard to use window.document.addEventListener.  
document.addEventListener('DOMContentLoaded', initializeN6L);  
  
// Alternatively, you can use window.addEventListener('load', initializeN6L);  
// DOMContentLoaded is faster and more suitable for DOM manipulation.  
  
```  
  
[N6LTimerMan Multi-threaded construction　Demo & Explanation (External Link)](https://nas6.net/test3jsexp.htm#mttest)  
  
---  
  
[Back to Table of contents](#table-of-contents)  
  
