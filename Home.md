# Welcome to the NAS6LIB wiki!  
  
This wiki provides detailed information about NAS6LIB, including tutorials, architecture, advanced features, and detailed technical specifications.  
Please read the machine translation.  
  
---  
  
### Table of contents  

### * **Upcoming explanations**  
  * [Basic Tutorials](Basic Tutorials)  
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
* The main loop function.
* Gets the X3DOM view matrix, updates the rotation information based on it, and reflects it in the display field.
* It also resets the timer to run continuously.
* @param {number} id - timer ID
*/
function GLoop(id){
  // If X3DOM runtime is not yet initialized, wait until it is initialized
  if(x3domRuntime == undefined) {
    x3domRuntime = document.getElementById('x3dabs').runtime; // Get X3DOM runtime object
    TMan.timer[id].setalerm(function() { GLoop(id); }, 50); // Reset main loop after 50 ms
    return;
  }
  var elm = document.getElementById('viewp001'); // Get 'viewp001' element
  // Get inverse of X3DOM view matrix (world rotation matrix)
  var SWM = x3domRuntime.viewMatrix().inverse();
  // Convert X3DOM matrix to N6LMatrix object
  A = new N6LMatrix().FromX3DOM(SWM);

  // Get the radio button list named 'INV'
  var radioList = document.getElementsByName("INV");
  var dt = []; // Temporary variable that may be used when calculating the inverse matrix
  var rot = A.Vector(); // Calculate the rotation vector from matrix A

  // Set matrix A based on the radio button selection state
  if(radioList[0].checked) {
    // If the first radio button is checked (probably inverse matrix mode)
    A = rot.Matrix(); // Generate a matrix from the rotation vector
    A = A.InverseMat(dt); // Calculate the inverse of the generated matrix
  } else { 
    // Otherwise (normal mode)
    A = rot.Matrix(); // Generate a matrix from the rotation vector
  }

  // Calculate the Euler angles from matrix A
  var ea = A.EulerAngle(1,2,3);
  // Set the 'rotEA' element to the calculated Euler angles
  var elm = document.getElementById('rotEA');

  // Convert Euler angles to degrees, round with fr, and convert to string

  var str = String(Math.floor(ea.x[1]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[2]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[3]*(180.0/Math.PI)*fr)/fr);

  elm.value = str;

  // Recalculate rotation vector from updated matrix A

  rot = A.Vector();

  // Set calculated rotation vector to 'rot' element

  elm = document.getElementById('rot');

  // Round rotation vector components with fr, and convert to string

  str =   'true,4,'+String(Math.floor(rot.x[0]*fr)/fr)+','+String(Math.floor(rot.x[1]*fr)/fr)+','+String(Math.floor(rot.x[2]*fr)/fr)+','+String(Math.floor(rot.x[3]*fr)/fr);

  elm.value = str;

  // Calculate quaternion from matrix A

  var qt = A.Quaternion();

  // Set the calculated quaternion to the 'rotQT' element

  elm = document.getElementById('rotQT');

  // Round the quaternion components by fr and convert them to strings

  str = 'true,4,'+String(Math.floor(qt.q.x[0]*fr)/fr)+','+String(Math.floor(qt.q.x[1]*fr)/fr)+','+String(Math.floor(qt.q.x[2]*fr)/fr)+','+String(Math.floor(qt.q.x[3]*fr)/fr);
  elm.value = str;

  // Set the calculated matrix to the 'rotMT' element
  elm = document.getElementById('rotMT');
  // Round each element of the matrix by fr and convert it to a string including a newline code
  str = 'true,4\ntrue,4,'+String(Math.floor(A.x[0].x[0]*fr)/fr)+','+String(Math.floor(A.x[0].x[1]* fr)/fr)+','+String(Math.floor(A.x[0].x[2]*fr)/fr)+','+String(Math.floor(A.x[0].x[3]*fr)/fr) + '\ntrue,4,'+String(Math.floor(A.x[1].x[0]*fr)/fr)+','+String(Math.floor(A.x[1].x[1]*fr) /fr)+','+String(Math.floor(A.x[1].x[2]*fr)/fr)+','+String(Math.floor(A.x[1].x[3]*fr)/fr) + '\ntrue,4,'+String(Math.floor(A.x[2].x[0]*fr)/fr)+','+String(Math.floor(A.x[2].x[1]*fr) /fr)+','+String(Math.floor(A.x[2].x[2]*fr)/fr)+','+String(Math.floor(A.x[2].x[3]*fr)/fr) + '\ntrue,4,'+String(Math.floor(A.x[3].x[0]*fr)/fr)+','+String(Math.floor(A.x[3].x[1]*fr)/fr)+','+String(Math.floor(A.x[3].x[2]*fr)/fr)+','+String(Math.floor(A.x[3].x[3]*fr)/fr);
  elm.innerText = str; // Set innerText as well
  elm.value = str; // Set value as well

  // Check radio button selection (nothing done here, but perhaps a remnant of previous logic)
  if(radioList[0].checked) {
    ;
  } else {
    A = A.InverseMat(dt);
  }

  TMan.timer[id].setalerm(function() { GLoop(id); }, 50); // Reset the main loop after 50 milliseconds.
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

window.addEventListener("DOMContentLoaded", init);//After DOM loading is complete init()
var TMan = new N6LTimerMan(); //Timer manager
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
  const camera = new THREE.PerspectiveCamera(45,width / height,1,10000);
  camera.position.set(0, 0, 20);

  //Create a box
  const geometry = new THREE.BoxGeometry(5, 5, 5);
  const loader = new THREE.TextureLoader();
  const texture = loader.load('./img/koala.jpg');
  const textureF = loader.load('./img/koalaF.jpg');
  // Set texture to material
  const materials = [
    new THREE.MeshStandardMaterial({map: textureF}),
    new THREE.MeshStandardMaterial({map: texture}),
    new THREE.MeshStandardMaterial({map: texture}),
    new THREE.MeshStandardMaterial({map: texture}),
    new THREE.MeshStandardMaterial({map: texture})
  ];
  // Create mesh
  const box = new THREE.Mesh(geometry, materials);
  box.position.set(0, 0, 8);
  scene.add(box);

  // Directional light
  const light = new THREE.DirectionalLight(0xffffff);
  light.intensity = 2; // Double the light intensity
  light.position.set(1, 1, 1);
  // Add to scene
  scene.add(light);
  TimerID = TMan.add();
  Loop(TimerID); // Set main loop

  function Loop(id) {
    box.rotation.x += 1.0 * Math.PI / 180.0; // Rotate 1 degree around x-axis
    box.rotation.y += 2.0 * Math.PI / 180.0; // Rotate 2 degrees around y-axis
    box.rotation.z += 3.0 * Math.PI / 180.0; // Rotate 3 degrees around z-axis
    // Render
    renderer.render(scene, camera);
    TMan.timer[id].setalerm(function() { Loop(id); }, 50); // Set main loop
  }

<!--
/*
  // First execution
  Loop();

  function Loop() {
    requestAnimationFrame(Loop);

    box.rotation.x += 1.0 * Math.PI / 180.0;//Rotate 1 degree around the x axis
    box.rotation.y += 2.0 * Math.PI / 180.0;//Rotate 2 degrees around the y axis
    box.rotation.z += 3.0 * Math.PI / 180.0;//Rotate 3 degrees around the z axis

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
var TMan = new N6LTimerMan(); //timer manager//Timer manager
var TimerID = -1;

var fr = 1000;

var A = new N6LMatrix(4).UnitMat(); //mat view // Holds the pure rotation matrix before converting it to a Three.js view matrix (mainly for UI display)
var B = new N6LMatrix(4).UnitMat(); //mat view // Camera world transformation matrix (including position and rotation). Continuously updated and applied to the Three.js camera.
var la = new N6LVector(4, true).UnitVec(3); // lookAt vector (direction the camera is facing)
var up = new N6LVector(4, true).UnitVec(2); // up vector (upward direction of the camera)
var cr = new N6LVector(4, true).UnitVec(1); // right vector (right direction of the camera)
var tr = new N6LVector(4, true).UnitVec(0); // translation vector (position of the camera)
var pos = new N6LVector(4, true).UnitVec(0); // Vector for saving the current position of the camera (mainly used for restoration processing)
var pyr = new N6LVector([1, 0, 0, 0], true); // Accumulated angles of pitch (x), yaw (y), and roll (z) (for keyboard operation)

// Hit init when DOM loading is complete
window.addEventListener("DOMContentLoaded", init);

var renderer;
var camera;
var scene;

//Entry point
function init() {
  const width = 500;
  const height = 500;

  renderer = new THREE.WebGLRenderer({
    canvas: document.querySelector("#cnv0")
  });
  renderer.setPixelRatio(window.devicePixelRatio);
  renderer.setSize(width, height);
  scene = new THREE.Scene();
  camera = new THREE.PerspectiveCamera(45,width / height,1,10000);
  camera.position.set(0, 0, 20);

  // camera.projectionMatrix is ​​the Three.js projection matrix. It is converted to NAS6LIB format, but is not used directly in this demo.
  // Mainly for the purpose of initializing B as the camera's world transformation matrix.
  // Ideally, you should initialize B to match camera.position.set(0, 0, 20);.
  // Alternatively, you can initialize B to a pure identity matrix and construct B separately based on camera.position.
  var Proj = camera.projectionMatrix;
  B = B.From3JS(Proj); // Convert Three.js matrix to NAS6LIB format
  B = B.SetHomo(true); // Set W component of homogeneous coordinate to 1 and normalize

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

  // Directional light source
  const light = new THREE.DirectionalLight(0xffffff);
  light.intensity = 2; // Double the light intensity
  light.position.set(1, 1, 1);
  // Add to the scene
  scene.add(light);
  const alight = new THREE.AmbientLight( '#808080' );
  scene.add( alight );

  // Get the canvas element that creates the Three.js renderer
  // Example: document.getElementById('myCanvas') or renderer.domElement
  const canvasMS = renderer.domElement;

  let mouseX = 0;
  let mouseY = 0;

  let isDragging = false;
  let previousMouseX = 0;
  let previousMouseY = 0;

  canvasMS.addEventListener('mousedown', (event) => {
    if (event.button === 0) { // Left click (button === 0) 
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

      // Camera yaw and pitch sensitivity adjustment. Radians per 1px
      const rotationSpeed ​​= 0.005;

      // Mouse horizontal movement deltaX corresponds to camera yaw (around Y axis) rotation,
      // Mouse vertical movement deltaY corresponds to camera pitch (around X axis) rotation.
      // Sign is adjusted to match Three.js coordinate system and mouse operation direction.
      // Mouse delta (movement)
      const deltaX = currentMouseX - previousMouseX;
      const deltaY = currentMouseY - previousMouseY;

      // Calculate yaw and pitch angles
      // In Three.js, the Y axis is upwards, so pay attention to the sign of deltaY to match the up and down movement of the mouse with the pitch direction.

      const yawAngle = -deltaX * rotationSpeed; // Rotate around the Y axis (upward) when moving left and right
      const pitchAngle = -deltaY * rotationSpeed; // Rotate around the X axis (horizontal) when moving up and down

      // Temporarily copy the camera's world matrix (B),
      // Treat it as a view matrix (camera perspective) or world matrix (object perspective) by taking the inverse matrix as necessary
      //Camera world matrix
      var matWK = new N6LMatrix(B);
      var radioList = document.getElementsByName("INV"); // Inverts depending on the state of the "INV" radio button
      var dt = []; // Dummy variable for the InverseMat function (can be deleted if not used)
      if(radioList[0].checked) {
        ;// If radioList[0] is checked, matWK is treated as the camera's world matrix.
      } else {
        // If radioList[0] is not checked, convert matWK to the view matrix (inverse matrix).
        matWK = matWK.InverseMat(dt);
      }

      // Get the camera's current local axes (X, Y, Z) from matWK.
      // These axes are based on the camera's current orientation, allowing accurate rotation at any pose.
      // Note the correspondence between N6LMatrix indexes and axes (e.g. x[3] is the Z axis, x[2] is the Y axis).
      // Three.js uses a column-major matrix (mat.elements[0] is the X component of the X axis).
      // Get the axis assuming that NAS6LIB's N6LMatrix.x[index] returns a column vector.
      // az = new N6LVector(matWK.x[2]); // Camera Z axis (forward) - Three.js Z axis (col 2)
      // ay = new N6LVector(matWK.x[1]); // Camera Y axis (up) - Three.js Y axis (col 1)
      // ax = ay.Cross(az); // Camera X axis (right) - In a right-handed system, the cross product of the Y and Z axes is the X axis
      // The order is different between 3JS and NAS6LIB as shown above
      var az = new N6LVector(matWK.x[3]); // Camera Z axis (forward)
      az = az.SetHomo(true);
      var ay = new N6LVector(matWK.x[2]); // Camera Y axis (up)
      ay = ay.SetHomo(true);
      var ax = az.Cross(ay); // Camera X axis (right). Right-handed system: (forward x up) = left, (up x forward) = Right. Matches NAS6LIB's Cross implementation.
      ax = ax.SetHomo(true);

      // Apply yaw rotation (around Y axis)
      // matWK uses quaternions internally, avoiding gimbal lock issues
      matWK = matWK.RotAxis(ay, yawAngle * 1.0);

      // ★IMPORTANT: Since matWK has been updated by the yaw rotation, recalculate the local axis as well.
      // This ensures that the next pitch rotation is around the correct X axis of the current camera.
      // (Not necessary for small angles, but required to avoid glitches (twisting) at large angles or with continuous operations)
      az = new N6LVector(matWK.x[3]);
      az = az.SetHomo(true);
      ay = new N6LVector(matWK.x[2]);
      ay = ay.SetHomo(true);
      ax = az.Cross(ay);
      ax = ax.SetHomo(true);

      // Apply pitch rotation (around X axis)
      matWK = matWK.RotAxis(ax, pitchAngle * -1.0);

      matWK = matWK.NormalMat(); // Normalize matrix (to avoid scale/shear accumulation)

      //update
      if(radioList[0].checked) {
        ;
      }
      else {
        matWK = matWK.InverseMat(dt);
      }
      // matWK = matWK.SetCol(0,new N6LVector([1,1,1,1])); // This line may not be needed for some purposes
      // matWK = matWK.SetHomo(true); // Normalize W component

      // Save final camera world matrix in B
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

  // It's more robust if you also add a mouseup event to the window in case you release the mouse outside the canvas
  window.addEventListener('mouseup', () => {
    isDragging = false;
  });

  TimerID = TMan.add();
  Loop(TimerID);

  //main loop//Main loop
  function Loop(id){

    //Camera world matrix
    var matWK = new N6LMatrix(B);
    var radioList = document.getElementsByName("INV");
    var dt = [];
    if(radioList[0].checked) {
      ;
    }
    else {
      matWK = matWK.InverseMat(dt);
    }

    var az = new N6LVector(matWK.x[3]); //Camera Z-axis row
    az = az.SetHomo(true);
    var ay = new N6LVector(matWK.x[2]); //Camera Y-axis row
    ay = ay.SetHomo(true);
    var ax = az.Cross(ay); //Camera X-axis row
    ax = ax.SetHomo(true);

    // ... (Axis acquisition and rotation processing almost the same as in the mousemove event) ...

    // Yaw pitch roll rotation (rotation based on input value from text box)
    // The loop function applies the accumulated value of pyr as a small angle every frame,
    // Since omitting to reacquire the axis after each rotation is unlikely to cause any problems (in appearance).
    // However, strictly speaking, it is most accurate to update the axis sequentially, as with mousemove.
    // matWK = matWK.RotAxis(az, pyr.x[3] * -1.0); // Roll (around Z axis)
    matWK = matWK.RotAxis(ay, pyr.x[2] * -1.0); // Yaw (around Y axis)
    matWK = matWK.RotAxis(ax, pyr.x[1] * -1.0); // Pitch (around X axis)
    matWK = matWK.NormalMat();
    //update
    if(radioList[0].checked) {
      ;
    } else {
      matWK = matWK.InverseMat(dt);
    }
    matWK = matWK.SetCol(0,new N6LVector([1,1,1,1]));
    matWK = matWK.SetHomo(true);
    B = new N6LMatrix(matWK);
    tr = new N6LVector(matWK.x[0]);
    tr = tr.SetHomo(true);
    up = new N6LVector(matWK.x[2]);
    up = up.SetHomo(true);
    la ​​= new N6LVector(matWK.x[3]);
    la ​​= la.SetHomo(true);
    A = matWK.TransposedMat().TranslatedMat(tr.Mul(-1)).ScaleMat(new N6LVector([1,1,1,-1],true)).TransposedMat();
    //This is for updating the output text box, so it may be better to insert the homogeneous element w=1
    A = A.SetCol(0,new N6LVector([1,1,1,1]));
    A = A.SetHomo(true);

    var rot = matWK.Vector();
    //reset
    pyr = new N6LVector([1, 0, 0, 0], true); 


    //Get rotation information and update text box 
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
    str = 'true,4\ntrue,4,'+String(Math.floor(A.x[0].x[0]*fr)/fr)+','+String(Math.floor(A.x[0].x[1]* fr)/fr)+','+String(Math.floor(A.x[0].x[2]*fr)/fr)+','+String(Math.floor(A.x[0].x[3]*fr)/fr) + '\ntrue,4,'+String(Math.floor(A.x[1].x[0]*fr)/fr)+','+String(Math.floor(A.x[1].x[1]*fr) /fr)+','+String(Math.floor(A.x[1].x[2]*fr)/fr)+','+String(Math.floor(A.x[1].x[3]*fr)/fr) + '\ntrue,4,'+String(Math.floor(A.x[2].x[0]*fr)/fr)+','+String(Math.floor(A.x[2].x[1]*fr) /fr)+','+String(Math.floor(A.x[2].x[2]*fr)/fr)+','+String(Math.floor(A.x[2].x[3]*fr)/fr) + '\ntrue,4,'+String(Math.floor(A.x[3].x[0]*fr)/fr)+','+String(Math.floor(A.x[3].x[1]*fr)/fr)+','+String(Math.floor(A.x[3].x[2]*fr)/fr)+','+String(Math.floor(A.x[3].x[3]*fr)/fr);
    elm.innerText = str;
    elm.value = str;

    // A is a pure rotation matrix for UI display, and only the rotation part is extracted from B (including position information)
    // Extract the information required by Three.js from the NAS6LIB matrix to set it to the Three.js camera
    // (tr: position, up: up vector, la: focus point (lookAt) vector)
    camera.position.set(tr.x[1], tr.x[2], tr.x[3]); // The order of NAS6L vectors is W, X, Y, Z, so it maps to Three.js's X, Y, Z
    camera.up.set(up.x[1], up.x[2], up.x[3]); // The order of NAS6L vectors is W, X, Y, Z, so it maps to Three.js's X, Y, Z
    camera.lookAt(la.x[1], la.x[2], la.x[3]); // The order of NAS6L vectors is W, X, Y, Z, so it maps to Three.js's X, Y, Z

    // Render
    renderer.render(scene, camera);

    TMan.timer[id].setalerm(function() { Loop(id); }, 50); // Main loop set
  }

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
  
