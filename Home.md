# Welcome to the NAS6LIB wiki!  
  
This wiki provides detailed information about NAS6LIB, including tutorials, architecture, advanced features, and detailed technical specifications.  
Please read the machine translation.  
  
---  
  
### Table of contents  

### * **Upcoming explanations**  
  * Basic Tutorials  
    * [Minimal tutorial](#minimal-tutorial) **[Already written]**  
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
      * [Building the main thread](#building-the-main-thread) **[Already written]**  
  * Physics Simulations (Kepler & Runge-Kutta)  
    * Kepler Equations  
    * Runge-Kutta Method  
  * Integration with 3D Rendering Libraries  
    * Coexistence with X3DOM  
      * [testpoly.htm](#testpolyhtm) **[Already written]**  
      * [rottest.htm](#rottesthtm) **[Already written]**  
    * Coexistence with Three.js (3JS)  
      * [test3js.htm](#test3jshtm) **[Already written]**  
      * [rottest3js.htm](#rottest3jshtm) **[Already written]**  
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
[Back to Table of contents](#table-of-contents)  
[rottest.htm　Demo (External Link)](https://nas6.net/rottest.htm)  
[rottestWithX3DOMAndThreeJS.zip　ZipFile (External Link)](https://nas6.net/rottestWithX3DOMAndThreeJS.zip)  
  
Creating a scene with x3d (Note: the skybox image must be flipped horizontally and the z-axis position must be inverted)  
  
HTML  
  
```HTML

...

<div style = 'width:500px; height:500px; border: 0px; overflow:hidden;'>

<x3d id='x3dabs' width='500px' height='500px'>
    <scene>

        <Viewpoint id='viewp001' position='0 0 0' orientation='0 1 0 0' description='camera'></Viewpoint>
        <background skyColor='0.4 0.4 0.5' backUrl='"./img/MirrorSkyBoxPZ.png"' bottomUrl='"./img/MirrorSkyBoxNY.png"' frontUrl='"./img/MirrorSkyBoxNZ.png"' leftUrl='"./img/MirrorSkyBoxNX.png"' rightUrl='"./img/MirrorSkyBoxPX.png"' topUrl='"./img/MirrorSkyBoxPY.png"'></background>
	<directionalLight id="directional" direction='1 -1 1' on ="TRUE" intensity='1.0' shadowIntensity='0.0'></directionalLight> 
	
    </scene>
</x3d>

</div>

...


```

The main loop looks like this.  
  
JavaScript  
  
```JavaScript  

...

/**
 * メインループ関数。
 * X3DOMのビュー行列を取得し、それを元に回転情報を更新し、表示フィールドに反映します。
 * また、タイマーを再設定して継続的に実行されます。
 * @param {number} id - タイマーID
 */
function GLoop(id){
  // X3DOMランタイムがまだ初期化されていない場合は、初期化されるまで待機
  if(x3domRuntime == undefined) {
    x3domRuntime = document.getElementById('x3dabs').runtime; // X3DOMランタイムオブジェクトを取得
    TMan.timer[id].setalerm(function() { GLoop(id); }, 50); // 50ミリ秒後にメインループを再設定
    return;
  }

  var elm = document.getElementById('viewp001'); // 'viewp001'要素を取得

  // X3DOMのビュー行列の逆行列（ワールド回転行列）を取得
  var SWM = x3domRuntime.viewMatrix().inverse();
  // X3DOM行列をN6LMatrixオブジェクトに変換
  A = new N6LMatrix().FromX3DOM(SWM);

  // 'INV'という名前のラジオボタンリストを取得
  var radioList = document.getElementsByName("INV");
  var dt = []; // 逆行列計算時に使用される可能性のある一時変数
  var rot = A.Vector(); // 行列Aから回転ベクトルを計算

  // ラジオボタンの選択状態に基づいて行列Aを設定
  if(radioList[0].checked) { // 最初のラジオボタンがチェックされている場合（おそらく逆行列モード）
    A = rot.Matrix(); // 回転ベクトルから行列を生成
    A = A.InverseMat(dt); // 生成した行列の逆行列を計算
  } else { // それ以外の場合（通常モード）
    A = rot.Matrix(); // 回転ベクトルから行列を生成
  }

  // 行列Aからオイラー角を計算
  var ea = A.EulerAngle(1,2,3);
  // 'rotEA'要素に計算されたオイラー角を設定
  var elm = document.getElementById('rotEA');
  // オイラー角を度数法に変換し、frで丸めて文字列に変換
  var str = String(Math.floor(ea.x[1]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[2]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[3]*(180.0/Math.PI)*fr)/fr);
  elm.value = str;

  // 更新された行列Aから回転ベクトルを再計算
  rot = A.Vector();
  // 'rot'要素に計算された回転ベクトルを設定
  elm = document.getElementById('rot');
  // 回転ベクトルの成分をfrで丸めて文字列に変換
  str = 'true,4,'+String(Math.floor(rot.x[0]*fr)/fr)+','+String(Math.floor(rot.x[1]*fr)/fr)+','+String(Math.floor(rot.x[2]*fr)/fr)+','+String(Math.floor(rot.x[3]*fr)/fr);
  elm.value = str;

  // 行列Aからクォータニオンを計算
  var qt = A.Quaternion();
  // 'rotQT'要素に計算されたクォータニオンを設定
  elm = document.getElementById('rotQT');
  // クォータニオンの成分をfrで丸めて文字列に変換
  str = 'true,4,'+String(Math.floor(qt.q.x[0]*fr)/fr)+','+String(Math.floor(qt.q.x[1]*fr)/fr)+','+String(Math.floor(qt.q.x[2]*fr)/fr)+','+String(Math.floor(qt.q.x[3]*fr)/fr);
  elm.value = str;

  // 'rotMT'要素に計算された行列を設定
  elm = document.getElementById('rotMT');
  // 行列の各成分をfrで丸めて、改行コードを含む文字列に変換
  str = 'true,4\ntrue,4,'+String(Math.floor(A.x[0].x[0]*fr)/fr)+','+String(Math.floor(A.x[0].x[1]*fr)/fr)+','+String(Math.floor(A.x[0].x[2]*fr)/fr)+','+String(Math.floor(A.x[0].x[3]*fr)/fr) +
        '\ntrue,4,'+String(Math.floor(A.x[1].x[0]*fr)/fr)+','+String(Math.floor(A.x[1].x[1]*fr)/fr)+','+String(Math.floor(A.x[1].x[2]*fr)/fr)+','+String(Math.floor(A.x[1].x[3]*fr)/fr) +
        '\ntrue,4,'+String(Math.floor(A.x[2].x[0]*fr)/fr)+','+String(Math.floor(A.x[2].x[1]*fr)/fr)+','+String(Math.floor(A.x[2].x[2]*fr)/fr)+','+String(Math.floor(A.x[2].x[3]*fr)/fr) +
        '\ntrue,4,'+String(Math.floor(A.x[3].x[0]*fr)/fr)+','+String(Math.floor(A.x[3].x[1]*fr)/fr)+','+String(Math.floor(A.x[3].x[2]*fr)/fr)+','+String(Math.floor(A.x[3].x[3]*fr)/fr);
  elm.innerText = str; // innerTextも設定
  elm.value = str; // valueも設定

  // ラジオボタンの選択状態を確認 (ここでは何もしないが、以前のロジックの名残か)
  if(radioList[0].checked) {
    ;
  } else {
    A = A.InverseMat(dt);
  }

  TMan.timer[id].setalerm(function() { GLoop(id); }, 50); // 50ミリ秒後にメインループを再設定
}

...


```  
  
---  
  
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
[Back to Table of contents](#table-of-contents)  
[rottest3js.htm　Demo (External Link)](https://nas6.net/rottest3js.htm)  
[rottestWithX3DOMAndThreeJS.zip　ZipFile (External Link)](https://nas6.net/rottestWithX3DOMAndThreeJS.zip)  
  
The init() and Loop() look like this.  
  
JavaScript  
  
```JavaScript  

var chk = false;
var TMan = new N6LTimerMan();  //timer manager//タイマーマネージャー

var fr = 1000;

var A = new N6LMatrix(4).UnitMat();  //mat view // Three.jsのビュー行列に変換する前の、純粋な回転行列を保持 (主にUI表示用)
var B = new N6LMatrix(4).UnitMat();  //mat view // カメラのワールド変換行列（位置と回転を含む）。継続的に更新され、Three.jsカメラに適用される。
var la = new N6LVector(4, true).UnitVec(3);  // lookAtベクトル (カメラの向いている方向)
var up = new N6LVector(4, true).UnitVec(2);  // upベクトル (カメラの上方向)
var cr = new N6LVector(4, true).UnitVec(1);  // rightベクトル (カメラの右方向)
var tr = new N6LVector(4, true).UnitVec(0);  // translationベクトル (カメラの位置)
var pos = new N6LVector(4, true).UnitVec(0); // カメラの現在位置を保存するためのベクトル（主に復元処理で使用）
var pyr = new N6LVector([1, 0, 0, 0], true); // ピッチ(x), ヨー(y), ロール(z)の累積角（キーボード操作用）

//DOMのロード終了でinitを叩く
window.addEventListener("DOMContentLoaded", init);

var renderer;
var camera;
var scene;

//エントリーポイント
function init() {
  const width = 500;
  const height = 500;

  renderer = new THREE.WebGLRenderer({
    canvas: document.querySelector("#cnv0")
  });
  renderer.setPixelRatio(window.devicePixelRatio);
  renderer.setSize(width, height);
  scene = new THREE.Scene();
  camera = new THREE.PerspectiveCamera(
    45,
    width / height,
    1,
    10000
  );
  camera.position.set(0, 0, 20);

  // camera.projectionMatrix はThree.jsの射影行列。NAS6LIB形式に変換しているが、このデモでは直接使用されていない。
  // 主にBをカメラのワールド変換行列として初期化する目的。
  // camera.position.set(0, 0, 20); と一致するようにBを初期化するのが理想的。
  // ここでのBの初期化は、純粋な単位行列にしておき、別途camera.positionを基にBを構築する方法も考えられる。
  var Proj = camera.projectionMatrix;
  B = B.From3JS(Proj); // Three.jsの行列をNAS6LIB形式に変換
  B = B.SetHomo(true); // ホモジニアス座標のW成分を1に設定し、正規化

  const geometry = new THREE.BoxGeometry(5, 5, 5);
  const loader = new THREE.TextureLoader();

  path = "./img/skybox";
  format = '2.jpg';
  urls = [
    path + 'px' + format, path + 'nx' + format,
    path + 'py' + format, path + 'ny' + format,
    path + 'pz' + format, path + 'nz' + format
  ];

  tCube = new THREE.CubeTextureLoader().load( urls );
  scene.background = tCube;


  // 平行光源
  const light = new THREE.DirectionalLight(0xffffff);
  light.intensity = 2; // 光の強さを倍に
  light.position.set(1, 1, 1);
  // シーンに追加
  scene.add(light);
  const alight = new THREE.AmbientLight( '#808080' );
  scene.add( alight );




  // Three.jsのレンダラーを作成しているキャンバス要素を取得
  // 例: document.getElementById('myCanvas') や renderer.domElement
  const canvasMS = renderer.domElement;

  let mouseX = 0;
  let mouseY = 0;

  let isDragging = false;
  let previousMouseX = 0;
  let previousMouseY = 0;

  canvasMS.addEventListener('mousedown', (event) => {
    if (event.button === 0) { // 左クリック (button === 0)
      isDragging = true;
      const rect = canvasMS.getBoundingClientRect();
      previousMouseX = event.pageX - rect.left;
      previousMouseY = event.pageY - rect.top;
    }
  });

  canvasMS.addEventListener('mousemove', (event) => {
    if (isDragging) {
      const rect = canvasMS.getBoundingClientRect();
      const currentMouseX = event.pageX - rect.left;
      const currentMouseY = event.pageY - rect.top;

      // カメラのヨー・ピッチの感度調整用。1pxあたりのラジアン
      const rotationSpeed = 0.005;

      // マウスの水平移動量 deltaX はカメラのヨー（Y軸周り）回転に、
      // 垂直移動量 deltaY はカメラのピッチ（X軸周り）回転に対応。
      // 符号はThree.jsの座標系とマウス操作の方向に合わせて調整。
      // マウスのデルタ（移動量）
      const deltaX = currentMouseX - previousMouseX;
      const deltaY = currentMouseY - previousMouseY;

      // ヨーとピッチの角度を計算
      // Three.jsはY軸が上方向なので、マウスの上下移動とピッチの方向を合わせるためdeltaYの符号に注意
      const yawAngle = -deltaX * rotationSpeed; // 左右移動でY軸(上方向)周りに回転
      const pitchAngle = -deltaY * rotationSpeed; // 上下移動でX軸(横方向)周りに回転

      // カメラのワールド行列（B）を一時的にコピーし、
      // 必要に応じて逆行列を取ることでビュー行列（カメラ視点）またはワールド行列（オブジェクト視点）として扱う
      //カメラワールド行列
      var matWK = new N6LMatrix(B);
      var radioList = document.getElementsByName("INV"); // "INV"ラジオボタンの状態に応じて反転
      var dt = []; // InverseMat関数用のダミー変数（使用しないなら削除しても良い）
      if(radioList[0].checked) {
        ;// radioList[0]がチェックされている場合、matWKはカメラのワールド行列として扱う
      } else {
        // radioList[0]がチェックされていない場合、matWKをビュー行列（逆行列）に変換
        matWK = matWK.InverseMat(dt);
      }

      // カメラの現在のローカル軸（X, Y, Z）をmatWKから取得
      // これらの軸は、カメラの現在の向きに基づいているため、どんな姿勢でも正確な回転を可能にする
      // N6LMatrixのインデックスと軸の対応に注意（例: x[3]がZ軸、x[2]がY軸）
      // Three.jsは列優先行列 (mat.elements[0]はX軸のX成分)。
      // NAS6LIBのN6LMatrix.x[index]が列ベクトルを返す前提で軸を取得。
      // az = new N6LVector(matWK.x[2]); // カメラZ軸 (前方) - Three.jsのZ軸(col 2)
      // ay = new N6LVector(matWK.x[1]); // カメラY軸 (上方) - Three.jsのY軸(col 1)
      // ax = ay.Cross(az); // カメラX軸 (右方) - 右手系でY軸とZ軸の外積がX軸
      // 3JSとNAS6LIBでは↑↓のようにオーダーが違います
      var az = new N6LVector(matWK.x[3]); // カメラZ軸 (前方)
      az = az.SetHomo(true);
      var ay = new N6LVector(matWK.x[2]); // カメラY軸 (上方)
      ay = ay.SetHomo(true);
      var ax = az.Cross(ay); // カメラX軸 (右方)。右手系: (前方 x 上方) = 左方、(上方 x 前方) = 右方。NAS6LIBのCrossの実装と一致させる。
      ax = ax.SetHomo(true);

      // ヨー回転を適用 (Y軸周り)
      // matWKは内部でクォータニオンを使用しており、ジンバルロックの問題を回避する
      matWK = matWK.RotAxis(ay, yawAngle * 1.0);

      // ★重要: ヨー回転によりmatWKが更新されたため、ローカル軸も再計算する。
      // これにより、次のピッチ回転が現在のカメラの正確なX軸周りに行われる。
      // (微小な角度であれば不要だが、大きな角度や連続的な操作で不具合（ねじれ）を回避するため必須)
      az = new N6LVector(matWK.x[3]);
      az = az.SetHomo(true);
      ay = new N6LVector(matWK.x[2]);
      ay = ay.SetHomo(true);
      ax = az.Cross(ay);
      ax = ax.SetHomo(true);

      // ピッチ回転を適用 (X軸周り)
      matWK = matWK.RotAxis(ax, pitchAngle * -1.0);

      matWK = matWK.NormalMat(); // 行列の正規化（スケールやせん断の蓄積を防ぐため）

      //update
      if(radioList[0].checked) {
        ;
      }
      else {
        matWK = matWK.InverseMat(dt);
      }
      // matWK = matWK.SetCol(0,new N6LVector([1,1,1,1])); // この行は目的によっては不要になる可能性あり
      // matWK = matWK.SetHomo(true); // W成分の正規化

      // 最終的なカメラのワールド行列をBに保存
      B = new N6LMatrix(matWK);

      previousMouseX = currentMouseX;
      previousMouseY = currentMouseY;
    }
  });

  canvasMS.addEventListener('mouseup', (event) => {
    if (event.button === 0) {
      isDragging = false;
    }
  });

  // キャンバス外でマウスを離した場合に備えて、windowにもmouseupイベントを追加するとより頑健
  window.addEventListener('mouseup', () => {
    isDragging = false;
  });





  TMan.add();

  //main loop//メインループ
  function Loop(id){

  //カメラワールド行列
  var matWK = new N6LMatrix(B);
  var radioList = document.getElementsByName("INV");
  var dt = [];
  if(radioList[0].checked) {
    ;
  }
  else {
    matWK = matWK.InverseMat(dt);
  }

  var az = new N6LVector(matWK.x[3]);     //カメラZ軸行
  az = az.SetHomo(true);
  var ay = new N6LVector(matWK.x[2]);     //カメラY軸行
  ay = ay.SetHomo(true);
  var ax = az.Cross(ay);                  //カメラX軸行
  ax = ax.SetHomo(true);


  // ... (mousemoveイベント内とほぼ同様の軸取得・回転処理) ...

  // ヨーピッチロール回転 (テキストボックスからの入力値による回転)
  // Loop関数はpyrの累積値を微小な角度として毎フレーム適用するため、
  // 各回転後の軸の再取得は省略しても（見た目上）問題になりにくい。
  // しかし、厳密にはmousemoveと同様に逐次軸を更新するのが最も正確。
  matWK = matWK.RotAxis(az, pyr.x[3] * -1.0); // ロール (Z軸周り)
  matWK = matWK.RotAxis(ay, pyr.x[2] * -1.0); // ヨー (Y軸周り)
  matWK = matWK.RotAxis(ax, pyr.x[1] * -1.0); // ピッチ (X軸周り)

  matWK = matWK.NormalMat();

  //update
  if(radioList[0].checked) {
    ;
  }
  else {
    matWK = matWK.InverseMat(dt);
  }
  matWK = matWK.SetCol(0,new N6LVector([1,1,1,1]));
  matWK = matWK.SetHomo(true);
  B = new N6LMatrix(matWK);
  tr = new N6LVector(matWK.x[0]);
  tr = tr.SetHomo(true);
  up = new N6LVector(matWK.x[2]);
  up = up.SetHomo(true);
  la = new N6LVector(matWK.x[3]);
  la = la.SetHomo(true);
  A = matWK.TransposedMat().TranslatedMat(tr.Mul(-1)).ScaleMat(new N6LVector([1,1,1,-1],true)).TransposedMat();
  //出力用テキストボックス更新のためのAなので同次要素w=1を入れたほうがいいかも
  A = A.SetCol(0,new N6LVector([1,1,1,1]));
  A = A.SetHomo(true);

  var rot = matWK.Vector();
  //reset
  pyr = new N6LVector([1, 0, 0, 0], true); 


  //回転情報を取得してテキストボックスを更新
  var ea = A.EulerAngle(1,2,3);
  var elm = document.getElementById('rotEA');
  var str = String(Math.floor(ea.x[1]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[2]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[3]*(180.0/Math.PI)*fr)/fr);
  elm.value = str;

  rot = A.Vector();
  elm = document.getElementById('rot');
  str = 'true,4,'+String(Math.floor(rot.x[0]*fr)/fr)+','+String(Math.floor(rot.x[1]*fr)/fr)+','+String(Math.floor(rot.x[2]*fr)/fr)+','+String(Math.floor(rot.x[3]*fr)/fr);
  elm.value = str;

  var qt = A.Quaternion();
  elm = document.getElementById('rotQT');
  str = 'true,4,'+String(Math.floor(qt.q.x[0]*fr)/fr)+','+String(Math.floor(qt.q.x[1]*fr)/fr)+','+String(Math.floor(qt.q.x[2]*fr)/fr)+','+String(Math.floor(qt.q.x[3]*fr)/fr);
  elm.value = str;

  elm = document.getElementById('rotMT');
  str = 'true,4\ntrue,4,'+String(Math.floor(A.x[0].x[0]*fr)/fr)+','+String(Math.floor(A.x[0].x[1]*fr)/fr)+','+String(Math.floor(A.x[0].x[2]*fr)/fr)+','+String(Math.floor(A.x[0].x[3]*fr)/fr) +
        '\ntrue,4,'+String(Math.floor(A.x[1].x[0]*fr)/fr)+','+String(Math.floor(A.x[1].x[1]*fr)/fr)+','+String(Math.floor(A.x[1].x[2]*fr)/fr)+','+String(Math.floor(A.x[1].x[3]*fr)/fr) +  
        '\ntrue,4,'+String(Math.floor(A.x[2].x[0]*fr)/fr)+','+String(Math.floor(A.x[2].x[1]*fr)/fr)+','+String(Math.floor(A.x[2].x[2]*fr)/fr)+','+String(Math.floor(A.x[2].x[3]*fr)/fr) +  
        '\ntrue,4,'+String(Math.floor(A.x[3].x[0]*fr)/fr)+','+String(Math.floor(A.x[3].x[1]*fr)/fr)+','+String(Math.floor(A.x[3].x[2]*fr)/fr)+','+String(Math.floor(A.x[3].x[3]*fr)/fr);
  elm.innerText = str;
  elm.value = str;




  // AはUI表示用の純粋な回転行列として、B（位置情報含む）から回転部分のみを抽出
  // Three.jsのカメラに設定するため、NAS6LIBの行列からThree.jsが必要とする情報を抽出
  // (tr: 位置, up: 上方向ベクトル, la: 注視点（lookAt）ベクトル)
  camera.position.set(tr.x[1], tr.x[2], tr.x[3]); // NAS6LベクトルのW,X,Y,ZのオーダーなのでThree.jsのX,Y,Zにマッピング
  camera.up.set(up.x[1], up.x[2], up.x[3]); // NAS6LベクトルのW,X,Y,ZのオーダーなのでThree.jsのX,Y,Zにマッピング
  camera.lookAt(la.x[1], la.x[2], la.x[3]); // NAS6LベクトルのW,X,Y,ZのオーダーなのでThree.jsのX,Y,Zにマッピング


    // レンダリング
    renderer.render(scene, camera);

    TMan.timer[id].setalerm(function() { Loop(id); }, 50);  //メインループセット
  }

  Loop(0);
}

...

```
  
---  
  
  * Input Handling (Keyboard)  
  * Advanced Topics  
    * Optimization Tips  
    * Debugging Numerical Issues  
    * Customization  
  * FAQ  

  
---  
  
[Back to Table of contents](#table-of-contents)  
  
