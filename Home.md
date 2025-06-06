# Welcome to the NAS6LIB wiki!  
  
This wiki provides detailed information about NAS6LIB, including tutorials, architecture, advanced features, and detailed technical specifications.  
  
---  
  
### Table of contents  

### * **Upcoming explanations**  
  * Basic Tutorials  
    * [Minimal tutorial](#minimal-tutorial) **[Already written]**  
    * Matrices and Vectors (Fundamental Operations)  
      * N6LMatrix & N6LVector basics  
        * Creation, initialization  
        * Addition, subtraction, multiplication (vectors and matrices, matrices and matrices)  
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
      * [Building the main thread](#building-the-main-thread) **[Already written]**  
  * Physics Simulations (Kepler & Runge-Kutta)  
    * Kepler Equations  
    * Runge-Kutta Method  
  * Integration with 3D Rendering Libraries  
    * Coexistence with X3DOM  
      * [testpoly.htm](#testpolyhtm) **[Already written]**  
      * rottest.htm  
    * Coexistence with Three.js (3JS)  
      * [test3js.htm](#test3jshtm) **[Already written]**  
      * rottest3js.htm  
  * Input Handling (Keyboard)  
  * Advanced Topics  
    * Optimization Tips  
    * Debugging Numerical Issues  
    * Customization  
  * FAQ  
  
---  

# Already written  
  
# Basic Tutorials  
  
---
    
# Minimal tutorial  
[Back to Table of contents](#table-of-contents)  
  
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

    * Matrices and Vectors (Fundamental Operations)  
      * N6LMatrix & N6LVector basics  
        * Creation, initialization  
        * Addition, subtraction, multiplication (vectors and matrices, matrices and matrices)  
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
  
---  
    
# Building the main thread  
[Back to Table of contents](#table-of-contents)  
  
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
  
  * Physics Simulations (Kepler & Runge-Kutta)  
    * Kepler Equations  
    * Runge-Kutta Method  
# Integration with 3D Rendering Libraries  
# Coexistence with X3DOM  
  
---  
  
# testpoly.htm  
[Back to Table of contents](#table-of-contents)  
[testpoly.htm　Demo (External Link)](https://nas6.net/testpoly.htm)  
[testpoly.zip　ZipFile (External Link)](https://nas6.net/testpoly.zip)  
  
Load the library and set the style in the ＜head＞ section.  
Write the ＜x3d＞ objects in the ＜body＞ section.  
  
HTML  
```HTML  

<!DOCTYPE html>
<html lang="ja">
<head>

...

<script src="./javascripts/x3dom/jquery-2.1.4.min.js" ></script>
<script src='./javascripts/x3dom/x3dom.js'> </script>
<link rel='stylesheet' type='text/css' href='./javascripts/x3dom/x3dom.css'>


<script src="./javascripts/nas6lib/timer.js"></script>
<script src="./javascripts/nas6lib/vector.js"></script>
<script src="./javascripts/nas6lib/matrix.js"></script>
<script src="./javascripts/nas6lib/quaternion.js"></script>
<script src="./javascripts/nas6/help.js"></script>
<script src="./javascripts/nas6/testpoly.js"></script>


<style>
article, aside, dialog, figure, footer, header,
hgroup, menu, nav, section { display: block; }
#x3dabs{
    position: absolute;
    float: left;
    top: 60px;
    left: 20px;
    background:#8080b0;
    border: 2px #000000 solid;
}
</style>
</head>
<body text="black" link="#3333cc" vlink="#663399" alink="#cc0000" bgcolor="#faebf1" background="./img/kumausagineko.jpg">

...

<div style = 'width:500px; height:250px; border: 0px; overflow:hidden;'>

<x3d id='x3dabs' width='500px' height='250px'>
    <scene>
        <Viewpoint id='viewp001' position='0 3 20' orientation='0 1 0 0' description='camera'></Viewpoint>
<!--
        <Viewpoint id='viewp001' position='0 0 200' orientation='0 1 0 0' description='camera'></Viewpoint>
        <navigationInfo type='"none"' id="navType"></navigationInfo>
//-->


	<directionalLight id="directional" direction='1 -1 1' on ="TRUE" intensity='1.0' shadowIntensity='0.0'></directionalLight> 
	
        <Transform center='0 0 0' translation='0 0 8' id='box0' DEF='box0'>
            <Transform rotation='0 1 0 0' id='box1' DEF='box1'>

<!--
                <shape>
                    <appearance>
                        <ImageTexture  url="./img/koala.jpg"></ImageTexture>
                        <material diffuseColor='0.8 0.8 0.8'></material>
                    </appearance>
                    <Box size = '5 5 5'></Box>
                </shape>
//-->

                <Shape DEF='Front'>
                    <IndexedFaceSet coordIndex='0 4 5 1' texCoordIndex='0 1 2 3'>
                        <Coordinate DEF='Points' point='2.5 2.5 2.5 2.5 -2.5 2.5 2.5 -2.5 -2.5 2.5 2.5 -2.5 -2.5 2.5 2.5 -2.5 -2.5 2.5 -2.5 -2.5 -2.5 -2.5 2.5 -2.5'></Coordinate>
                        <TextureCoordinate DEF='DefaultTextureCoordinate' point='0 0 1 0 1 1 0 1'></TextureCoordinate>
                    </IndexedFaceSet>
                    <Appearance>
                        <ImageTexture  url="./img/koalaF.jpg"></ImageTexture>
                        <TextureTransform DEF='Rotate180' rotation='3.14'></TextureTransform>
                        <material diffuseColor='0.8 0.8 0.8'></material>
                    </Appearance>
                </Shape>
                <Shape DEF='Back'>
                    <IndexedFaceSet coordIndex='3 2 6 7' texCoordIndex='0 1 2 3'>
                        <Coordinate USE='Points'></Coordinate>
                        <TextureCoordinate USE='DefaultTextureCoordinate'></TextureCoordinate>
                    </IndexedFaceSet>
                    <Appearance>
                        <ImageTexture  url="./img/koala.jpg"></ImageTexture>
                        <TextureTransform DEF='RotateRight' rotation='-1.57'></TextureTransform>
                        <material diffuseColor='0.8 0.8 0.8'></material>
                    </Appearance>
                </Shape>
                <Shape DEF='Left'>
                    <IndexedFaceSet coordIndex='7 6 5 4' texCoordIndex='0 1 2 3'>
                        <Coordinate USE='Points'></Coordinate>
                        <TextureCoordinate USE='DefaultTextureCoordinate'></TextureCoordinate>
                    </IndexedFaceSet>
                    <Appearance>
                        <ImageTexture  url="./img/koala.jpg"></ImageTexture>
                        <TextureTransform USE='RotateRight'></TextureTransform>
                        <material diffuseColor='0.8 0.8 0.8'></material>
                    </Appearance>
                </Shape>
                <Shape DEF='Right'>
                    <IndexedFaceSet coordIndex='0 1 2 3' texCoordIndex='0 1 2 3'>
                        <Coordinate USE='Points'></Coordinate>
                        <TextureCoordinate USE='DefaultTextureCoordinate'></TextureCoordinate>
                    </IndexedFaceSet>
                    <Appearance>
                        <ImageTexture  url="./img/koala.jpg"></ImageTexture>
                        <TextureTransform USE='RotateRight'></TextureTransform>
                        <material diffuseColor='0.8 0.8 0.8'></material>
                    </Appearance>
                </Shape>
                <Shape DEF='Top'>
                    <IndexedFaceSet coordIndex='0 3 7 4' texCoordIndex='0 1 2 3'>
                        <Coordinate USE='Points'></Coordinate>
                        <TextureCoordinate USE='DefaultTextureCoordinate'></TextureCoordinate>
                    </IndexedFaceSet>
                    <Appearance>
                        <ImageTexture  url="./img/koala.jpg"></ImageTexture>
                        <TextureTransform DEF='RotateLeft' rotation='1.57'></TextureTransform>
                        <material diffuseColor='0.8 0.8 0.8'></material>
                    </Appearance>
                </Shape>
                <Shape DEF='Bottom'>
                    <IndexedFaceSet coordIndex='1 5 6 2' texCoordIndex='0 1 2 3'>
                        <Coordinate USE='Points'></Coordinate>
                        <TextureCoordinate USE='DefaultTextureCoordinate'></TextureCoordinate>
                    </IndexedFaceSet>
                    <Appearance>
                        <ImageTexture  url="./img/koala.jpg"></ImageTexture>
                        <TextureTransform USE='Rotate180'></TextureTransform>
                        <material diffuseColor='0.8 0.8 0.8'></material>
                    </Appearance>
                </Shape>

            </Transform>
        </Transform>
    </scene>
</x3d>

</div>

...


```

JavaScript  
```JavaScript  

var chk = false;
var TMan = new N6LTimerMan();  //timer manager//タイマーマネージャー
var TimerID = -1;
var x3domRuntime;
jQuery(document).ready(function(){
  TimerID = TMan.add();
  GLoop(TimerID);  //set main loop//メインループセット
});

var bx = new N6LVector(new Array('1','0','0','8'), true);  //pos Box//Box座標
var bm = new N6LMatrix(4).UnitMat();  //mat Box//Box回転行列

var bp = new N6LVector([1, 0, 0, 8, 1, 0, 0, 0], true);  //pos Box//Box座標



//main loop//メインループ
function GLoop(id){
  //x3domRuntimeを保存
  if(x3domRuntime == undefined) x3domRuntime = document.getElementById('x3dabs').runtime;

  //lib test//ライブラリ検証
  //N6LVectorTest();  //N6LVector.Sphere4D()???
  //N6LMatrixTest();  //N6LMatrix.Diagonal & N6LMatrix.DiagonalMat???
  //N6LQuaternionTest();


//普通に行列
//  var MatWK = new N6LMatrix(4).UnitMat();
//  var v = new N6LVector(4, false);
//  //unit vector//単位ベクトル
//  var ax = new N6LVector(4, true).UnitVec(1);
//  var ay = new N6LVector(4, true).UnitVec(2);
//  var az = new N6LVector(4, true).UnitVec(3);
//
//  //rot mov obj//物体回転移動
//  MatWK = MatWK.RotAxis(ay, 1.0 * Math.PI / 180.0);  //around y axis rotate 1 degree//y軸回りに1度回転する回転行列を乗算
//  //test//ライブラリ行列変換検証
//  //ay.x[0] = 1.0 * Math.PI / 180.0;
//  //MatWK = MatWK.RotAxisVec(ay);  //around y axis rotate 1 degree//y軸回りに1度回転する回転行列を乗算
//  bx = MatWK.Mul(bx);  //pos Box multiply matrix//Box座標に回転行列を乗算して更新
//
//  //unit vector//単位ベクトル
//  ax = ax.UnitVec(1);
//  ay = ay.UnitVec(2);
//  az = az.UnitVec(3);
//  //rot obj//物体回転
//  MatWK = new N6LMatrix(bm);  //mat Box//Box回転行列
//  MatWK = MatWK.RotAxis(az, 3.0 * Math.PI / 180.0);  //around z axis rotate 3 degree//z軸回りに3度回転する回転行列を乗算
//  MatWK = MatWK.RotAxis(ay, 2.0 * Math.PI / 180.0);  //around y axis rotate 2 degree//y軸回りに2度回転する回転行列を乗算
//  bm = MatWK.RotAxis(ax, 1.0 * Math.PI / 180.0);     //around x axis rotate 1 degree//x軸回りに1度回転する回転行列を乗算
//
//  //bm = bm.Quaternion().Matrix().Vector().Matrix();  //test//ライブラリ行列相互変換検証
//  //var dt = new Array();
//  //bm = bm.InverseMat(dt).InverseMat(dt);  //test//ライブラリ行列変換検証
//
//  v = bm.Vector();  //rot vector//回転行列から回転ベクトルを取得
//
//  var angle = bm.EulerAngle(3, 2, 1);  //rotate order ZYX //回転順番 ZYX
//  var tbx = new N6LVector(bx);


//姿勢ベクトル演算
  var VecWK = new N6LVector([1,0,0,0,1,0,0,0],true);
  var v = new N6LVector(4, false);
  //unit vector//単位ベクトル
  var ax = new N6LVector(4, true).UnitVec(1);
  var ay = new N6LVector(4, true).UnitVec(2);
  var az = new N6LVector(4, true).UnitVec(3);

  //rot mov obj//物体回転移動
  var q = new N6LQuaternion().UnitQuat().RotAxisQuat(ay, 1.0 * Math.PI / 180.0);
  var pv = new N6LVector([1,0,0,0,q.q.x[0],q.q.x[1],q.q.x[2],q.q.x[3]], true)
  var pvb = new N6LVector([bp.x[0],bp.x[1],bp.x[2],bp.x[3],1,0,0,0], true);
  VecWK = pv.PosVecMul(pvb);  //around y axis rotate 1 degree//y軸回りに1度回転する回転行列を乗算

  //unit vector//単位ベクトル
  ax = ax.UnitVec(1);
  ay = ay.UnitVec(2);
  az = az.UnitVec(3);
  //rot obj//物体回転
  q = new N6LQuaternion().UnitQuat().RotAxisQuat(az, 3.0 * Math.PI / 180.0);
  pv = new N6LVector([1,0,0,0,q.q.x[0],q.q.x[1],q.q.x[2],q.q.x[3]], true)
  pvb = new N6LVector([VecWK.x[0],VecWK.x[1],VecWK.x[2],VecWK.x[3],bp.x[4],bp.x[5],bp.x[6],bp.x[7]], true);
  VecWK = pvb.PosVecMul(pv);  //around z axis rotate 3 degree//z軸回りに3度回転する回転行列を乗算
  q = new N6LQuaternion().UnitQuat().RotAxisQuat(ay, 2.0 * Math.PI / 180.0);
  pv = new N6LVector([1,0,0,0,q.q.x[0],q.q.x[1],q.q.x[2],q.q.x[3]], true)
  VecWK = VecWK.PosVecMul(pv);  //around z axis rotate 3 degree//z軸回りに3度回転する回転行列を乗算
  q = new N6LQuaternion().UnitQuat().RotAxisQuat(ax, 1.0 * Math.PI / 180.0);
  pv = new N6LVector([1,0,0,0,q.q.x[0],q.q.x[1],q.q.x[2],q.q.x[3]], true)
  bp = VecWK.PosVecMul(pv);  //around z axis rotate 3 degree//z軸回りに3度回転する回転行列を乗算


  var tbm = bp.PosVecMatrix();
  var tbx = tbm.Pos();
  var v = tbm.Vector();  //rot vector//回転行列から回転ベクトルを取得

  var angle = tbm.EulerAngle(3, 2, 1);  //rotate order ZYX //回転順番 ZYX

  
  //viewp(); //lookat//注視
  //moveobj(a, pyr);

  //apply x3dom
  var pos = tbx.ToX3DOM(true);
  var elm = document.getElementById('box0');
  elm.setAttribute('translation', pos.toString());
  var rot = v.ToX3DOM();
  elm = document.getElementById('box1');
  elm.setAttribute('rotation', rot.toString());

  //debug//デバッグ用
  elm = document.getElementById('debug');
  elm.innerText = 
  'EulerAngle(rotate per degree z(3)_y(2)_x(1))\n' + angle.x[0] + ' ' + Math.floor(angle.x[1] * 180.0 / Math.PI) + ' ' + Math.floor(angle.x[2] * 180.0 / Math.PI) + ' ' + Math.floor(angle.x[3] * 180.0 / Math.PI); 

  //elm.innerText = 
  //'テンキーで操縦\npyr = [' + pyr.x[1] + ', ' +pyr.x[2] + ', ' +pyr.x[3] + ']\nV = ' + V +' a = ' + a;

  //elm = document.getElementById('debug');
  //elm.innerText = 
  //bx.x[0] + ' ' + bx.x[1] + ' ' + bx.x[2] + ' ' + bx.x[3] + '\n\n' + 
  //bm.x[0].x[0] + ' ' + bm.x[0].x[1] + ' ' + bm.x[0].x[2] + ' ' + bm.x[0].x[3] + '\n' +
  //bm.x[1].x[0] + ' ' + bm.x[1].x[1] + ' ' + bm.x[1].x[2] + ' ' + bm.x[1].x[3] + '\n' +
  //bm.x[2].x[0] + ' ' + bm.x[2].x[1] + ' ' + bm.x[2].x[2] + ' ' + bm.x[2].x[3] + '\n' +
  //bm.x[3].x[0] + ' ' + bm.x[3].x[1] + ' ' + bm.x[3].x[2] + ' ' + bm.x[3].x[3];

  TMan.timer[id].setalerm(function() { GLoop(id); }, 50);  //reset main loop//メインループ再セット
}

//################################################################
//test code//以下、ライブラリテストコード
//################################################################

...


```
  
In the GLoop JavaScript code, there are a few approaches for the transformation:  
a direct matrix operation (commented out), and an orientation vector operation (currently active).  
Both achieve similar transformation results.  
We'll cover the simpler commented out matrix operation here, as it's conceptually similar.  
  
We are creating unit matrices and unit vectors for each axis.  

JavaScript  
  
```JavaScript  

//普通に行列
//  var MatWK = new N6LMatrix(4).UnitMat();
//  var v = new N6LVector(4, false);
//  //unit vector//単位ベクトル
//  var ax = new N6LVector(4, true).UnitVec(1);
//  var ay = new N6LVector(4, true).UnitVec(2);
//  var az = new N6LVector(4, true).UnitVec(3);

```  
  
Move the object in a circle  
  
JavaScript  
  
```JavaScript  

//  //rot mov obj//物体回転移動
//  MatWK = MatWK.RotAxis(ay, 1.0 * Math.PI / 180.0);  //around y axis rotate 1 degree//y軸回りに1度回転する回転行列を乗算
...
//  bx = MatWK.Mul(bx);  //pos Box multiply matrix//Box座標に回転行列を乗算して更新

```  
  
Rotate an object in place  
  
JavaScript  
  
```JavaScript  

//  //unit vector//単位ベクトル
//  ax = ax.UnitVec(1);
//  ay = ay.UnitVec(2);
//  az = az.UnitVec(3);
//  //rot obj//物体回転
//  MatWK = new N6LMatrix(bm);  //mat Box//Box回転行列
//  MatWK = MatWK.RotAxis(az, 3.0 * Math.PI / 180.0);  //around z axis rotate 3 degree//z軸回りに3度回転する回転行列を乗算
//  MatWK = MatWK.RotAxis(ay, 2.0 * Math.PI / 180.0);  //around y axis rotate 2 degree//y軸回りに2度回転する回転行列を乗算
//  bm = MatWK.RotAxis(ax, 1.0 * Math.PI / 180.0);     //around x axis rotate 1 degree//x軸回りに1度回転する回転行列を乗算

```  
  
Get rotation vector etc.  
  
JavaScript  
  
```JavaScript  

//  v = bm.Vector();  //rot vector//回転行列から回転ベクトルを取得
//
//  var angle = bm.EulerAngle(3, 2, 1);  //rotate order ZYX //回転順番 ZYX
//  var tbx = new N6LVector(bx);

```  
  
Apply the changes to x3dom and finally reset the main loop to continue.  
  
JavaScript  
  
```JavaScript  

  //apply x3dom
  var pos = tbx.ToX3DOM(true);
  var elm = document.getElementById('box0');
  elm.setAttribute('translation', pos.toString());
  var rot = v.ToX3DOM();
  elm = document.getElementById('box1');
  elm.setAttribute('rotation', rot.toString());

...

  TMan.timer[id].setalerm(function() { GLoop(id); }, 50);  //reset main loop//メインループ再セット


```  

---  
  
# rottest.htm  
# Coexistence with Three.js (3JS)  
  
---  
  
# test3js.htm  
[Back to Table of contents](#table-of-contents)  
[test3js.htm　Demo (External Link)](https://nas6.net/test3js.htm)  
[test3js.zip　ZipFile (External Link)](https://nas6.net/test3js.zip)  
  
Load the library and set the style in the ＜head＞ section.  
Write the ＜canvas＞ objects in the ＜body＞ section.  



HTML  
  
```HTML

<head>
...
<script src="./javascripts/nas6lib/timer.js"></script>
<script src="./javascripts/threejs/three.js"></script>

<style>
article, aside, dialog, figure, footer, header,
hgroup, menu, nav, section { display: block; }
#cnv0{
    position: absolute;
    float: left;
    top: 120px;
    left: 20px;
    background:#8080b0;
    border: 2px #000000 solid;
}
</style>

...

</head>
<body text="black" link="#3333cc" vlink="#663399" alink="#cc0000" bgcolor="#faebf1" background="./img/kumausagineko.jpg">

...

<div style = 'width:500px; height:250px; border: 0px; overflow:hidden;'>
  <canvas id="cnv0" name="cnv0" width="500" height="250"></canvas>
</div>


...


</body>

...


```
  
Init() creates a ThreeJS scene, adds a timer, and then calls Loop() to start the main loop.  
In Loop(), we directly manipulate the Three.js mesh's rotation. Unlike typical Three.js animations  
that often rely on requestAnimationFrame for browser-synced updates,  
here we use N6LTimerMan to drive the rendering loop at a fixed interval of 50 milliseconds.  
After rendering the scene, Loop() is reset via TMan.timer[id].setalerm() to continue the animation.   
  
JavaScript  
  
```JavaScript

window.addEventListener("DOMContentLoaded", init);//DOM読み込み終了後init()
var TMan = new N6LTimerMan();  //タイマーマネージャー
var TimerID = -1;

function init() {
  const width = 500;
  const height = 250;

  const renderer = new THREE.WebGLRenderer({
    canvas: document.querySelector("#cnv0")
  });
  renderer.setPixelRatio(window.devicePixelRatio);
  renderer.setSize(width, height);
  const scene = new THREE.Scene();
  const camera = new THREE.PerspectiveCamera(
    45,
    width / height,
    1,
    10000
  );
  camera.position.set(0, 0, 20);

  // 箱を作成
  const geometry = new THREE.BoxGeometry(5, 5, 5);
  const loader = new THREE.TextureLoader();
  const texture = loader.load('./img/koala.jpg');
  const textureF = loader.load('./img/koalaF.jpg');
  // マテリアルにテクスチャーを設定
  const materials = [
    new THREE.MeshStandardMaterial({map: textureF}),
    new THREE.MeshStandardMaterial({map: texture}),
    new THREE.MeshStandardMaterial({map: texture}),
    new THREE.MeshStandardMaterial({map: texture}),
    new THREE.MeshStandardMaterial({map: texture}),
    new THREE.MeshStandardMaterial({map: texture})
  ];
  // メッシュを作成
  const box = new THREE.Mesh(geometry, materials);
  box.position.set(0, 0, 8);
  scene.add(box);

  // 平行光源
  const light = new THREE.DirectionalLight(0xffffff);
  light.intensity = 2; // 光の強さを倍に
  light.position.set(1, 1, 1);
  // シーンに追加
  scene.add(light);

  TimerID = TMan.add();
  Loop(TimerID);  //メインループセット


 
  function Loop(id) {

    box.rotation.x += 1.0 * Math.PI / 180.0;//x軸回りに1度回転
    box.rotation.y += 2.0 * Math.PI / 180.0;//y軸回りに2度回転
    box.rotation.z += 3.0 * Math.PI / 180.0;//z軸回りに3度回転

    // レンダリング
    renderer.render(scene, camera);

    TMan.timer[id].setalerm(function() { Loop(id); }, 50);  //メインループセット
  }

<!--
/*
  // 初回実行
  Loop();

  function Loop() {
    requestAnimationFrame(Loop);

    box.rotation.x += 1.0 * Math.PI / 180.0;//x軸回りに1度回転
    box.rotation.y += 2.0 * Math.PI / 180.0;//y軸回りに2度回転
    box.rotation.z += 3.0 * Math.PI / 180.0;//z軸回りに3度回転

    renderer.render(scene, camera);
  }
*/
//-->

}


```






---  
  
# rottest3js.htm  
  * Input Handling (Keyboard)  
  * Advanced Topics  
    * Optimization Tips  
    * Debugging Numerical Issues  
    * Customization  
  * FAQ  

  
---  
  
[Back to Table of contents](#table-of-contents)  
  
