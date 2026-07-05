# 3Dレンダリングライブラリとの統合  
[目次に戻る](Home‐Japanese#目次)  
  
このセクションでは、**NAS6LIB** を、**X3DOM** や **Three.js** などの一般的なWebベースの  
3Dレンダリングライブラリと効果的に統合する方法について説明します。  
NAS6LIB の堅牢な数学的および物理学的機能が、これらのレンダリング環境内で  
3Dシーンの変形、カメラ制御、オブジェクトの移動をどのように制御できるかを示します。  
  
コンソールでNAS6LIBの基本操作をテストできるシンプルなページとファイルセットです。  
**Three.jsやX3DOMなどの3Dレンダリングライブラリとの最小限の統合サンプルも含まれています。**  
コメントを有効にしてテストコードを追加し、ご利用ください。  
[TestPage　ZipFile (External Link)](https://nas6.net/TestPage.zip)  
[testpage000 DEMO (External Link)](https://nas6.net/testpage000.htm)  
[test3JS000 DEMO (External Link)](https://nas6.net/test3JS000.htm)  
[testX3DOM000 DEMO (External Link)](https://nas6.net/testX3DOM000.htm)  
  
# 一般的な配置ルールでNAS6LIBにアクセスする  
  
プロジェクトテンプレートを表示するには、少し上にスクロールしてください。  
  
NAS6LIB は、先頭に w が付く独自の配置規則を持っていますが、一般的な配置規則でアクセスすることもできます。  
  
```JavaScript

//アクセサテスト

var v = new N6LVector().Create([1,2,3,4], true);
var ary = v.Get("array");
var len = v.Get("length");
var acs = v.GetAccessor("x");
//ゼロフィル x→z //acs は直接イテレータとして機能します
for(; acs < len; acs++) ary[acs] = 0.0;
console.log(ary); // 結果: [4, 0, 0, 0]

var m = new N6LMatrix().Create([
[1,0,0,1],
[0,1,0,2],
[0,0,1,3],
[0,0,0,4]]);
var arym = m.Get("array");
var vv = m.Get("v0");//x軸
var aryv = vv.Get("array");
var lenv = vv.Get("length");
var acsv = vv.GetAccessor("x");
//ゼロフィル x→z //acsは直接反復子として機能します
for(; acsv < lenv; acsv++) aryv[acsv] = 0.0;
m.Set("m23", 1);
console.log(arym); // 結果: [[4,0,0,0], [1,0,0,0], [2,0,1,0], [1,0,0,1]]
var mm = new N6LMatrix().Create([
1,0,0,1,
0,1,0,2,
0,0,1,3,
0,0,0,4],4,4);
var arymm = mm.Get("array");
console.log(arymm); // 結果: [[4,0,0,0], [1,1,0,0], [2,0,1,0], [3,0,0,1]]

var q = new N6LQuaternion().Create([1,2,3,4]);
var aryq = q.Get("array");
var lenq = q.Get("length");
var acsq = q.GetAccessor("x");
//ゼロフィル x→z //acs は直接イテレータとして機能します
for(; acsq < lenq; acsq++) aryq[acsq] = 0.0;
console.log(aryq); // 結果: [4, 0, 0, 0]

var l = new N6LLnQuaternion().Create([1,2,3]);
var aryl = l.Get("array");
var lenl = l.Get("length");
var acsl = l.GetAccessor("y");
//ゼロフィル y→z //acs は直接イテレータとして機能します
for(; acsl < lenl; acsl++) aryl[acsl] = 0.0;
console.log(aryl); // 結果: [1, 0, 0]

```
  
---
  
# X3DOM との共存  
[目次に戻る](Home‐Japanese#目次)  
  
このパートでは、NAS6LIB と HTML5 の宣言型 3D フレームワークである X3DOM の統合について詳しく説明します。  
NAS6LIB が X3DOM 要素を制御して、複雑な変換やアニメーションを実行する方法を紹介します。  
  
---
  
# testpoly.htm  
[testpoly.htm　デモ (外部リンク)](https://nas6.net/testpoly.htm)  
[testpoly.zip　Zip ファイル (外部リンク)](https://nas6.net/testpoly.zip)  
[TestPage　ZipFile (External Link)](https://nas6.net/TestPage.zip)  
[testpage000 DEMO (External Link)](https://nas6.net/testpage000.htm)  
[test3JS000 DEMO (External Link)](https://nas6.net/test3JS000.htm)  
[testX3DOM000 DEMO (External Link)](https://nas6.net/testX3DOM000.htm)  
  
この例では、NAS6LIB と X3DOM を統合してオブジェクトをアニメーション化するための基本的な設定を示します。  
HTML で 3D シーンを定義し、NAS6LIB の JavaScript を使用して変換を適用する方法を示します。  
  
**ページ構造:**  
必要なライブラリが読み込まれ、HTML の <head> セクション内でスタイルが設定されています。  
3D シーンは、<body> セクション内の <x3d> タグを使用して定義されています。  
  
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
  
この JavaScript ファイルには、NAS6LIB を使用して X3DOM シーン内のオブジェクトを  
アニメーション化するためのコアロジックが含まれています。  
  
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
  
**GLoop における変換アプローチ:**  
GLoop JavaScript コードは、オブジェクト変換のための様々な手法を示しています。以下の例が含まれます。  
  
* **直接行列演算:** 4x4 行列を用いて直接変換を適用する手法（現在はコメントアウトされていますが、概念的にはアクティブな手法に似ています）。  
  
* **方向ベクトル演算:** 現在アクティブな手法で、方向ベクトル（多くの場合、行列または四元数から導出されます）を用いて同様の結果を実現します。  
  
このセクションでは、変換の基本要素として、各軸の単位行列と単位ベクトルの作成について説明します。  
  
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
  
**オブジェクトを円運動させる:**  
  
このコードスニペットは、オブジェクトの位置に回転変換を適用し、円運動をさせる方法を示しています。  
オブジェクトの位置ベクトルに回転行列を乗算し、通常は特定の軸（例えば、Y軸をフレームごとに1度ずつ回転させる）  
を中心に回転させることにより、軌道運動をシミュレートします。  
  
JavaScript  
  
```JavaScript

//  //rot mov obj//物体回転移動
//  MatWK = MatWK.RotAxis(ay, 1.0 * Math.PI / 180.0);  //around y axis rotate 1 degree//y軸回りに1度回転する回転行列を乗算
...
//  bx = MatWK.Mul(bx);  //pos Box multiply matrix//Box座標に回転行列を乗算して更新

```
  
オブジェクトをその場で回転する:  
コードのこの部分は、オブジェクトのローカル方向に回転を適用して、オブジェクトを独自の軸の周りで回転させる方法を示しています。  
(X、Y、Z)。複数の回転マトリックスを構成して、複雑な回転アニメーションを実現します。  
  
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
  
**回転ベクトルなどを取得**  
このセクションでは、変換行列から回転情報を抽出する方法について説明します。入手方法を示しています  
回転行列からの方向ベクトル (多くの場合、四元数または軸角度表現) とその方法  
マトリックスからオイラー角 (ここでは ZYX 次数を使用) を計算します。これは、デバッグや特定の制御に役立ちます。  
  
JavaScript  
  
```JavaScript

//  v = bm.Vector();  //rot vector//回転行列から回転ベクトルを取得
//
//  var angle = bm.EulerAngle(3, 2, 1);  //rotate order ZYX //回転順番 ZYX
//  var tbx = new N6LVector(bx);


```
  
**X3DOM への変更の適用とメインループのリセット:**  
最後に、NAS6LIB から計算された位置 (pos) と回転 (rot) が、それぞれ X3DOM の SFVec3f 形式と   
SFRotation 形式に変換され、対応する X3D 要素 (例: 'box0'、'box1') の変換属性と回転属性に適用されます。  
GLoop 関数は、TMan.timer[id].setalerm() を使用して次回の実行をスケジュールし、アニメーションの連続性を確保します。  
  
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

TMan.timer[id].setalerm(function() { GLoop(id); }, 50); //メインループをリセット//メインループを再セット

```
  
---
  
# rottest.htm  
[目次に戻る](Home‐Japanese#目次)  
[rottest.htm　デモ (外部リンク)](https://nas6.net/rottest.htm)  
[rottestWithX3DOMAndThreeJS.zip　Zipファイル (外部リンク)](https://nas6.net/rottestWithX3DOMAndThreeJS.zip)  
  
この例では、X3DOMシーン内でのオブジェクトの回転を実演し、スカイボックスとシーン要素による視覚的な設定に重点を置いています。  
  
**X3D によるシーン作成:**  
この HTML スニペットは、視点（カメラ）、背景（スカイボックス）、指向性ライトを含む X3D シーンの  
設定方法を示しています。スカイボックス画像に関する重要なヒントとして、  
正しく表示するには水平方向に反転する必要があり、Z 軸の位置も反転する必要がある場合があります。  
  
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
  
**メインループ:**  
rottest.js コードには、この X3D シーン内のオブジェクトの回転を制御するメインアニメーションループ (GLoop) が含まれています。  
  
JavaScript  
  
```JavaScript


...

/**
* メインループ関数。
* X3DOM ビューマトリックスを取得し、それに基づいて回転情報を更新し、表示フィールドに反映します。
* また、タイマーをリセットして連続実行します。
* @param {number} id - timerID
*/
function GLoop(id){
  // X3DOMランタイムがまだ初期化されていない場合は、初期化されるまで待機します
  if(x3domRuntime == undefined) {
    x3domRuntime = document.getElementById('x3dabs').runtime; // X3DOMランタイムオブジェクトを取得します
    TMan.timer[id].setalerm(function() { GLoop(id); }, 50); // 50ms後にメインループをリセットします
    return;
  }
  var elm = document.getElementById('viewp001'); // 'viewp001'要素を取得します
  // X3DOMビューマトリックス（ワールド回転マトリックス）の逆行列を取得します
  var SWM = x3domRuntime.viewMatrix().inverse();
  // X3DOMマトリックスをN6LMatrixオブジェクトに変換します
  A = new N6LMatrix().FromX3DOM(SWM);

  // 'INV' という名前のラジオボタンリストを取得します。
  var radioList = document.getElementsByName("INV");
  var dt = []; // 逆行列を計算する際に使用される一時変数
  var rot = A.Vector(); // 行列 A から回転ベクトルを計算します。

  // ラジオボタンの選択状態に基づいて行列 A を設定します。
  if(radioList[0].checked) {
  // 最初のラジオボタンがチェックされている場合（逆行列モードの可能性が高い）
  A = rot.Matrix(); // 回転ベクトルから行列を生成します。
  A = A.InverseMat(dt); // 生成された行列の逆行列を計算します。
  } else {
    // それ以外の場合（通常モード）
    A = rot.Matrix(); // 回転ベクトルから行列を生成します。
  }

  // 行列 A からオイラー角を計算します。
  var ea = A.EulerAngle(1,2,3);
  // 'rotEA' 要素に計算されたオイラー角を設定します。
  var elm = document.getElementById('rotEA');

  // オイラー角を度数に変換し、fr で丸めて文字列に変換します。
  var str = String(Math.floor(ea.x[1]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[2]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[3]*(180.0/Math.PI)*fr)/fr);
  elm.value = str;
  // 更新された行列 A から回転ベクトルを再計算します。
  rot = A.Vector();
  // 計算した回転ベクトルを 'rot' 要素に設定します。
  elm = document.getElementById('rot');
  // 回転ベクトルの要素を fr で丸め、文字列に変換します。
  str = 'true,4,'+String(Math.floor(rot.x[0]*fr)/fr)+','+String(Math.floor(rot.x[1]*fr)/fr)+','+String(Math.floor(rot.x[2]*fr)/fr)+','+String(Math.floor(rot.x[3]*fr)/fr);
  elm.value = str;

  // 行列 A からクォータニオンを計算します。
  var qt = A.Quaternion();
  // 計算したクォータニオンを 'rotQT' 要素に設定します。
  elm = document.getElementById('rotQT');
  // クォータニオン成分を fr で丸めて文字列に変換します。
  str = 'true,4,'+String(Math.floor(qt.q.x[0]*fr)/fr)+','+String(Math.floor(qt.q.x[1]*fr)/fr)+','+String(Math.floor(qt.q.x[2]*fr)/fr)+','+String(Math.floor(qt.q.x[3]*fr)/fr);
  elm.value = str;

  // 計算された行列を 'rotMT' 要素に設定します。
  elm = document.getElementById('rotMT');
  // 行列の各要素を fr で丸め、改行コードを含む文字列に変換します
  str = 'true,4\ntrue,4,'+String(Math.floor(A.x[0].x[0]*fr)/fr)+','+String(Math.floor(A.x[0].x[1]* fr)/fr)+','+String(Math.floor(A.x[0].x[2]*fr)/fr)+','+String(Math.floor(A.x[0].x[3]*fr)/fr) + '\ntrue,4,'+String(Math.floor(A.x[1].x[0]*fr)/fr)+','+String(Math.floor(A.x[1].x[1]*fr)) /fr)+','+文字列(Math.floor(A.x[1].x[2]*fr)/fr)+','+文字列(Math.floor(A.x[1].x[3]*fr)/fr) + '\ntrue,4,'+文字列(Math.floor(A.x[2].x[0]*fr)/fr)+','+文字列(Math.floor(A.x[2].x[1]*fr) /fr)+','+文字列(Math.floor(A.x[2].x[2]*fr)/fr)+','+文字列(Math.floor(A.x[2].x[3]*fr)/fr) + '\ntrue,4,'+String(Math.floor(A.x[3].x[0]*fr)/fr)+','+String(Math.floor(A.x[3].x[1]*fr)/fr)+','+String(Math.floor(A.x[3].x[2]*fr)/fr)+','+String(Math.floor(A.x[3].x[3]*fr)/fr);
  elm.innerText = str; // innerTextも設定
  elm.value = str; // valueも設定

  // ラジオボタンの選択状態をチェック（ここでは何も行われませんが、おそらく以前のロジックの名残です）
  if(radioList[0].checked) {
    ;
  } else {
    A = A.InverseMat(dt);
  }

  TMan.timer[id].setalerm(function() { GLoop(id); }, 50); // 50ミリ秒後にメインループをリセットします。
}

...


```
  
---
  
# Three.js (3JS) との共存  
[目次に戻る](Home‐Japanese#目次)  
  
このセクションでは、NAS6LIB を、人気があり強力な 3D JavaScript ライブラリである   
Three.js と組み合わせて、変換とアニメーションを管理する方法について説明します。  
  
---
  
# NAS6LIB と Three.js の連携の概要:  
  
**同次座標とレンダリングパイプラインの旅**  
  
NAS6LIB と Three.js を使った 3D グラフィックスの世界へようこそ！  
  
ここでは、わかりやすく説明します。  
3Dモデルが画面に表示されるまでの魔法のような道のりの背後にある  
「同次座標」と「レンダリングパイプライン」の重要な役割を理解する方法。  
  
**1. 3Dモデルは「点」の集合体である**  
  
まず、想像してみてください。3Dモデルは、私たちが考えるような「3次元オブジェクト」  
としてコンピュータ内に直接存在するわけではありません。実際には、多数の**「点」の集合として表現されます。**  
これらの点は**「頂点」**と呼ばれ、それぞれが空間上の位置（座標）を持っています。  
これらの頂点を線で結ぶとワイヤーフレームになり、面を塗りつぶすと私たちが普段目にする3次元モデルになります。  
  
**2. 「位置」を特定する座標**  
  
各頂点は、3次元空間における位置を3つの数値（x、y、z）で表します。これらは**「座標」と呼ばれます。**  
例えば、オブジェクトをy軸に沿って移動するには、すべての頂点のy座標に同じ値を加算すればいいと考えるかもしれません。  
  
**3. 計算をよりスマートに：「同次座標」の導入**  
  
しかし、3Dの世界では、「平行移動（トランスレーション）」、「回転（回転変換）」、  
そして「拡大縮小（スケーリング変換）」という3種類の基本的な変換が頻繁に行われます。  
回転と拡大縮小は、座標の乗算（行列乗算）で表現できます。  
しかし、平行移動（トランスレーション）は座標に加算する必要があります。  
これでは計算の種類が混在してしまい、非常に不便です。もしすべての変換を「乗算」で統一的に表現できれば、  
計算はもっと簡単になるでしょう。  
  
そこで「同次座標」の出番です！  
  
3D 点 (x, y, z) を 4D 点 (x, y, z, w) として表現するには、3D 点 (x, y, z, w) に別の要素 w を加えます。  
通常、3D グラフィックスでは w=1 を使用します。  
  
点 (x, y, z) は、同次座標では (x, y, z, 1) です。  
方向ベクトル (x, y, z) (移動しないため、w 要素は 0) は、同次座標では (x, y, z, 0) です。  
  
この w 要素を加えることで、すべての変換 (移動、回転、拡大縮小) をたった 1 回の「行列乗算」で表現できます。  
  
**4. 変換の連鎖：レンダリング パイプラインの中核**  
  
3D モデルが画面に表示される前に、様々な座標系に順次変換されます。  
  
これを **レンダリング パイプライン** と呼びます。  
同次座標を用いることで、これらの変換はすべて、**行列を次々に掛け合わせる**という統一的な計算で実行できます。  
  
**主な変換は次のとおりです。**  
  
**モデル変換:**  
  
モデル自体の位置、回転、サイズを決定します。例えば、Three.js でオブジェクトの位置、回転、スケール  
を変更すると、このモデル変換行列が内部的に計算されます。  
NAS6LIB の役割: NAS6LIB の N6LVector、N6LMatrix、N6LQuaternion クラスを使用すると、  
このモデル変換行列を効率的に計算および操作できます。例えば、回転をクォータニオンで管理し、Three.js の行列に適用することができます。  
  
**ビュー変換:**  
  
シーン内でカメラがどこを向いているか、どの方向を向いているかを決定します。  
まるでカメラが移動して回転し、シーン全体を捉えているかのようです。  
Three.js では、Camera.lookAt() や Camera.position などで制御されます。  
  
**投影変換:**  
  
3D シーンを 2D スクリーンに投影します。遠くのオブジェクトは小さく表示される（透視投影）か、  
透視投影なしで平行投影される（平行投影）場合があります。  
Three.js では、PerspectiveCamera と OrthographicCamera がこの役割を担います。  
これらの変換はすべて、同次座標を用いた行列乗算によって順番に適用されます。  
  
**5. NAS6LIB と Three.js の統合**  
  
NAS6LIB は、これらの同次座標を扱うための強力な数学クラス（N6LMatrix、N6LVector、N6LQuaternion など）を提供しています。  
Three.js には独自の Matrix4 クラスと Vector3 クラスがありますが、NAS6LIB を使用することで、  
NAS6LIB API を用いてより複雑なカスタム変換や特定の数学計算を実行し、その結果を Three.js オブジェクトに適用することが可能です。  
例えば、NAS6LIB を使って特定の物理シミュレーションや複雑なアニメーションロジックを作成し、  
最終的な変換結果を Three.js モデルに反映させることができます。  
  
**概要**  
同次座標は、3D グラフィックスにおける「移動」「回転」「拡大縮小」といったあらゆる変換を、  
「4x4 行列の乗算」という統一された形式で処理できるようにする巧妙な数学的トリックです。  
  
レンダリングパイプラインは、これらの行列乗算を同次座標を用いて連結する「一連の計算」であり、  
最終的に 3D モデルを 2D 画面上に正確にレンダリングします。  
  
NAS6LIB は、これらの行列計算とベクトル計算を効率的に実行するためのツールであり、  
強力なレンダリングエンジンと組み合わせることで、  
Three.js の機能を活用することで、3D グラフィックス表現の可能性を広げます。  
  
---
  
# test3JS000.htm  
[目次に戻る](Home‐Japanese#目次)  
  
コンソールで NAS6LIB の基本操作をテストできるシンプルなページとファイルセットです。  
**Three.js や X3DOM などの 3D レンダリングライブラリとの最小限の統合サンプルも含まれています。**  
これらのライブラリ（特に Three.js を R148 以降にアップグレードすると）の  
アップグレードにより互換性の問題が発生する可能性がありますのでご注意ください。  
コメントを有効にし、テストコードを追加してご利用ください。  
[TestPage Zipファイル (外部リンク)](https://nas6.net/TestPage.zip)  
  
アップグレードに関する注意事項と回避策を以下に示します。  
[Three.js バージョン148以降のアップグレードに関するFAQ](Advanced-Topics#faq-regarding-threejs-version-upgrades-beyond-r148)  
  
---
  
# test3js.htm  
[test3js.htm デモ (外部リンク)](https://nas6.net/test3js.htm)  
[test3js.zip Zipファイル (外部リンク)](https://nas6.net/test3js.zip)  
[TestPage　ZipFile (External Link)](https://nas6.net/TestPage.zip)  
[testpage000 DEMO (External Link)](https://nas6.net/testpage000.htm)  
[test3JS000 DEMO (External Link)](https://nas6.net/test3JS000.htm)  
[testX3DOM000 DEMO (External Link)](https://nas6.net/testX3DOM000.htm)  
  
この例では、Three.js キャンバスの設定を中心に、NAS6LIB と Three.js の基本的な統合方法を示します。  
  
**ページ構造:**  
<head>セクションには、NAS6LIBのtimer.jsとThree.js自体が含まれています。  
3Dレンダリングは<canvas>要素内で行われ、<body>セクションでスタイル設定と配置が行われます。  
  
HTML  
  
```HTML

<head>
...
<script src="./javascripts/nas6lib/timer.js"></script>
<script src="./javascripts/threejs/three.js"></script>

<style>
article, aside, dialog, fig, footer, header,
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

<div style = 'width:500px; height:250px; border: 0px; Overflow:hidden;'>
<canvas id="cnv0" name="cnv0" width="500" height="250"></canvas>
</div>

...

</body>

...

```
  
Init() 関数は Three.js シーンをセットアップし、N6LTimerMan からタイマーを追加し、  
Loop() を呼び出してメインアニメーションループを開始します。  
Loop() 関数は Three.js メッシュの回転を直接操作します。   
Three.js アニメーションはブラウザ同期の更新に requestAnimationFrame   
を利用することが多いのに対し、この例では N6LTimerMan を使用してレンダリングループを  
固定間隔（50ミリ秒）で実行します。シーンのレンダリング後、Loop() は TMan.timer[id].setalerm()   
によってリセットされ、指定された間隔でアニメーションが継続されます。  
  
JavaScript  
  
```JavaScript

window.addEventListener("DOMContentLoaded", init);//DOM の読み込み完了後 init()
var TMan = new N6LTimerMan(); // タイマーマネージャー
var TimerID = -1;
function init() {
const width = 500;
const height = 250;
const renderer = new THREE.WebGLRenderer({
Canvas: document.querySelector("#cnv0")
});
renderer.setPixelRatio(window.devicePixelRatio);
renderer.setSize(width, height);
const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45,width / height,1,10000);
camera.position.set(0, 0, 20);

// ボックスを作成
const geometry = new THREE.BoxGeometry(5, 5, 5);
const loader = new THREE.TextureLoader();
const texture = loader.load('./img/koala.jpg');
const textureF = loader.load('./img/koalaF.jpg');
// テクスチャをマテリアルに設定
const materials = [
new THREE.MeshStandardMaterial({map: textureF}),
new THREE.MeshStandardMaterial({map: texture}),
new THREE.MeshStandardMaterial({map: texture}),
new THREE.MeshStandardMaterial({map: texture}),
new THREE.MeshStandardMaterial({map: texture})
];
// メッシュを作成
const box = new THREE.Mesh(geometry, materials);
box.position.set(0, 0, 8);
scene.add(box);

// ディレクショナルライト
const light = new THREE.DirectionalLight(0xffffff);
light.intensity = 2; // ライトの強度を2倍にする
light.position.set(1, 1, 1);
// シーンに追加
scene.add(light);
TimerID = TMan.add();
Loop(TimerID); // メインループを設定

function Loop(id) {
box.rotation.x += 1.0 * Math.PI / 180.0; // x軸を中心に1度回転
box.rotation.y += 2.0 * Math.PI / 180.0; // y軸を中心に2度回転
box.rotation.z += 3.0 * Math.PI / 180.0; // z軸を中心に3度回転
// レンダリング
renderer.render(scene, camera);
TMan.timer[id].setalerm(function() { Loop(id); }, 50); // メインループを設定
}

<!--
/*
// 最初の実行
Loop();

function Loop() {
requestAnimationFrame(Loop);

box.rotation.x += 1.0 * Math.PI / 180.0;//x軸を中心に1度回転
box.rotation.y += 2.0 * Math.PI / 180.0;//y軸を中心に2度回転
box.rotation.z += 3.0 * Math.PI / 180.0;//z軸を中心に3度回転

renderer.render(scene, camera);
}
*/
//-->

}

```
  
---
  
# rottest3js.htm  
[目次に戻る](Home‐Japanese#目次)  
[rottest3js.htm　デモ (外部リンク)](https://nas6.net/rottest3js.htm)  
[rottestWithX3DOMAndThreeJS.zip Zipファイル（外部リンク）(https://nas6.net/rottestWithX3DOMAndThreeJS.zip)  
  
この例では、test3js.htmの例を基に、Three.js環境におけるオブジェクトの回転についてさらに詳しく説明します。  
  
**初期化とメインループ:**  
このセクションでは、rottest3js.jsのinit()関数とLoop()関数がThree.jsシーンのセットアップと  
アニメーションロジックを処理することを示します。test3js.htmと同様ですが、  
回転に特化したデモンストレーション向けにカスタマイズされています。  
  
JavaScript  
  
```JavaScript

var chk = false;
var TMan = new N6LTimerMan(); //timer manager//Timer manager
var TimerID = -1;

var fr = 1000;

var A = new N6LMatrix(4).UnitMat(); //mat view // Three.js ビュー行列に変換する前の純粋な回転行列を保持します（主に UI 表示用）。
var B = new N6LMatrix(4).UnitMat(); //mat view // カメラワールド変換行列（位置と回転を含む）。継続的に更新され、Three.js カメラに適用されます。
var la = new N6LVector(4, true).UnitVec(3); // lookAt ベクトル（カメラの向き）
var up = new N6LVector(4, true).UnitVec(2); // up ベクトル（カメラの上方向）
var cr = new N6LVector(4, true).UnitVec(1); // right ベクトル（カメラの右方向）
var tr = new N6LVector(4, true).UnitVec(0); // 並進ベクトル（カメラの位置）
var pos = new N6LVector(4, true).UnitVec(0); // カメラの現在位置を保存するためのベクトル（主に復元処理に使用）
var pyr = new N6LVector([1, 0, 0, 0], true); // ピッチ（x）、ヨー（y）、ロール（z）の角度の累積値（キーボード操作用）

// DOM の読み込みが完了したら init を呼び出す
window.addEventListener("DOMContentLoaded", init);

var renderer;
var camera;
var scene;

// エントリポイント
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
  cameral.position.set(0, 0, 20);

  // camera.projectionMatrix は Three.js の投影行列です。NAS6LIB 形式に変換されますが、このデモでは直接使用されません。
  // 主に、カメラのワールド変換行列として B を初期化するために使用されます。
  // 理想的には、B を camera.position.set(0, 0, 20); と一致するように初期化する必要があります。
  // あるいは、B を純粋な単位行列として初期化し、cameral.position に基づいて B を別途構築することもできます。
  var Proj = camera.projectionMatrix;
  B = B.From3JS(Proj); // Three.js 行列を NAS6LIB 形式に変換します
  // B = B.SetHomo(true); // 同次座標のW成分を1に設定し、正規化します。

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

  // 指向性光源
  const light = new THREE.DirectionalLight(0xffffff);
  light.intensity = 2; // ライトの強度を2倍にします
  light.position.set(1, 1, 1);
  // シーンに追加します
  scene.add(light);
  const alight = new THREE.AmbientLight( '#808080' );
  scene.add( alight );

  // Three.jsレンダラーを作成するキャンバス要素を取得します
  // 例: document.getElementById('myCanvas') または renderer.domElement
  const CanvasMS = renderer.domElement;

  let mouseX = 0;
  let mouseY = 0;

  let isDragging = false;
  let previousMouseX = 0;
  let previousMouseY = 0;

  CanvasMS.addEventListener('mousedown', (event) => {
    if (event.button === 0) { // 左クリック (button === 0)
      isDragging = true;
      const rect = CanvasMS.getBoundingClientRect();
      previousMouseX = event.pageX - rect.left;
      previousMouseY = event.pageY - rect.top;
    }
  });
  CanvasMS.addEventListener('mousemove', (event) => {
    if (isDragging) {
      const rect = CanvasMS.getBoundingClientRect();
      const currentMouseX = event.pageX - rect.left;
      const currentMouseY = event.pageY - rect.top;

      // カメラのヨーとピッチの感度調整。1px あたりのラジアン
      const rotationSpeed = 0.005;

      // マウスの水平移動 deltaX はカメラのヨー（Y 軸周り）回転に対応します。
      // マウスの垂直移動 deltaY はカメラのピッチ（X 軸周り）回転に対応します。
      // Three.js の座標系とマウスの操作方向に合わせて符号を調整します。
      // マウスのデルタ（移動）
      const deltaX = currentMouseX - previousMouseX;
      const deltaY = currentMouseY - previousMouseY;

      // ヨーとピッチの角度を計算します
      // In Three.js では、Y 軸は上向きなので、マウスの上下の動きとピッチ方向を一致させるには、deltaY の符号に注意してください。

      const yawAngle= -deltaX * rotationSpeed; // 左右に移動する場合は、Y軸（上方向）を中心に回転します。
      const pitchAngle = -deltaY * rotationSpeed; // 上下に移動する場合は、X軸（水平方向）を中心に回転します。

      // カメラのワールド行列（B）を一時的にコピーします。
      // 必要に応じて逆行列を取得して、ビュー行列（カメラ視点）またはワールド行列（オブジェクト視点）として扱います。
      // カメラのワールド行列
      var matWK = new N6LMatrix(B);
      var radioList = document.getElementsByName("INV"); // "INV" ラジオボタンの状態に応じて反転します。
      var dt = []; // InverseMat 関数用のダミー変数（使用しない場合は削除できます）
      if(radioList[0].checked) {
        ;// radioList[0] がチェックされている場合、matWK はカメラのワールド行列として扱われます。
      } else {
        // radioList[0] がチェックされていない場合は、matWK をビュー行列（逆行列）に変換します。
        matWK = matWK.InverseMat(dt);
      }

      // matWK からカメラの現在のローカル軸 (X, Y, Z) を取得します。
      // これらの軸はカメラの現在の向きに基づいており、どのポーズでも正確な回転が可能です。
      // N6LMatrix のインデックスと軸の対応に注意してください（例：x[3] は Z 軸、x[2] は Y 軸）。
      // Three.js は列優先の行列を使用します（mat.elements[0] は X 軸の X 成分です）。
      // NAS6LIB の N6LMatrix.x[index] が列ベクトルを返すと仮定して軸を取得します。
      // az = new N6LVector(matWK.x[2]); // カメラのZ軸（前方） - Three.jsのZ軸（列2）
      // ay = new N6LVector(matWK.x[1]); // カメラのY軸（上） - Three.jsのY軸（列1）
      // ax = ay.Cross(az); // カメラのX軸（右） - 右手系では、Y軸とZ軸の外積がX軸になります
      // 上記のように、3JSとNAS6LIBでは順序が異なります
      var az = new N6LVector(matWK.x[3]); // カメラのZ軸（前方）
      az = az.SetHomo(true);
      var ay = new N6LVector(matWK.x[2]); // カメラのY軸（上）
      ay = ay.SetHomo(true);
      var ax = az.Cross(ay); // カメラのX軸（右）。右手系：(前方 x 上) = 左、(上 x 前方) = 右。NAS6LIB の Cross 実装と一致します。
      ax = ax.SetHomo(true);

      // ヨー回転を適用します（Y 軸周り）。
      // matWK は内部でクォータニオンを使用して、ジンバルロックの問題を回避します。
      matWK = matWK.RotAxis(ay, yawAngle * 1.0);

      // ★重要：ヨー回転によって matWK が更新されたため、ローカル軸も再計算します。
      // これにより、次のピッチ回転が現在のカメラの正しい X 軸周りになります。
      // （角度が小さい場合には必要ありませんが、角度が大きい場合や連続操作で発生するグリッチ（ねじれ）を回避するために必要です。）
      az = new N6LVector(matWK.x[3]);
      az = az.SetHomo(true);
      ay = new N6LVector(matWK.x[2]);
      ay = ay.SetHomo(true);
      ax = az.Cross(ay);
      ax = ax.SetHomo(true);

      // ピッチ回転を適用（X軸周り）
      matWK = matWK.RotAxis(ax, pitchAngle * -1.0);
      matWK = matWK.NormalMat(); // 行列を正規化（スケール/シアーの蓄積を避けるため）

      // 更新
      if(radioList[0].checked) {
        ;
      }
      else {
        matWK = matWK.InverseMat(dt);
      }
      // matWK = matWK.SetCol(0,new N6LVector([1,1,1,1])); // この行は、目的によっては不要な場合があります
      matWK = matWK.SetCol(0,new N6LVector([1,0,0,0])); // この行は、目的によっては不要な場合があります
      // matWK = matWK.SetHomo(true); // W 成分を正規化

      // 最終的なカメラワールド行列を B に保存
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

  // キャンバスの外でマウスを放した場合に備えて、ウィンドウに mouseup イベントを追加すると、より堅牢になります
  window.addEventListener('mouseup', () => {
    isDragging = false;
  });

  TimerID = TMan.add();
  Loop(TimerID);

  //メインループ //メインループ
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

    var az = new N6LVector(matWK.x[3]); //カメラZ軸行
    az = az.SetHomo(true);
    var ay = new N6LVector(matWK.x[2]); //カメラY軸行
    ay = ay.SetHomo(true);
    var ax = az.Cross(ay); // カメラのX軸行
    ax = ax.SetHomo(true);

    // ... (軸の取得と回転処理はmousemoveイベントとほぼ同じです) ...

    // ヨー、ピッチ、ロール、回転 (テキストボックスの入力値に基づく回転)
    // loop関数は、pyrの累積値を毎フレーム微小角度として適用します。
    // 各回転後に軸の再取得を省略しても、見た目上は問題になりにくいためです。
    // ただし、厳密に言えば、軸をシーケンシャルに更新するのが最も正確です。実際には、mousemove と同じです。
    // matWK = matWK.RotAxis(az, pyr.x[3] * -1.0); // ロール（Z軸周り）
    matWK = matWK.RotAxis(ay, pyr.x[2] * -1.0); // ヨー（Y軸周り）
    matWK = matWK.RotAxis(ax, pyr.x[1] * -1.0); // ピッチ（X軸周り）
    matWK = matWK.NormalMat();
    //更新
    if(radioList[0].checked) {
      ;
    } else {
      matWK = matWK.InverseMat(dt);
    }
    // matWK = matWK.SetCol(0,new N6LVector([1,1,1,1]));
    matWK = matWK.SetCol(0,new N6LVector([1,0,0,0]));
    // matWK = matWK.SetHomo(true);
    B = new N6LMatrix(matWK);
    tr = new N6LVector(matWK.x[0]);
    tr = tr.SetHomo(true);
    up = new N6LVector(matWK.x[2]);
    up = up.SetHomo(true);
    la = new N6LVector(matWK.x[3]);
    la = la.SetHomo(true);
    A = matWK.TransposedMat().TranslatedMat(tr.Mul(-1)).ScaleMat(new N6LVector([1,1,1,-1],true)).TransposedMat();
    // これは出力テキストボックスを更新するためのものなので、同次要素 w=1 を挿入する方が良いかもしれません。
    // A = A.SetCol(0,new N6LVector([1,1,1,1]));
    A = A.SetCol(0,new N6LVector([1,0,0,0]));
    // A = A.SetHomo(true);

    var rot = matWK.Vector();
    // リセット
    pyr = new N6LVector([1, 0, 0, 0], true);

    // 回転情報を取得してテキストボックスを更新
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
    str = 'true,4\ntrue,4,'+文字列(Math.floor(A.x[0].x[0]*fr)/fr)+','+文字列(Math.floor(A.x[0].x[1]* fr)/fr)+','+文字列(Math.floor(A.x[0].x[2]*fr)/fr)+','+文字列(Math.floor(A.x[0].x[3]*fr)/fr) + '\ntrue,4,'+文字列(Math.floor(A.x[1].x[0]*fr)/fr)+','+文字列(Math.floor(A.x[1].x[1]*fr)) /fr)+','+文字列(Math.floor(A.x[1].x[2]*fr)/fr)+','+文字列(Math.floor(A.x[1].x[3]*fr)/fr) + '\ntrue,4,'+文字列(Math.floor(A.x[2].x[0]*fr)/fr)+','+文字列(Math.floor(A.x[2].x[1]*fr) /fr)+','+文字列(Math.floor(A.x[2].x[2]*fr)/fr)+','+文字列(Math.floor(A.x[2].x[3]*fr)/fr) + '\ntrue,4,'+String(Math.floor(A.x[3].x[0]*fr)/fr)+','+String(Math.floor(A.x[3].x[1]*fr)/fr)+','+String(Math.floor(A.x[3].x[2]*fr)/fr)+','+String(Math.floor(A.x[3].x[3]*fr)/fr);
    elm.innerText = str;
    elm.value = str;

    // A は UI 表示用の純粋な回転行列で、B からは回転部分のみが抽出されます（位置情報を含む）。
    // Three.js に必要な情報を NAS6LIB 行列から抽出し、Three.js カメラに設定します。
    // (tr: 位置、up: 上方向ベクトル、la: 焦点（lookAt）ベクトル)
    camera.position.set(tr.x[1], tr.x[2], tr.x[3]); // NAS6L ベクトルの順序は W、X、Y、Z なので、Three.js の X、Y、Z にマッピングされます。
    camera.up.set(up.x[1], up.x[2], up.x[3]); // NAS6L ベクトルの順序は W、X、Y、Z なので、Three.js の X、Y、Z にマッピングされます。
    camera.lookAt(la.x[1], la.x[2], la.x[3]); // NAS6L ベクトルの順序は W、X、Y、Z なので、Three.js の X、Y、Z にマッピングされます。

    // レンダリング
    renderer.render(scene, camera);

    TMan.timer[id].setalerm(function() { Loop(id); }, 50); // メインループの設定
  }

}

...

```
  
---  
  
[目次に戻る](Home‐Japanese#目次)  
[NAS6LIB リポジトリに戻る [Wiki 外のリンク]](https://github.com/NAS6mixfoolv/NAS6LIB/)  

