# 物理シミュレーション (ケプラー & ルンゲ・クッタ)  
[目次に戻る](Home-Japanese#目次)  
[satellite.htm デモ (外部リンク)](https://nas6.net/satellite.htm)  
[satellite.zip Zipファイル (外部リンク)](https://nas6.net/satellite.zip)  
[solarsystem.htm デモ (外部リンク)](https://nas6.net/solarsystem.htm)  
[solarsystem.zip Zipファイル (外部リンク)](https://nas6.net/solarsystem.zip)  
[DeepRelativityDiscussion.md [Wiki外へのリンク]](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/DeepRelativityDiscussion.md)  
  
このこのページでは、太陽系シミュレーション・プロジェクトの概要を説明します。  
このプロジェクトでは、3DレンダリングにX3DOM、物理計算にカスタムJavaScriptライブラリ（NAS6LIB）を活用しています。  
太陽系のダイナミクスを、2つの異なる軌道計算手法を用いて探究することができます。  
1つは高速で近似的なケプラー方程式、もう1つはより正確で計算量の多いN体ルンゲ・クッタ法です。  
  
NAS6LIBは、既存のフレームワークを超え、相対論的効果を考慮した真に高度なシミュレーションを  
実行することを目指しています。この目標を達成するために、  
  
以下の要件をまとめました。  
  
* **相対論的重力多体シミュレータを実現するための要件**  
  
1. 相対論的補正項を考慮する  
2. 積分法は相対論レベルの精度を持つルンゲ・クッタ法を用いて実現する  
3. 速度と加速度の合成法則は相対論に基づいて実装する  
  
上記は必須要件であると考えており、NAS6LIBはこれらを実装しています。  
  
* **N6LRngKtクラスについて**  
  
N6LRngKtクラスは、ルンゲ・クッタ法の積分法をカプセル化しています。  
この段階では詳細な説明は避けますが、簡単に説明すると、  
速度合成法則を計算するために、N6LRngKt.VelocityAdd3D(v0, v1)メンバー関数が呼び出されます。  
  
v0は加算される左オペランドです。  
v1 は加算を実行する右オペランドです。  
  
相対論的速度合成則は、比較的単純な X ブースト合成則を利用して実装されています。  
これは、v0 と v1 の両方を -θ 回転させることによって行われます。ここで、θ は v1 とグローバル X 軸の間の角度です。  
次に、合成則は v1 の X ブーストとして適用され、最後に、結果は θ 回転して元の向きに戻ります。  
  
* **satelliteの概要**  
  
このデモでは、1 つの重力源と 10 基の衛星を作成できます。  
衛星の軌道情報を入力する際に??不適切な値を入力すると、衛星が飛行してしまい、軌道情報が不整合になる可能性があります。  
入力情報とその中のどの項目を強調するかを設定することで、軌道情報は不整合を回避するために自動的に修正されます。  
  
* **solarsystemの概要**  
  
このセクションでは、選択された物理モデルに基づいて、初期設定からリアルタイムの画面更新まで、  
太陽系シミュレーションを駆動するコアプロセスの概要を説明します。  
  
* **1. 初期化プロセス**  
  
このフェーズでは、天体とシミュレーションエンジンの初期条件を設定します。  
  
現在の日付に基づいて、惑星の開始位置と速度を決定します。  
  
* **1.A. ケプラー方程式による初期化**  
ケプラー法を選択した場合、このサブプロセスは、より単純化された解析的な軌道計算を使用してシミュレーションを初期化します。  
* **1.A.1. 惑星情報の初期化 (N6LMassPoint)**  
  
このステップでは、各惑星の軌道要素と現在のシミュレーション日付に基づいて、初期位置と速度を計算します。  
これらの計算結果は、計算に使用される天体の簡略化された表現であるN6LMassPointオブジェクトに保存されます。  
  
* **1.B. ルンゲ・クッタ法による初期化**  
N体ルンゲ・クッタ法を選択した場合、このより複雑な初期化により、すべての天体間の動的重力相互作用に備えてシステムを準備します。  
* **1.B.1. 惑星情報の初期化 (N6LMassPoint)**  
ケプラー法と同様に、すべての惑星の初期位置と速度を計算します。  
ただし、これらのN6LMassPointオブジェクトは、後にルンゲ・クッタソルバーによって相互重力を考慮するために使用されます。  
* **1.B.2. ルンゲ・クッタ法の初期化 (N6LRngKt)**  
この重要なステップでは、N6LMassPointオブジェクトのセットと選択した時間ステップを使用してN6LRngKtソルバーを初期化します。  
これにより、ソルバーは反復計算を実行し、相互作用するすべての天体の将来の状態を予測する準備が整います。  
  
* **2. 画面更新**  
このフェーズでは、X3Dシーンにおける太陽系の視覚表現が継続的に更新され、計算された物理位置がレンダリングされた3Dオブジェクトに変換されます。  
  
* **2.A. ケプラー方程式を用いた画面更新**  
ケプラー法では、画面更新によって惑星の位置が新しいシミュレーション時間に合わせて再初期化されます。  
そして、それらの視覚表現を更新します。  
* **2.A.1. 惑星情報の再初期化 (N6LMassPoint)**  
フレーム更新ごとに、PlanetInit が再度呼び出され、ケプラーの法則に従って新しい経過時間に基づいて各惑星の正確な位置が計算されます。  
N6LMassPoint オブジェクトは、これらの新しい位置で更新されます。  
  
* **2.B. ルンゲ・クッタ法による画面更新**  
ルンゲ・クッタ法を使用する場合、画面更新では、N 体シミュレーションを反復ソルバーで進め、その後、視覚シーンを更新します。  
* **2.B.1. ルンゲ・クッタ法の更新 (N6LRngKt)**  
N6LRngKt ソルバーは、フレームごとに複数のサブステップを実行し、すべての惑星間の重力を正確に積分します。  
これらの計算後、N6LMassPoint オブジェクトは更新された位置と速度を保持し、それらは X3D シーンの更新に使用されます。  
  
---
  
**ライブラリの読み込み**  
  
このセクションでは、太陽系シミュレーションの動作に必要な外部 JavaScript および CSS ライブラリ、  
およびコア機能を提供するカスタムライブラリについて詳しく説明します。  
  
**HTML**  
HTML コードスニペットは、必須ライブラリの組み込み方法を示しています。  
jQuery は DOM 操作とイベント処理に使用され、X3DOM は天体とその軌道の 3D レンダリングに使用されます。  
NAS6LIB カスタムライブラリ (例: vector.js、matrix.js、planet.js、rngkt.js) は、  
シミュレーション用の数学ユーティリティと物理モデルを提供します。  
  
```HTML

<script src="./javascripts/x3dom/jquery-2.1.4.min.js" ></script>
<script src='./javascripts/x3dom/x3dom-full.js'> </script>
<link rel='stylesheet' type='text/css' href='./javascripts/x3dom/x3dom.css'>

<script src="./javascripts/nas6/common.js" ></script>
<script src="./javascripts/nas6lib/timer.js" ></script>
<script src="./javascripts/nas6lib/vector.js" ></script>
<script src="./javascripts/nas6lib/matrix.js" ></script>
<script src="./javascripts/nas6lib/quaternion.js"></script>
<script src="./javascripts/nas6lib/planet.js"></script>
<script src="./javascripts/nas6lib/masspoint.js"></script>
<script src="./javascripts/nas6lib/rngkt.js"></script>
<script src="./javascripts/nas6/solarsystem.js"></script>

```
  
**JavaScript**  
これは、シミュレーションロジック全体をオーケストレーションし、ロードされたライブラリを統合し、  
ユーザーインタラクションを処理するメインのJavaScriptファイル（solarsystem.js）を指します。  
  
```JavaScript

// --- グローバル変数 ---
// アニメーションループを制御するタイマーマネージャー
var TMan = new N6LTimerMan();
// メインアニメーションタイマーのID
var TimerID = -1;

// 惑星の X3D 要素の ID（移動と回転）を格納する配列
// 各惑星の球面変換（移動）の ID
var IDTransA = new Array('sph00a', 'sph01a', 'sph02a', 'sph03a', 'sph04a', 'sph05a', 'sph06a', 'sph07a', 'sph08a', 'sph09a', 'sph10a', 'sph11a', 'sph12a', 'sph13a', 'sph14a');
// 球面変換の ID（Z 軸回転ですが、ここでは回転には厳密には使用されません）
var IDTransZ = new Array('sph00z', 'sph01z', 'sph02z', 'sph03z', 'sph04z', 'sph05z', 'sph06z', 'sph07z', 'sph08z', 'sph09z', 'sph10z', 'sph11z', 'sph12z', 'sph13z', 'sph14z');
// 軌道の直線変換（平行移動）のID
var IDT = new Array('ln00t', 'ln01t', 'ln02t', 'ln03t', 'ln04t', 'ln05t', 'ln06t', 'ln07t', 'ln08t', 'ln09t', 'ln10t', 'ln11t', 'ln12t', 'ln13t', 'ln14t');
// 軌道の線変換（回転）のID
var IDL = new Array('ln00l', 'ln01l', 'ln02l', 'ln03l', 'ln04l', 'ln05l', 'ln06l', 'ln07l', 'ln08l', 'ln09l', 'ln10l', 'ln11l', 'ln12l', 'ln13l', 'ln14l');

// シーン操作用のX3DOMランタイムオブジェクト
var x3domRuntime;
// シミュレーションする惑星の数
var planetnum = 15;

// シミュレーションの制御と状態のための変数
var res; // 解析済みのCSVデータを格納
var bBBB; // アニメーション方向フラグ（前進/後進：1=前進、-1=後進、0=停止）
var bRunning = false; // シミュレーションが実行中かどうかを示すフラグ
var bWaiting = false; // データの読み込みを待機中かどうかを示すフラグ
var Speed = 1.0; // シミュレーション速度の乗数
var Zoom = 1.0; // X3DOM シーンのズームレベル
var CalcWay = 0; // 計算方法（0：ケプラー軌道、1：N 体シミュレーション）
var fFst = 1; // 初回実行フラグ（1：初期セットアップ、-1：初回セットアップ後、0：実行中）
var dat; // シミュレーションの現在の日付オブジェクト
var time; // シミュレーションの経過時間（ミリ秒）
var dt; // 各シミュレーションフレームの時間ステップ
var bRead = false; // 惑星データが CSV から読み込まれたかどうかを確認するフラグ
var bLAM = false; // 未使用の変数（LookAtMatrix用と思われるが、提供されているコードでは使用されていない）
var intvl = 50; // メインループタイマーの間隔（ミリ秒単位）

// スケーリング用の天文単位（AU）（メートル単位）
var CNST_AU = 1.49597870700e+11;

// 惑星オブジェクトとその質量点の配列
var planet = new Array(); // N6LPlanetオブジェクト（軌道要素など）を格納
var mp = new Array();
// N6LMassPoint オブジェクト（シミュレーション用の位置、速度、質量など）を保存します。
var rk = new N6LRngKt(); // N体シミュレーション用のルンゲ・クッタ法ソルバー（N6LRngKt オブジェクト）

// --- Document Ready 時の初期化 ---
// HTML ドキュメント全体が読み込まれ、解析されたときに実行されます。
jQuery(document).ready(function(){
  // settestday(); // コメントアウト：デバッグ用に特定のテスト日を設定する関数
  onNOW(); // 現在の日付を設定し、シミュレーションを停止します
  onOO(); // UI 内の時間と速度に関するフォームフィールドをリセットします
  init(0); // シミュレーションパラメータを初期化します（停止状態の場合は 0）。
  TimerID = TMan.add(); // N6LTimerMan に新しいタイマーインスタンスを追加します
  GLoop(TimerID); // 最初の実行をスケジュールして、メインアニメーションループを開始します
});

// --- メインアニメーションループ ---
// シミュレーションを更新し、X3D シーンをレンダリングするコアループ。
function GLoop(id){
  // x3domRuntime がまだ取得されていない場合は初期化します。
  if(x3domRuntime == undefined) x3domRuntime = document.getElementById('x3dabs').runtime;
  else {
    viewp(); // 選択した惑星に基づいてカメラの視点を更新します。
    // データの読み取りを待機している場合、または初期セットアップ中の場合は、待機ロジックを実行します。
    if(bWaiting || 0 < fFst) onWaiting();
    // シミュレーションが実行に設定されている場合、シミュレーションフレームを更新します。
    if(bRunning) onRunning();
    // 選択した計算方法に基づいてメインループ間隔を調整します (コメントアウト)
    // if(!CalcWay) intvl = 50; // Kepler 方式: 更新を高速化してアニメーションをスムーズにします。
    // else intvl = 400; // N体法：計算負荷が高いため更新速度が遅くなります
    // タイマーマネージャの間隔が目的の 'intvl' と異なる場合、変更します
    if(TMan.interval != intvl) TMan.changeinterval(intvl);
  }

  // タイマーマネージャを使用して、メインループを 'intvl' ミリ秒後に再実行するように再スケジュールします
  TMan.timer[id].setalerm(function() { GLoop(id); }, intvl);
}

// --- 制御関数（UIによってトリガー、F1キーを想定） ---

// UIに現在の日付と時刻を設定し、シミュレーションを停止します。
function onNOW() {
  var dt = new Date(); // 現在のシステム日付と時刻を取得します
  setday(dt); // UIの日付/時刻入力フィールドを更新します（F1キー）
  onSTP(); // シミュレーションを停止するには、stop 関数を呼び出します。
}

// UI の時、分、秒の各フィールドを 0 にリセットし、シミュレーションを停止します。
function onOO() {
  F1.T4.value = 0; // 時間を 0 に設定します
  F1.T5.value = 0; // 分を 0 に設定します
  F1.T6.value = 0; // 秒を 0 に設定します
  onSTP(); // シミュレーションを停止します
}

// シミュレーションの速度とズームを初期値（1.0）に設定し、停止します。
function onIN() {
  F1.SPD.value = 1.0; // 速度を 1.0 に設定します
  F1.ZOM.value = 1.0; // ズームを 1.0 に設定します
  onSTP(); // シミュレーションを停止します
}

// シミュレーションの速度とズームを「宇宙」の値（速度 90.0、ズーム 15.0）に設定し、停止します。
function onOUT() {
  F1.SPD.value = 90.0; // 速度を 90.0 に設定
  F1.ZOM.value = 15.0; // ズームを 15.0 に設定
  onSTP(); // シミュレーションを停止
}

// シミュレーションを停止し、状態をリセットします。
function onSTP() {
  bRunning = false; // 実行フラグを false に設定します。
  init(0); // 停止状態（方向 0）でシミュレーションを再初期化します。
}

// 逆再生用にシミュレーションを初期化します。
function onREV() {
  init(-1); // 方向を -1（逆再生）で初期化します。
}

// 順再生用にシミュレーションを初期化します。
function onRUN() {
  init(1); // 方向を 1（順再生）で初期化します。
}

// UI（F1）の日付/時刻入力フィールドを、指定された Date オブジェクトの値で更新します。
function setday(dt) {
  var year = dt.getFullYear();
  var month = dt.getMonth() + 1; // getMonth() は 0 から始まるインデックスなので、実際の月には 1 を加算します。
  var day = dt.getDate();
  var hour = dt.getHours();
  var minute = dt.getMinutes();
  var second = dt.getSeconds();
  F1.T1.value = year;
  F1.T2.value = month;
  F1.T3.value = day;
  F1.T4.value = hour;
  F1.T5.value = minute;
  F1.T6.value = second;
}

// UI の日付/時刻入力フィールド (F1) を特定のテスト日付 (2000 年 1 月 1 日 00:00:00) に設定します。
function settestday() {
  F1.T1.value = 2000;
  F1.T2.value = 1;
  F1.T3.value = 1;
  F1.T4.value = 0;
  F1.T5.value = 0;
  F1.T6.value = 0;
}

// ユーザー入力と選択した計算方法に基づいて、シミュレーションパラメータを初期化します。
function init(b) {
  bBBB = b; // 要求されたアニメーションの方向を保存します（0：停止、1：前進、-1：後進）。
  // UI入力と方向を示す'b'パラメータに基づいて、シミュレーションの速度を設定します。
  if(0 <= b) Speed = Number(F1.SPD.value); // 'b'が負でない場合は、速度をそのまま使用します。
  else Speed = Number(F1.SPD.value) * -1; // 'b' が負（逆）の場合、速度を反転します。
  // UI 入力からズームレベルを設定し、常に正になるようにします。
  Zoom = Number(F1.ZOM.value);
  if(Zoom < 0.0) Zoom *= -1.0;

  // 選択されたラジオボタンから計算方法（ケプラー法または N 体法）を決定します。
  var radioList = document.getElementsByName("CALC");
  for(i = 0; i<radioList.length; i++){
    if(radioList[i].checked){
      CalcWay = Number(radioList[i].value); // ケプラー法の場合は 0、N 体法の場合は 1
      break;
    }
  }

  bWaiting = false; // データが準備完了しているか、処理される予定であると仮定して、待機フラグをリセットします。
  // 選択した計算方法に基づいて適切な初期化関数を呼び出します。
  if(!CalcWay) InitKepler(); // ケプラー軌道用に初期化します。
  else InitRelative(); // N体シミュレーション用に初期化します。
  onWaiting(); // onWaiting を呼び出して初期状態を設定し、データのロードをトリガーする可能性があります。
}

// 待機状態を処理します。通常は、初期データのロードまたはセットアップの完了時です。
function onWaiting() {
  if(!bWaiting) { // 待機状態でない場合のみ続行します。
    fFst = -1; // 初期セットアップは完了しているが、まだ実行されていないことを示すフラグを設定します。
    setmp(); // X3DOM シーン内の質点（惑星）の位置を更新します。
    setline(); // 軌道線を更新する関数のプレースホルダです。
    if(bBBB) bRunning = true; // 'bBBB'（アニメーション方向）が設定されている場合は、シミュレーションを開始します。
  }
}

// 各フレームでメインのシミュレーションロジックを実行します。
function onRunning() {
  // 時間単位変換用の定数（グローバル変数は存在しますが、スコープ内ではローカルに再宣言されています）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;

  if(fFst != 0) { // 'init' 呼び出し後の最初の実行かどうかを確認します
    fFst = 0; // 最初の実行が発生したことをマークします
    time = 0.0; // 累積シミュレーション時間をリセットします
    // 選択した計算方法に基づいて時間ステップ（dt）を設定します
    if(CalcWay) dt = Speed * 60 * 60; // N体の場合、dtは秒単位（速度×1時間、秒単位）
    else dt = Speed * msecPerDay; // Keplerの場合、dtはミリ秒単位（速度×1日、ミリ秒??単位）
  }

  // 計算方法に基づいて適切なフレーム更新関数を呼び出します
  if(CalcWay) UpdateFrameRelative(); // N体シミュレーションを使用してフレームを更新します
  else UpdateFrameKepler(); // ケプラー軌道計算を使用してフレームを更新します
}

// UI入力フィールド（F1）から現在の日付と時刻を取得します。
function getnow() {
  // F1の年、月（0から始まる）、日、時、分、秒の値から新しいDateオブジェクトを作成します。
  var nt = new Date(Number(F1.T1.value), Number(F1.T2.value) - 1, Number(F1.T3.value), Number(F1.T4.value), Number(F1.T5.value), Number(F1.T6.value));
  return nt;
}

// ケプラー軌道計算のためにシミュレーションを初期化します。
function InitKepler() {
  if(!bRead) fFst = 1; // 惑星データがまだ読み込まれていない場合は、fFst を 1 に設定して CSV の読み取りをトリガーします。
  dat = getnow(); // UI から現在の日付と時刻を取得します。
  PlanetInit(dat); // 現在の日付に基づいて惑星の位置を初期化します。
}

// ケプラー軌道力学に基づいてシミュレーションフレームを更新します。
function UpdateFrameKepler() {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;

  var dat1; // 新しく計算された日付を保持する変数
  var day = time / msecPerDay; // シミュレーション開始時刻からの経過日数を計算する
  var tm = dt; // このフレームの現在の時間ステップ
  if(dt != 0.0) { // 時間ステップが0でない場合のみ処理を進める
    time = time + tm; // 経過時間の合計を累計する
    var datt = dat.getTime(); // 基準日のタイムスタンプを取得する
    var dat1t = datt + time; // 経過時間を加算して新しいタイムスタンプを計算します
    var dat1 = new Date(dat1t); // 更新された時刻の新しい Date オブジェクトを作成します

    PlanetInit(dat1); // 新しい日付に基づいて惑星の位置を再初期化します
    setmp(); // 新しい惑星の位置で X3DOM 要素を更新します
    setday(dat1); // UI の日付/時刻入力フィールドを更新します
  }
}

// N 体（相対）計算用にシミュレーションを初期化します
function InitRelative() {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;
  if(!bRead) fFst = 1; // 惑星データが読み込まれていない場合は、fFst を 1 に設定して CSV の読み取りをトリガーします。
  dat = getnow(); // UI から現在の日時を取得します。
  PlanetInit(dat); // 現在の日付に基づいて惑星の位置を初期化します（N 体シミュレーションの初期状態）。
  dt = Speed * 60 * 60; // N 体シミュレーションの時間ステップ (dt) を秒単位で設定します。
  var pmp = new Array(); // Runge-Kutta ソルバーの質量点を保持する一時配列。
  var i;
  for(i = 0; i < planetnum; i++) pmp[i] = new N6LMassPoint(mp[i]); // 現在の質量点のコピーを作成します。
  rk.Init(pmp, dt); // 質量点と時間ステップを使用して Runge-Kutta (rk) ソルバーを初期化します。
}

// N 体 (相対) 計算法を使用してシミュレーションフレームを更新します。
function UpdateFrameRelative() {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;

  var dat1; // 新しく計算された日付を保持する変数
  // このフレームのシミュレーション時間の合計進行秒数を計算する
  var tm =Math.abs(Speed) * msecPerDay / 1000;
  var adt = Math.abs(dt); // 時間ステップの絶対値
  var t; // サブステップのループカウンタ
  var i; // 惑星のループカウンタ
  if(dt != 0.0) { // 時間ステップがゼロでない場合のみ処理を進める
    // より正確なN体積分（ルンゲ・クッタ法）のためにサブステップをループする
    for(t = adt; t <= tm; t += adt) {
      time = time + dt * 1000; // 経過時間の合計をミリ秒単位で積分する
      // ルンゲ・クッタ法を用いて質点（惑星）を更新する
      rk.UpdateFrame();

      // 太陽の原点補正：太陽が原点に位置するように、すべての惑星の位置を調整します。
      for(i = 1; i < planetnum; i++) { // インデックス 1 から開始します（インデックス 0 が太陽と仮定）
        rk.mp[i].x = rk.mp[i].x.Sub(rk.mp[0].x); // 他の惑星から太陽の位置ベクトルを減算します。
        mp[i].x = new N6LVector(rk.mp[i].x); // 新しい相対位置でメインの 'mp' 配列を更新します。
      }
      rk.mp[0].x = rk.mp[0].x.ZeroVec(); // 太陽の位置を明示的に 0（原点）に設定します。
    }
    var datt = dat.getTime(); // 基準日のタイムスタンプを取得します。
    var dat1t = datt + time; // 新しいタイムスタンプを計算します
    var dat1 = new Date(dat1t); // 更新された時刻の新しい Date オブジェクトを作成します
    setmp(); // 新しい惑星の位置で X3DOM 要素を更新します
    setday(dat1); // UI の日付/時刻入力フィールドを更新します
  }
}

// 計算された惑星の位置を反映するために、X3DOM 球面要素の移動（位置）を更新します。
function setmp() {
  var i;
  for(i = 0; i < planetnum; i++) {
    var elm = document.getElementById(IDTransA[i]); // 惑星の X3D Transform 要素を取得します
    // 内部の N6LVector 位置 (mp[i].x) を X3DOM SFVec3f 形式に変換します。
    // CNST_AU と Zoom によるスケーリングが適用されます。
    // 注: X 軸と Y 軸が入れ替わり (x[1], -x[0])、Y 軸が反転されます。これは一般的な調整です。
    // 異なる3D座標系（一般的な数学とX3DOMなど）間の変換時に行われます。
    var sp = new x3dom.fields.SFVec3f(mp[i].x.x[1] / CNST_AU / Zoom, -mp[i].x.x[0] / CNST_AU / Zoom, mp[i].x.x[2] / CNST_AU / Zoom);
    elm.setAttribute('translation', sp.toString()); // 計算された移動をX3D要素に適用します。
  }
}

// X3Dシーン内のカメラの視点（位置、向き、回転中心）を更新します。
function viewp() {
  if(!x3domRuntime) return; // X3DOMランタイムオブジェクトがまだ利用できない場合は終了します。
  var selid = F1.VP.selectedIndex; // ドロップダウンから現在選択されている惑星のIDを取得します（F1.VPと仮定）
  var elm = document.getElementById('viewp000'); // 更新するX3D Viewpoint要素を取得します

  // 現在のビュー行列の逆行列を取得します（これは実質的にカメラのワールド行列です）
  var SWM = x3domRuntime.viewMatrix().inverse(); // ワールド変換行列を取得します
  var WM = new N6LMatrix().FromX3DOM(SWM); // X3DOM行列をN6LMatrix形式に変換します
  // 現在の目の位置をワールド座標（カメラの位置）で計算します
  var Seye = SWM.multMatrixPnt(new x3dom.fields.SFVec3f(0, 0, 0));
  // 選択した惑星に基づいて、ターゲット位置（カメラが向くべき位置）を決定します。
  // AUとズームでスケーリングされ、X3DOMの座標系に適合します。
  var sp = new x3dom.fields.SFVec3f(mp[selid].x.x[1] / CNST_AU / Zoom, -mp[selid].x.x[0] / CNST_AU / Zoom, mp[selid].x.x[2] / CNST_AU / Zoom);
  var Sat = x3dom.fields.SFVec3f.copy(sp); // ターゲット位置のコピーを作成します。
  // シーン内の「視線」ターゲットを表すN6LVectorを作成します。
  var lookat = new N6LVector([1.0, Sat.x, Sat.y, Sat.z], true);
  var LAM = WM.LookAtMat2(lookat); // 視線行列を計算します（カメラを視線 'lookat' に変換します）
  var Vec = LAM.Vector(); // 視線行列から回転ベクトルを抽出します（方向を表します）
  var ori = Vec.ToX3DOM(); // 回転ベクトルを X3DOM 方向形式に変換します

  // 計算された位置、方向、回転中心を X3D Viewpoint 要素に適用します
  elm.setAttribute('position', Seye.toString());
  elm.setAttribute('orientation', ori.toString());
  elm.setAttribute('centerOfRotation', sp.toString());
}

// --- 惑星の初期化とデータ処理 ---

// 現在のシミュレーション日付に基づいて惑星の位置を初期化または更新します。
function PlanetInit(dat) {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;
  var i; // 惑星のループカウンタ
  var j; // この関数ブロックでは使用されないループカウンタ

  if(0 < fFst) { // これが初期セットアップフェーズかどうかを確認します（初期値は fFst = 1）。
    // 初期セットアップフェーズの場合は、ファイル（例：CSV）からデータを読み取る必要があります。
    if(!bWaiting) { // データ読み取りがまだ実行中でないことを確認します。
      bWaiting = true; // データ待機中であることを示すフラグを設定します。
      // PData000.txt から CSV データを読み取る関数を呼び出します。
      // 'analyzeCSV' および 'readedCSV はデータ処理用のコールバック関数です。
      readCSV('./javascripts/nas6lib/PData000.txt', 'analyzeCSV', 'readedCSV');
    }
    return; // 以降の惑星の初期化はロードされたデータに依存するため、関数を終了します。
  }
  else { // データが既に読み込まれている場合（fFst が 0 または -1）
    for(i = 0; i < planetnum; i++) { // 各惑星をループします。
      var dat0 = planet[i].m_dat0; // 惑星の軌道要素のエポック日付（基準日付）を取得します。
      var datt = dat.getTime(); // 現在のシミュレーション日付のタイムスタンプを取得します。
      var dat0t = dat0.getTime(); // エポック日付のタイムスタンプを取得します。
      var ddat = (datt - dat0t) / msecPerDay; // エポックから現在日までの経過日数を計算します
      var nday = ddat; // 'nday' はケプラー計算におけるエポックからの合計日数を表します

      var xx = new Array(new N6LVector(3)); // 位置ベクトル (x, y, z) を保持する配列
      // ケプラー要素を用いて、エポックから 'nday' 日後の惑星の位置 (xx) を計算します
      var f = planet[i].kepler(nday, xx);
      planet[i].x0 = new N6LVector(3); // 惑星の初期位置ベクトルを初期化します

      // 計算されたケプラー位置成分 (軌道面の x, y, z=0) をコピーします
      planet[i].x0.x[0] = xx[0].x[0];
      planet[i].x0.x[1] = xx[0].x[1];
      planet[i].x0.x[2] = 0.0; // 初期位置は軌道面（z=0）にあると仮定

      var xyz = new Array(new N6LVector(3)); // 黄道面への変換後の座標を保持する配列
      // 軌道面から黄道面（標準天文座標系）へ位置を変換する
      planet[i].ecliptic(planet[i].x0.x[0], planet[i].x0.x[1], planet[i].x0.x[2], xyz);
      // 黄道変換の結果が無効（NaN）かどうかを確認し、必要に応じてリセットします。
      if(isNaN(xyz[0].x[0]) || isNaN(xyz[0].x[1]) || isNaN(xyz[0].x[2])) {
        planet[i].x0.x[0] = 0.0;
        planet[i].x0.x[1] = 0.0;
        planet[i].x0.x[2] = 0.0;
      }
      else { // 変換が有効な場合は、惑星の位置（x0）を更新します。
        planet[i].x0.x[0] = xyz[0].x[0];
        planet[i].x0.x[1] = xyz[0].x[1];
        planet[i].x0.x[2] = xyz[0].x[2];
      }

      planet[i].v0 = new N6LVector(3); // 惑星の初期速度ベクトルを初期化します。

      // ケプラーの方程式から公転速度を計算します。
      // これは、わずかに進んだ時刻における位置を計算し、その差をとることで近似されます。
      // var xyz2 = new Array(new N6LVector(3)); // 黄道速度座標を保持する配列

      var xxx = new Array(new N6LVector(3)); // わずかに進んだ時刻における位置を格納する配列
      // 'nday' に公転周期 (m_t) のごくわずかな分数を加えた時点における位置を計算します。
      planet[i].kepler(nday + (1.0 / (24.0 * 4.0) * planet[i].m_t), xxx);
      var vv = xxx[0].Sub(xx[0]); // 変位ベクトル（新しい位置 - 古い位置）を計算します。

      // 速度を調整：変位ベクトルを時間と定数でスケーリングします。
      // (60*60*24 / (24*4) * m_t) による除算は、kepler() で使用される時間ステップに合わせて正規化されると考えられます。
      // CNST_C と m_mv は、速度スケーリング用の特定の定数であると考えられます。
      planet[i].v0.x[0] = (vv.x[0] / (60.0 * 60.0 * 24.0 / (24.0 * 4.0) * planet[i].m_t) / planet[i].CNST_C) * planet[i].m_mv;
      planet[i].v0.x[1] = (vv.x[1] / (60.0 * 60.0 * 24.0 / (24.0 * 4.0) * planet[i].m_t) / planet[i].CNST_C) * planet[i].m_mv;
      planet[i].v0.x[2] = 0.0; // 初期速度は軌道面 (z=0) であると仮定

      // 計算された速度ベクトルを軌道面から黄道面へ変換
      planet[i].ecliptic(planet[i].v0.x[0], planet[i].v0.x[1], planet[i].v0.x[2], xyz2);
      // 黄道変換の結果が無効（NaN）かどうかを確認し、必要に応じてリセットします。
      if(isNaN(xyz2[0].x[0]) || isNaN(xyz2[0].x[1]) || isNaN(xyz2[0].x[2])) {
        planet[i].v0.x[0] = 0.0;
        planet[i].v0.x[1] = 0.0;
        planet[i].v0.x[2] = 0.0;
      }
      else { // 変換が有効な場合は、惑星の速度（v0）を更新します。
        planet[i].v0.x[0] = xyz2[0].x[0];
        planet[i].v0.x[1] = xyz2[0].x[1];
        planet[i].v0.x[2] = xyz2[0].x[2];
      }
      // 惑星の初期位置、速度、質量、半径、離心率を使用して、新しい N6LMassPoint オブジェクトを作成します。
      mp[i] = new N6LMassPoint(planet[i].x0, planet[i].v0, planet[i].m_m, planet[i].m_r, planet[i].m_e);
    }
  }
}


// 惑星のCSVデータが正常に読み込まれた後に実行されるコールバック関数。
function readedCSV(res) {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;
  bWaiting = false; // データが利用可能になったため、待機フラグを false に設定します。
  bRead = true; // データが読み込まれたことを示すフラグを設定する

  for(i = 0; i < planetnum; i++) { // 各惑星データをループする

    // CSV データ配列 (res[i]) から惑星のプロパティを抽出します。
    var PlanetName = res[i][0]; // 惑星名
    var PlanetNo = Number(res[i][1]); // 惑星番号
    var EpochYY = Number(res[i][2]); // エポック年
    var EpochMM = Number(res[i][3]); // エポック月
    var EpochDD = Number(res[i][4]); // エポック日
    var Epochh = Number(res[i][5]); // エポック時
    var Epochm = Number(res[i][6]); // エポック分
    var Epochs = Number(res[i][7]); // エポック秒
    var a = Number(res[i][8]); // 長半径
    var e = Number(res[i][9]); // 離心率
    var m0 = Number(res[i][10]); // 当該時点における平均近点角
    var npd = Number(res[i][11]); // 平均移動度（1日あたりの度数）
    var ra = Number(res[i][12]); // 昇交点の経度
    var rb = Number(res[i][13]); // 近点引数
    var p = Number(res[i][14]); // 周期（おそらく軌道周期）
    var ss = Number(res[i][15]); // 未使用／不明なパラメータ（サイズ／スケールの可能性あり）
    var ii = Number(res[i][16]); // 傾斜角
    var ww = Number(res[i][17]); // 近点引数（これも？おそらくωと？）
    var m = Number(res[i][18]); // 質量
    var r = Number(res[i][19]); // 半径
    var mv = Number(res[i][20]); // 速度乗数/関連

    // 惑星のエポックのDateオブジェクトを作成
    var dat0 = new Date(EpochYY, EpochMM - 1, EpochDD, Epochh, Epochm, Epochs);
    var datt = dat.getTime(); // 現在のシミュレーション日付のタイムスタンプを取得
    var dat0t = dat0.getTime(); // エポック日付のタイムスタンプを取得

    var ddat = (datt - dat0t) / msecPerDay; // エポックから現在日付までの経過日数を計算します

    // 読み込んだ軌道要素と現在の日付で新しいN6LPlanetオブジェクトを初期化
    planet[i] = new N6LPlanet();
    planet[i].Create(PlanetNo, PlanetName, ddat, dat0, a, e, m0, npd, ra, rb, p, ss, ii, ww, m, r, mv);

    // 惑星の初期位置 (x0)、速度 (v0)、質量、半径、離心率を使用して、新しい N6LMassPoint オブジェクトを初期化します。
    mp[i] = new N6LMassPoint(planet[i].x0, planet[i].v0, m, r, e);
  }
  return true; // CSV データ処理が正常に完了したことを示します。
}

// 惑星の軌道線を設定およびレンダリングする関数。
// この関数は、各惑星の軌道に沿った点を計算し、それらを使用して X3D シーンに線を描画します。
function setline() {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;
  var i; // 惑星のループカウンタ
  var j; // 軌道セグメントのループカウンタ
  var k; // 行列/ベクトル成分のループカウンタ
  var n = 32; // 軌道を分割するセグメント数（多角形近似を描画するため）
  var str; // 線分の座標を格納する文字列

  // インデックス 1 から各惑星をループします（インデックス 0 は太陽で、通常は軌道線はありません）
  for(i = 1; i < planetnum; i++) {
    str = ""; // 現在の惑星の軌道の座標文字列をリセットします
    var x0; // 軌道の開始点を格納する変数（ループを閉じるため）

    // 惑星の軌道1公転につき32セグメントを計算します。
    for(j = 0; j < n; j++) {
      // 現在のセグメントの角度変位を計算します。
      // この式は、周期（360度 * 360日 / 年間365.2425日 / 惑星の平均運動）の割合を変換して、このセグメントでシミュレーションする追加日数を決定します。
      // var ad = (360.0 * 360.0 / 365.2425 / planet[i].m_nperday) * (j / n);
      // 惑星の紀元から現在のシミュレーション日までの合計日数を計算します。
      var days = (dat.getTime() - planet[i].m_dat0.getTime()) / msecPerDay;
      var nday = days + ad; // この点のシミュレーション日を取得するために、角変位日数を加算します。

      var xx = new Array(new N6LVector(3)); // 位置ベクトル (x, y, z) を保持する配列
      // ケプラー要素を用いて、エポックから 'nday' 日後の惑星の位置 (xx) を計算します。
      var f = planet[i].kepler(nday, xx);
      var x1 = new N6LVector(3); // 現在の点の位置を表す新しいベクトル
      x1.x[0] = xx[0].x[0];
      x1.x[1] = xx[0].x[1];
      x1.x[2] = 0.0; // 軌道は最初に2次元平面 (z=0) で計算されると仮定します。

      if(j == 0) x0 = new N6LVector(x1); // 後で軌道ループを閉じるために最初の点を保存します。
      // 現在の点の座標を X3DOM 形式 (Y, -X, Z) で文字列に追加します。
      // 視覚的に表現するために、AU と Zoom でスケーリングします。
      str += (x1.x[1] / CNST_AU / Zoom).toString() + " " + (-x1.x[0] / CNST_AU / Zoom).toString() + ", ";
    }
    // 軌道線を閉じるために開始点を再度追加し、完全なループを形成します。
    str += (x0.x[1] / CNST_AU / Zoom).toString() + " " + (-x0.x[0] / CNST_AU / Zoom).toString();

    // 軌道角 (昇交点経度、傾斜角、近点引数) をラジアンに変換します。
    // CNST_DRは、度からラジアンへの変換に使用する定数です。
    var ss = planet[i].m_s * planet[i].CNST_DR; // 昇交点の経度
    var ii = planet[i].m_i * planet[i].CNST_DR; // 傾斜角
    var ww = planet[i].m_w * planet[i].CNST_DR; // 近点引数

    var vec = new N6LVector(3); // 軸定義用の一時ベクトル
    var mat = new N6LMatrix(3); // 3x3回転行列
    // Z軸(ss)、Y軸(-ii)、Z軸(ww)の周りの回転を適用して回転行列を構築します。
    // これにより、軌道が軌道面から黄道面に変換されます。
    mat = mat.UnitMat().RotAxis(vec.UnitVec(2), ss).RotAxis(vec.UnitVec(1).Mul(-1.0), ii).RotAxis(vec.UnitVec(2), ww);

    // X3DOM の回転表現用に 4x4 行列 (MatWK) を準備します。
    // X3DOM は回転にクォータニオンのような表現を使用し、多くの場合、4 成分のベクトル (軸-角度またはクォータニオン) として表されます。
    // N6LMatrix は、X3DOM の 'rotation' 属性に適した形式に変換されます。
    var VecWK = new N6LVector(4);
    var MatWK = new N6LMatrix(4);
    MatWK.x[0] = VecWK.UnitVec(0); // 最初の行を初期化します（同次座標系の場合が多いですが、bHomo は false に設定されています）。
    MatWK.x[0].bHomo = false; // この行の同次座標を無効にします。
    for(k = 1; k < 4; k++) { // 3x3 回転行列から 4x4 行列の残りの部分を取得します。
      MatWK.x[k] = mat.x[k - 1].NormalVec().ToHomo(); // 3x3 行列の行を同次ベクトルに変換します。
      MatWK.x[k].x[0] = 0.0; // 最初の要素を 0 に設定します（回転のみ）。
      MatWK.x[k].bHomo = false; // これらの行の同次座標を無効にします。
    }
    VecWK = MatWK.NormalMat().Vector(); // 正規化された 4x4 行列から回転ベクトル（おそらくクォータニオンまたは軸角度）を抽出します。

    var elm; // X3D要素を保持する変数
    var sp; // X3DOM SFVec3fまたはSFRotationを保持する変数

    // 軌道線の「IndexedLineSet」または同様の要素を更新します。
    // 「lineSegments」属性は、座標ペアの文字列を受け取る可能性があります。
    elm = document.getElementById(IDL[i]);
    elm.setAttribute('lineSegments', new String(str));

    // 計算された回転を軌道線の変換に適用します。
    elm = document.getElementById(IDT[i]); // 軌道線のTransformノードを取得します。
    sp = VecWK.ToX3DOM(); // 回転ベクトルをX3DOMの回転形式に変換します。
    elm.setAttribute('rotation', sp.toString()); // 回転属性を適用します
  }
}

```
  
* **初期化とメインループのフレームワーク**  
この部分では、シミュレーションの全体的な構造について説明します。  
これには、シミュレーションの開始方法、メインアニメーションサイクルの実行方法、  
X3Dシーン内のカメラの視点や惑星の位置などの主要な視覚要素の更新方法が含まれます。  
  
* **ドキュメント準備完了時の初期化:**  
jQuery(document).ready() ブロックは、HTMLドキュメント全体が読み込まれた後にのみ、  
コアシミュレーションセットアップが実行されることを保証します。  
初期日付の設定、UIフィールドのリセット、シミュレーションパラメータの初期化、  
メインアニメーションループの開始スケジュールの設定を行います。  
  
* **メインアニメーションループ (GLoop(id)):**  
これはシミュレーションの中核であり、3Dシーンを継続的に更新する役割を担います。  
まず、X3DOM ランタイムが利用可能であることを確認し、次にカメラの視点を更新し (viewp())、  
データの読み込み/待機状態を管理し (onWaiting())、実行中の場合はシミュレーションの物理演算更新を実行します   
(onRunning())。ループは、カスタムタイマーマネージャー (TMan) を使用して自身のスケジュールを変更し、  
アニメーションレートを一定に保ちます。  
  
* **init(b):**  
この関数は、ユーザー入力に基づいて重要なシミュレーションパラメータを設定します。  
シミュレーションの速度とズームレベルを制御し、最も重要な点として、計算にケプラー法 (CalcWay = 0) と   
N 体ルンゲ・クッタ法 (CalcWay = 1) のどちらを使用するかを決定します。  
その後、適切な初期化関数 (InitKepler() または InitRelative()) を呼び出します。  
  
* **onWaiting():**  
この関数は、シミュレーションが必須データ（例：CSV から取得した惑星軌道要素）の読み込み、  
または初期設定の完了を待機している状態を処理します。準備が完了すると、  
視覚要素（setmp()、setline()）を更新し、有効になっている場合はシミュレーションを実行状態に移行させます。  
  
* **onRunning():**  
この関数は、シミュレーションの実行中に実行され、累積シミュレーション時間（time）と時間ステップ（dt）を管理します。  
その後、適切なフレーム更新関数（N 体計算の場合は UpdateFrameRelative()、  
ケプラー計算の場合は UpdateFrameKepler()）に処理を委譲し、コア物理エンジンを駆動します。  
  
* **setmp():**  
この関数は、惑星の計算された位置（N6LMassPoint オブジェクトを保持する mp 配列から）を取得し、  
3D シーン内の対応する X3DOM 球面要素にそれらを移動属性として適用します。  
また、正しく表示するために必要な座標系の変換とスケーリング（CNST_AUとズームを使用）も処理します。  
  
X3DOM 環境における惑星  
  
* **viewp():**  
X3D シーン内でのカメラの視点の更新を担当します。現在のカメラの状態を取得し、  
ユーザーが選択した惑星（X3DOM の座標系に合わせてスケーリングおよび調整済み）に基づいて  
ターゲットの位置を計算し、X3D Viewpoint 要素の position、orientation、centerOfRotation 属性を設定します。  
これにより、選択した天体の周りをカメラが動的に移動および回転できるようになります。  
  
**JavaScript**  
  
```JavaScript

// --- ドキュメント準備完了時の初期化 ---
// HTML ドキュメント全体が読み込まれ、解析されたときに実行されます。
jQuery(document).ready(function(){
  // settestday(); // コメントアウト: デバッグ用に特定のテスト日を設定する関数
  onNOW(); // 現在の日付を設定し、シミュレーションを停止
  onOO(); // UI 内の時間と速度に関連するフォームフィールドをリセット
  init(0); // シミュレーションパラメータを初期化（停止状態の場合は 0）
  TimerID = TMan.add(); // N6LTimerMan に新しいタイマーインスタンスを追加
  GLoop(TimerID); // 最初の実行をスケジュールしてメインアニメーションループを開始する
});

// --- メインアニメーションループ ---
// シミュレーションを更新し、X3D シーンをレンダリングするコアループ。
function GLoop(id){
  // x3domRuntime がまだ取得されていない場合は初期化
  if(x3domRuntime == undefined) x3domRuntime = document.getElementById('x3dabs').runtime;
  else {
    viewp(); // 選択した惑星に基づいてカメラの視点を更新します
    // データの読み取りを待機している場合、または初期セットアップ中は、待機ロジックを実行します
    if(bWaiting || 0 < fFst) onWaiting();
    // シミュレーションが実行に設定されている場合、シミュレーションフレームを更新します
    if(bRunning) onRunning();
    // 選択した計算方法に基づいてメインループの間隔を調整します(コメントアウト)
    // if(!CalcWay) intvl = 50; // ケプラー法: 更新速度を速めてアニメーションをスムーズにします
    // else intvl = 400; // N体法: 計算負荷が高いため、更新速度を遅くします
    // タイマーマネージャの間隔が目的の 'intvl' と異なる場合は、変更します
    if(TMan.interval != intvl) TMan.changeinterval(intvl);
  }

  // タイマーマネージャーを使用して、メインループを 'intvl' ミリ秒後に再実行するようにスケジュールします。
  TMan.timer[id].setalerm(function() { GLoop(id); }, intvl);
}

...

// ユーザー入力と選択した計算方法に基づいて、シミュレーションパラメータを初期化します。
function init(b) {
  bBBB = b; // 要求されたアニメーションの方向を保存します (0: 停止、1: 順方向、-1: 逆方向)
  // UI 入力と方向を示す 'b' パラメータに基づいて、シミュレーションの速度を設定します。
  if(0 <= b) Speed = Number(F1.SPD.value); // 'b' が負でない場合は、速度をそのまま使用します。
  else Speed = Number(F1.SPD.value) * -1; // 'b' が負（逆）の場合、速度を反転します。
  // UI 入力からズームレベルを設定し、常に正になるようにします。
  Zoom = Number(F1.ZOM.value);
  if(Zoom < 0.0) Zoom *= -1.0;

  // 選択されたラジオボタンから計算方法（ケプラー法または N 体法）を決定します。
  var radioList = document.getElementsByName("CALC");
  for(i = 0; i<radioList.length; i++){
    if(radioList[i].checked){
      CalcWay = Number(radioList[i].value); // ケプラー法の場合は 0、N 体法の場合は 1
      break;
    }
  }

  bWaiting = false; // データが準備完了または処理されるものと想定して、待機フラグをリセットします。
  // 選択した計算方法に基づいて適切な初期化関数を呼び出します。
  if(!CalcWay) InitKepler(); // ケプラー軌道用に初期化
  else InitRelative(); // N体シミュレーション用に初期化
  onWaiting(); // onWaiting を呼び出して初期状態を設定し、データのロードをトリガーする可能性があります
}

// 待機状態（通常は初期データのロードやセットアップの完了など）を処理します。
function onWaiting() {
  if(!bWaiting) { // 待機状態でない場合のみ処理を続行
    fFst = -1; // 初期セットアップは完了しているがまだ実行されていないことを示すフラグを設定
    setmp(); // X3DOMシーン内の質点（惑星）の位置を更新
    setline(); // 軌道線を更新する関数のプレースホルダ
    if(bBBB) bRunning = true; // 'bBBB'（アニメーション方向）が設定されている場合、シミュレーションを開始します
  }
}

// 各フレームでメインのシミュレーションロジックを実行します。
function onRunning() {
  // 時間単位変換用の定数（グローバル変数は存在しますが、スコープ用にローカルで再宣言されています）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;

  if(fFst != 0) { // これが 'init' 呼び出し後の最初の実行かどうかをチェックします
    fFst = 0; // 最初の実行が発生したことをマークします
    time = 0.0; // 累積シミュレーション時間をリセットします
    // 選択した計算方法に基づいて時間ステップ (dt) を設定します
    if(CalcWay) dt = Speed * 60 * 60; // N体の場合、dt は秒単位です（speed * 1 時間を秒単位で表します）
    else dt = Speed * msecPerDay; // Kepler の場合、dt はミリ秒単位（速度 * 1 日 = ミリ秒）です。
  }

  // 計算方法に基づいて適切なフレーム更新関数を呼び出します。
  if(CalcWay) UpdateFrameRelative(); // N 体シミュレーションを使用してフレームを更新します。
  else UpdateFrameKepler(); // ケプラー軌道計算を用いてフレームを更新します
}

...

// 計算された惑星の位置を反映するように、X3DOM 球面要素の移動（位置）を更新します。
function setmp() {
  var i;
  for(i = 0; i < planetnum; i++) {
    var elm = document.getElementById(IDTransA[i]); // 惑星の X3D Transform 要素を取得します
    // N6LVector 内部の位置 (mp[i].x) を X3DOM SFVec3f 形式に変換します。
    // CNST_AU と Zoom によるスケーリングが適用されます。
    // 注: X 軸と Y 軸が入れ替わり (x[1], -x[0])、Y 軸が反転されます。これは、異なる 3D 座標系 (一般的な数学と X3DOM など) 間で変換する際によく行われる調整です。
    // var sp = new x3dom.fields.SFVec3f(mp[i].x.x[1] / CNST_AU / Zoom, -mp[i].x.x[0] / CNST_AU / Zoom, mp[i].x.x[2] / CNST_AU / Zoom);
    elm.setAttribute('translation', sp.toString()); // 計算された移動をX3D要素に適用します。
  }
}

// X3Dシーン内のカメラの視点（位置、向き、回転中心）を更新します。
function viewp() {
  if(!x3domRuntime) return; // X3DOMランタイムオブジェクトがまだ利用できない場合は終了します。
  var selid = F1.VP.selectedIndex; // ドロップダウンから現在選択されている惑星のIDを取得します（F1.VPと仮定）。
  var elm = document.getElementById('viewp000'); // 更新する X3D Viewpoint 要素を取得します。

  // 現在のビュー行列（実質的にはカメラのワールド行列）の逆行列を取得します。
  var SWM = x3domRuntime.viewMatrix().inverse(); // ワールド変換行列を取得します。
  var WM = new N6LMatrix().FromX3DOM(SWM); // X3DOM 行列を N6LMatrix 形式に変換します。
  // 現在の目の位置をワールド座標（カメラの位置）で計算します。
  var Seye = SWM.multMatrixPnt(new x3dom.fields.SFVec3f(0, 0, 0));
  // 選択した惑星に基づいて、ターゲット位置（カメラが向くべき位置）を決定します。
  // AUとズームでスケーリングされ、X3DOMの座標系に適合します。
  var sp = new x3dom.fields.SFVec3f(mp[selid].x.x[1] / CNST_AU / Zoom, -mp[selid].x.x[0] / CNST_AU / Zoom, mp[selid].x.x[2] / CNST_AU / Zoom);
  var Sat = x3dom.fields.SFVec3f.copy(sp); // ターゲット位置のコピーを作成します。
  // シーン内の「視線」ターゲットを表すN6LVectorを作成します。
  var lookat = new N6LVector([1.0, Sat.x, Sat.y, Sat.z], true);
  var LAM = WM.LookAtMat2(lookat); // 視線行列を計算します（カメラを視線 'lookat' に変換します）
  var Vec = LAM.Vector(); // 視線行列から回転ベクトルを抽出します（方向を表します）
  var ori = Vec.ToX3DOM(); // 回転ベクトルを X3DOM 方向形式に変換します

  // 計算された位置、方向、回転中心を X3D Viewpoint 要素に適用します
  elm.setAttribute('position', Seye.toString());
  elm.setAttribute('orientation', ori.toString());
  elm.setAttribute('centerOfRotation', sp.toString());
}

```
  
* **惑星の初期化とデータ処理**  
このセクションでは、シミュレーションが惑星データを取得して処理する方法、そして軌道要素に基づいて初期位置と速度を計算する方法について説明します。  
  
* **PlanetInit(dat):**  
この関数は、指定された日付 (dat) に基づいて惑星の位置を初期化または更新するための主要なエントリポイントとして機能します。  
惑星データがまだ読み込まれていない場合 (fFst > 0)、readCSV() を介して PData000.txt から軌道データを非同期的に読み込みます。  
データが利用可能になると、各惑星を反復処理し、ケプラーの法則 (planet[i].kepler()) を用いて位置を計算し、  
それらの位置を軌道面から標準黄道面 (planet[i].ecliptic()) に変換します。  
また、初期速度を近似し、後続の物理計算のために N6LMassPoint オブジェクトを作成します。  
  
* **readedCSV(res):**  
これは、惑星の軌道要素を含む CSV データが正常に読み込まれた後に実行されるコールバック関数です。  
CSVデータの各行を解析し、名前、エポック、軌道長半径、離心率、傾斜角、質量、半径などのパラメータを抽出します。  
  
次に、これらのパラメータを使用して、軌道力学をカプセル化するN6LPlanetオブジェクトと、  
物理エンジンで惑星を表すN6LMassPointオブジェクトを作成および初期化します。  
  
* **setline():**  
この関数は、X3Dシーンにおける惑星の軌道を描画する役割を担います。各惑星（太陽を除く）について、  
ケプラーの法則を適用し、その軌道に沿った一連の点を計算します。  
これらの点は、X3DOMのIndexedLineSet要素用の文字列にフォーマットされ、軌道の視覚的表現を作成します。  
  
また、惑星の軌道傾斜角やその他の角度パラメータに基づいて、3D黄道座標系でこれらの軌道を正しく配置するために必要な回転を計算し、適用します。  
  
**JavaScript**  
  
```JavaScript

// --- 惑星の初期化とデータ処理 ---

// 現在のシミュレーション日付に基づいて惑星の位置を初期化または更新します。
function PlanetInit(dat) {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;
  var i; // 惑星のループカウンタ
  var j; // この関数ブロックでは使用されないループカウンタ

  if(0 < fFst) { // これが初期セットアップフェーズかどうかを確認します（初期値は fFst = 1）。
    // 初期セットアップフェーズの場合は、ファイル（例：CSV）からデータを読み取る必要があります。
    if(!bWaiting) { // データ読み取りがまだ実行中でないことを確認します。
      bWaiting = true; // データ待機中であることを示すフラグを設定します。
      // PData000.txt から CSV データを読み取る関数を呼び出します。
      // 'analyzeCSV' および 'readedCSV はデータ処理用のコールバック関数です。
      readCSV('./javascripts/nas6lib/PData000.txt', 'analyzeCSV', 'readedCSV');
    }
    return; // 以降の惑星の初期化はロードされたデータに依存するため、関数を終了します。
  }
  else { // データが既に読み込まれている場合（fFst が 0 または -1）
    for(i = 0; i < planetnum; i++) { // 各惑星をループします。
      var dat0 = planet[i].m_dat0; // 惑星の軌道要素のエポック日付（基準日付）を取得します。
      var datt = dat.getTime(); // 現在のシミュレーション日付のタイムスタンプを取得します。
      var dat0t = dat0.getTime(); // エポック日付のタイムスタンプを取得します。
      var ddat = (datt - dat0t) / msecPerDay; // エポックから現在日までの経過日数を計算します
      var nday = ddat; // 'nday' はケプラー計算におけるエポックからの合計日数を表します

      var xx = new Array(new N6LVector(3)); // 位置ベクトル (x, y, z) を保持する配列
      // ケプラー要素を用いて、エポックから 'nday' 日後の惑星の位置 (xx) を計算します
      var f = planet[i].kepler(nday, xx);
      planet[i].x0 = new N6LVector(3); // 惑星の初期位置ベクトルを初期化します

      // 計算されたケプラー位置成分 (軌道面の x, y, z=0) をコピーします
      planet[i].x0.x[0] = xx[0].x[0];
      planet[i].x0.x[1] = xx[0].x[1];
      planet[i].x0.x[2] = 0.0; // 初期位置は軌道面（z=0）にあると仮定

      var xyz = new Array(new N6LVector(3)); // 黄道面への変換後の座標を保持する配列
      // 軌道面から黄道面（標準天文座標系）へ位置を変換する
      planet[i].ecliptic(planet[i].x0.x[0], planet[i].x0.x[1], planet[i].x0.x[2], xyz);
      // 黄道変換の結果が無効（NaN）かどうかを確認し、必要に応じてリセットします。
      if(isNaN(xyz[0].x[0]) || isNaN(xyz[0].x[1]) || isNaN(xyz[0].x[2])) {
        planet[i].x0.x[0] = 0.0;
        planet[i].x0.x[1] = 0.0;
        planet[i].x0.x[2] = 0.0;
      }
      else { // 変換が有効な場合は、惑星の位置（x0）を更新します。
        planet[i].x0.x[0] = xyz[0].x[0];
        planet[i].x0.x[1] = xyz[0].x[1];
        planet[i].x0.x[2] = xyz[0].x[2];
      }

      planet[i].v0 = new N6LVector(3); // 惑星の初期速度ベクトルを初期化します。

      // ケプラーの方程式から公転速度を計算します。
      // これは、わずかに進んだ時刻における位置を計算し、その差をとることで近似されます。
      // var xyz2 = new Array(new N6LVector(3)); // 黄道速度座標を保持する配列

      var xxx = new Array(new N6LVector(3)); // わずかに進んだ時刻における位置を格納する配列
      // 'nday' に公転周期 (m_t) のごくわずかな分数を加えた時点における位置を計算します。
      planet[i].kepler(nday + (1.0 / (24.0 * 4.0) * planet[i].m_t), xxx);
      var vv = xxx[0].Sub(xx[0]); // 変位ベクトル（新しい位置 - 古い位置）を計算します。

      // 速度を調整：変位ベクトルを時間と定数でスケーリングします。
      // (60*60*24 / (24*4) * m_t) による除算は、kepler() で使用される時間ステップに合わせて正規化されると考えられます。
      // CNST_C と m_mv は、速度スケーリング用の特定の定数であると考えられます。
      planet[i].v0.x[0] = (vv.x[0] / (60.0 * 60.0 * 24.0 / (24.0 * 4.0) * planet[i].m_t) / planet[i].CNST_C) * planet[i].m_mv;
      planet[i].v0.x[1] = (vv.x[1] / (60.0 * 60.0 * 24.0 / (24.0 * 4.0) * planet[i].m_t) / planet[i].CNST_C) * planet[i].m_mv;
      planet[i].v0.x[2] = 0.0; // 初期速度は軌道面 (z=0) であると仮定

      // 計算された速度ベクトルを軌道面から黄道面へ変換
      planet[i].ecliptic(planet[i].v0.x[0], planet[i].v0.x[1], planet[i].v0.x[2], xyz2);
      // 黄道変換の結果が無効（NaN）かどうかを確認し、必要に応じてリセットします。
      if(isNaN(xyz2[0].x[0]) || isNaN(xyz2[0].x[1]) || isNaN(xyz2[0].x[2])) {
        planet[i].v0.x[0] = 0.0;
        planet[i].v0.x[1] = 0.0;
        planet[i].v0.x[2] = 0.0;
      }
      else { // 変換が有効な場合は、惑星の速度（v0）を更新します。
        planet[i].v0.x[0] = xyz2[0].x[0];
        planet[i].v0.x[1] = xyz2[0].x[1];
        planet[i].v0.x[2] = xyz2[0].x[2];
      }
      // 惑星の初期位置、速度、質量、半径、離心率を使用して、新しい N6LMassPoint オブジェクトを作成します。
      mp[i] = new N6LMassPoint(planet[i].x0, planet[i].v0, planet[i].m_m, planet[i].m_r, planet[i].m_e);
    }
  }
}

// 惑星のCSVデータが正常に読み込まれた後に実行されるコールバック関数。
function readedCSV(res) {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;
  bWaiting = false; // データが利用可能になったため、待機フラグをfalseに設定する
  bRead = true; // データが読み込まれたことを示すフラグを設定します

  for(i = 0; i < planetnum; i++) { // CSV 結果 (res) の各惑星データ行をループ処理します

    // CSV データ配列 (res[i]) から惑星のプロパティを抽出します
    var PlanetName = res[i][0]; // 惑星名
    var PlanetNo = Number(res[i][1]); // 惑星番号
    var EpochYY = Number(res[i][2]); // エポック年
    var EpochMM = Number(res[i][3]); // エポック月
    var EpochDD = Number(res[i][4]); // エポック日
    var Epochh = Number(res[i][5]); // エポック時
    var Epochm = Number(res[i][6]); // エポック分
    var Epochs = Number(res[i][7]); // エポック秒
    var a = Number(res[i][8]); // 長半径
    var e = Number(res[i][9]); // 離心率
    var m0 = Number(res[i][10]); // 当該時点における平均近点角
    var npd = Number(res[i][11]); // 平均移動度（1日あたりの度数）
    var ra = Number(res[i][12]); // 昇交点の経度
    var rb = Number(res[i][13]); // 近点引数
    var p = Number(res[i][14]); // 周期（推定軌道周期）
    var ss = Number(res[i][15]); // 未使用／不明なパラメータ（サイズ／スケールの可能性あり）
    var ii = Number(res[i][16]); // 傾斜角
    var ww = Number(res[i][17]); // 近点引数（これも？おそらくωと？）
    var m = Number(res[i][18]); // 質量
    var r = Number(res[i][19]); // 半径
    var mv = Number(res[i][20]); // 速度乗数/関連

    // 惑星のエポックのDateオブジェクトを作成
    var dat0 = new Date(EpochYY, EpochMM - 1, EpochDD, Epochh, Epochm, Epochs);
    var datt = dat.getTime(); // 現在のシミュレーション日付のタイムスタンプを取得
    var dat0t = dat0.getTime(); // エポック日付のタイムスタンプを取得

    var ddat = (datt - dat0t) / msecPerDay; // エポックから現在日までの経過日数を計算します

    // 読み込んだ軌道要素と現在日付を使用して、新しい N6LPlanet オブジェクトを初期化します
    planet[i] = new N6LPlanet();
    planet[i].Create(PlanetNo, PlanetName, ddat, dat0, a, e, m0, npd, ra, rb, p, ss, ii, ww, m, r, mv);

    // 惑星の初期位置 (x0)、速度 (v0)、質量、半径、離心率を使用して、新しい N6LMassPoint オブジェクトを初期化します
    mp[i] = new N6LMassPoint(planet[i].x0, planet[i].v0, m, r, e);
  }
  return true; // CSV データ処理が正常に完了したことを示します
}


// 惑星の軌道線を設定およびレンダリングする関数。
// この関数は、各惑星の軌道に沿った点を計算し、それらを使用して X3D シーンに線を描画します。
function setline() {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;
  var i; // 惑星のループカウンタ
  var j; // 軌道セグメントのループカウンタ
  var k; // 行列/ベクトル成分のループカウンタ
  var n = 32; // 軌道を分割するセグメント数（多角形近似を描画するため）
  var str; // 線分の座標を格納する文字列

  // インデックス 1 から各惑星をループします（インデックス 0 は太陽で、通常は軌道線はありません）
  for(i = 1; i < planetnum; i++) {
    str = ""; // 現在の惑星の軌道の座標文字列をリセットします
    var x0; // 軌道の開始点を格納する変数（ループを閉じるため）

    // 惑星の軌道1公転につき32セグメントを計算します。
    for(j = 0; j < n; j++) {
      // 現在のセグメントの角度変位を計算します。
      // この式は、周期（360度 * 360日 / 年間365.2425日 / 惑星の平均運動）の割合を変換して、このセグメントでシミュレーションする追加日数を決定します。
      // var ad = (360.0 * 360.0 / 365.2425 / planet[i].m_nperday) * (j / n);
      // 惑星の紀元から現在のシミュレーション日までの合計日数を計算します。
      var days = (dat.getTime() - planet[i].m_dat0.getTime()) / msecPerDay;
      var nday = days + ad; // この点のシミュレーション日を取得するために、角変位日数を加算します。

      var xx = new Array(new N6LVector(3)); // 位置ベクトル (x, y, z) を保持する配列
      // ケプラー要素を用いて、エポックから 'nday' 日後の惑星の位置 (xx) を計算します。
      var f = planet[i].kepler(nday, xx);
      var x1 = new N6LVector(3); // 現在の点の位置を表す新しいベクトル
      x1.x[0] = xx[0].x[0];
      x1.x[1] = xx[0].x[1];
      x1.x[2] = 0.0; // 軌道は最初に2次元平面 (z=0) で計算されると仮定します。

      if(j == 0) x0 = new N6LVector(x1); // 後で軌道ループを閉じるために最初の点を保存します。
      // 現在の点の座標を X3DOM 形式 (Y, -X, Z) で文字列に追加します。
      // 視覚的に表現するために、AU と Zoom でスケーリングします。
      str += (x1.x[1] / CNST_AU / Zoom).toString() + " " + (-x1.x[0] / CNST_AU / Zoom).toString() + ", ";
    }
    // 軌道線を閉じるために開始点を再度追加し、完全なループを形成します。
    str += (x0.x[1] / CNST_AU / Zoom).toString() + " " + (-x0.x[0] / CNST_AU / Zoom).toString();

    // 軌道角 (昇交点経度、傾斜角、近点引数) をラジアンに変換します。
    // CNST_DRは、度からラジアンへの変換に使用する定数です。
    var ss = planet[i].m_s * planet[i].CNST_DR; // 昇交点の経度
    var ii = planet[i].m_i * planet[i].CNST_DR; // 傾斜角
    var ww = planet[i].m_w * planet[i].CNST_DR; // 近点引数

    var vec = new N6LVector(3); // 軸定義用の一時ベクトル
    var mat = new N6LMatrix(3); // 3x3回転行列
    // Z軸(ss)、Y軸(-ii)、Z軸(ww)の周りの回転を適用して回転行列を構築します。
    // これにより、軌道が軌道面から黄道面に変換されます。
    mat = mat.UnitMat().RotAxis(vec.UnitVec(2), ss).RotAxis(vec.UnitVec(1).Mul(-1.0), ii).RotAxis(vec.UnitVec(2), ww);

    // X3DOM の回転表現用に 4x4 行列 (MatWK) を準備します。
    // X3DOM は回転にクォータニオンのような表現を使用し、多くの場合、4 成分のベクトル (軸-角度またはクォータニオン) として表されます。
    // N6LMatrix は、X3DOM の 'rotation' 属性に適した形式に変換されます。
    var VecWK = new N6LVector(4);
    var MatWK = new N6LMatrix(4);
    MatWK.x[0] = VecWK.UnitVec(0); // 最初の行を初期化します（同次座標系の場合が多いですが、bHomo は false に設定されています）。
    MatWK.x[0].bHomo = false; // この行の同次座標を無効にします。
    for(k = 1; k < 4; k++) { // 3x3 回転行列から 4x4 行列の残りの部分を取得します。
      MatWK.x[k] = mat.x[k - 1].NormalVec().ToHomo(); // 3x3 行列の行を同次ベクトルに変換します。
      MatWK.x[k].x[0] = 0.0; // 最初の要素を 0 に設定します（回転のみ）。
      MatWK.x[k].bHomo = false; // これらの行の同次座標を無効にします。
    }
    VecWK = MatWK.NormalMat().Vector(); // 正規化された 4x4 行列から回転ベクトル（おそらくクォータニオンまたは軸角度）を抽出します。

    var elm; // X3D要素を保持する変数
    var sp; // X3DOM SFVec3fまたはSFRotationを保持する変数

    // 軌道線の「IndexedLineSet」または同様の要素を更新します。
    // 「lineSegments」属性は、座標ペアの文字列を受け取る可能性があります。
    elm = document.getElementById(IDL[i]);
    elm.setAttribute('lineSegments', new String(str));

    // 計算された回転を軌道線の変換に適用します。
    elm = document.getElementById(IDT[i]); // 軌道線のTransformノードを取得します。
    sp = VecWK.ToX3DOM(); // 回転ベクトルをX3DOMの回転形式に変換します。
    elm.setAttribute('rotation', sp.toString()); // 回転属性を適用します
  }
}


```
---
  
# ケプラー方程式  
[目次に戻る](Home-Japanese#目次)  
  
このセクションでは、ケプラー軌道計算法の実装について詳しく説明します。  
この方法は、中心天体の周りの惑星運動を計算量を抑えてシミュレートする方法を提供します。  
  
* **InitKepler():**  
この関数は、ケプラー法が選択された場合、シミュレーションを初期化します。  
惑星データが読み込まれていることを確認し（まだ読み込まれていない場合）、UIから現在の日付を取得し、  
PlanetInit() を呼び出して、この日付に基づいてケプラー力学を用いてすべての惑星の初期位置を計算します。  
  
* **UpdateFrameKepler():**  
この関数は、ケプラー軌道力学を使用する場合に、シミュレーションフレームを更新します。  
定義された時間ステップ (dt) だけシミュレーション時間 (time) を進め、新しいシミュレーション日付を計算します。  
重要なのは、この新しい日付を使って PlanetInit() を再度呼び出し、各惑星の位置をその時点において正確に再計算することです。  
最後に、X3DOM シーン内のビジュアル要素 (setmp()) と UI の日付表示 (setday()) を更新します。  
  
**JavaScript**  
  
```JavaScript

// ケプラー軌道計算のためにシミュレーションを初期化します。
function InitKepler() {
  if(!bRead) fFst = 1; // 惑星データがまだ読み込まれていない場合は、fFst を 1 に設定して CSV の読み取りをトリガーします。
  dat = getnow(); // UI から現在の日付と時刻を取得します。
  PlanetInit(dat); // 現在の日付に基づいて惑星の位置を初期化します。
}

// ケプラー軌道力学に基づいてシミュレーションフレームを更新します。
function UpdateFrameKepler() {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;

  var dat1; // 新しく計算された日付を保持する変数
  var day = time / msecPerDay; // シミュレーション開始時刻からの経過日数を計算する
  var tm = dt; // このフレームの現在の時間ステップ
  if(dt != 0.0) { // 時間ステップが0でない場合のみ処理を進める
    time = time + tm; // 経過時間の合計を累計する
    var datt = dat.getTime(); // 基準日のタイムスタンプを取得する
    var dat1t = datt + time; // 経過時間を加算して新しいタイムスタンプを計算します
    var dat1 = new Date(dat1t); // 更新された時刻の新しい Date オブジェクトを作成します

    PlanetInit(dat1); // 新しい日付に基づいて惑星の位置を再初期化します
    setmp(); // 新しい惑星の位置で X3DOM 要素を更新します
    setday(dat1); // UI の日付/時刻入力フィールドを更新します
  }
}

```
  
---
  
# ルンゲ・クッタ法  
[目次に戻る](Home-Japanese#目次)  
  
このセクションでは、N 体シミュレーションにおけるルンゲ・クッタ法の実装について説明します。  
この法は、複数の天体間の重力相互作用をより忠実にモデル化するアプローチを提供します。  
  
* **InitRelative():**  
この関数は、N 体（相対）計算法が選択された場合、シミュレーションを初期化します。  
惑星データが読み込まれ、現在の日付を取得した後、PlanetInit() を呼び出して初期位置を取得します。  
次に、N 体シミュレーション専用の時間ステップ (dt) を秒単位で設定します。  
最後に、初期 N6LMassPoint オブジェクトのコピーを作成し、rk.Init() に渡します。  
rk.Init() は、ルンゲ・クッタ法ソルバーを設定して複雑な反復計算を開始します。  
  
* **UpdateFrameRelative():**  
この関数は、N体ルンゲ・クッタ法を用いてシミュレーションフレームを進めます。  
現在のフレームのトータルの時間進行を計算し、重力の正確な積分を保証するために複数のサブステップを実行します。  
各サブステップでは、rk.UpdateFrame() が呼び出され、すべての質点の新しい位置と速度が計算されます。  
各サブステップでは、太陽の原点補正が適用され、すべての惑星の位置が調整され、太陽が原点に固定されます。  
すべてのサブステップの後、シミュレーションデータが更新され、setmp() が呼び出されて、  
X3DOM シーンが新しい相対的な惑星の位置で更新されます。  
  
**JavaScript**  
  
```JavaScript

// N 体（相対）計算用にシミュレーションを初期化します
function InitRelative() {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;
  if(!bRead) fFst = 1; // 惑星データが読み込まれていない場合は、fFst を 1 に設定して CSV の読み取りをトリガーします。
  dat = getnow(); // UI から現在の日時を取得します。
  PlanetInit(dat); // 現在の日付に基づいて惑星の位置を初期化します（N 体シミュレーションの初期状態）。
  dt = Speed * 60 * 60; // N 体シミュレーションの時間ステップ (dt) を秒単位で設定します。
  var pmp = new Array(); // Runge-Kutta ソルバーの質量点を保持する一時配列。
  var i;
  for(i = 0; i < planetnum; i++) pmp[i] = new N6LMassPoint(mp[i]); // 現在の質量点のコピーを作成します。
  rk.Init(pmp, dt); // 質量点と時間ステップを使用して Runge-Kutta (rk) ソルバーを初期化します。
}

// N 体 (相対) 計算法を使用してシミュレーションフレームを更新します。
function UpdateFrameRelative() {
  // 時間単位変換用の定数（ローカルで再宣言）
  var msecPerMinute = 1000 * 60;
  var msecPerHour = msecPerMinute * 60;
  var msecPerDay = msecPerHour * 24;

  var dat1; // 新しく計算された日付を保持する変数
  // このフレームのシミュレーション時間の合計進行秒数を計算する
  var tm =Math.abs(Speed) * msecPerDay / 1000;
  var adt = Math.abs(dt); // 時間ステップの絶対値
  var t; // サブステップのループカウンタ
  var i; // 惑星のループカウンタ
  if(dt != 0.0) { // 時間ステップがゼロでない場合のみ処理を進める
    // より正確なN体積分（ルンゲ・クッタ法）のためにサブステップをループする
    for(t = adt; t <= tm; t += adt) {
      time = time + dt * 1000; // 経過時間の合計をミリ秒単位で積分する
      // ルンゲ・クッタ法を用いて質点（惑星）を更新する
      rk.UpdateFrame();

      // 太陽の原点補正：太陽が原点に位置するように、すべての惑星の位置を調整します。
      for(i = 1; i < planetnum; i++) { // インデックス 1 から開始します（インデックス 0 が太陽と仮定）
        rk.mp[i].x = rk.mp[i].x.Sub(rk.mp[0].x); // 他の惑星から太陽の位置ベクトルを減算します。
        mp[i].x = new N6LVector(rk.mp[i].x); // 新しい相対位置でメインの 'mp' 配列を更新します。
      }
      rk.mp[0].x = rk.mp[0].x.ZeroVec(); // 太陽の位置を明示的に 0（原点）に設定します。
    }
    var datt = dat.getTime(); // 基準日のタイムスタンプを取得します。
    var dat1t = datt + time; // 新しいタイムスタンプを計算します
    var dat1 = new Date(dat1t); // 更新された時刻の新しい Date オブジェクトを作成します
    setmp(); // 新しい惑星の位置で X3DOM 要素を更新します
    setday(dat1); // UI の日付/時刻入力フィールドを更新します
  }
}

```

---

---

[目次に戻る](Home-Japanese#目次)  
[NAS6LIB リポジトリに戻る [Wiki 外のリンク]](https://github.com/NAS6mixfoolv/NAS6LIB/)  
