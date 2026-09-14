# NAS6LIB wiki へようこそ！  
  
このwikiでは、チュートリアル、アーキテクチャ、高度な機能、詳細な技術仕様など、  
NAS6LIBに関する詳細な情報を提供しています。  
**このwikiの主な目的は、ユーザーがNAS6LIBを効果的に活用し、  
一般的な質問を自力で解決できるようにすることで、  
直接的なサポートの必要性を最小限に抑えることです。**  
  
---  
  
[支援する](https://github.com/sponsors/NAS6mixfoolv)  
  
---  
  
## 特徴  
- 水星の近日点進動を99.9%以上の精度で再現  
- 2.5PN項を含む相対論効果の検証可能  
  
---  
  
**動作環境（オプション）**  
  
NAS6LIBは主要なブラウザ環境で動作します。  
現在、以下のライブラリをオプションとして動作させることを確認していますが、必須ではありません。  
jQuery 3.7.1  
x3dom 1.8.3  
ThreeJS R177  
  
関連ファイルは順次更新されます。  
  
---
  
* **NAS6LIBの目的と使用例**  
  
NAS6LIBは精密な数値計算に特化しており、その多くは3DCGや物理計算分野の計算をカプセル化しているため、  
比較的簡単に記述できます。また、NAS6LIB は、シングルスレッド環境で JavaScript による疑似マルチスレッドを  
実現するためのタイマー制御機能を提供し、柔軟なキーボード入力検出機能も提供します。  
  
* **実際の使用例**  
  
疑似マルチスレッドの実現  
    * [N6LTimerMan を使えば、JavaScript でマルチスレッドを簡単に実装できます](Basic‐Tutorials‐Japanese#n6ltimerman-を使えばjavascript-でマルチスレッドを簡単に実装できます)  
  
キーボード入力のカスタマイズ  
* [入力処理（キーボード）](Advanced‐Topics‐Japanese#-入力処理-キーボード)  
  
太陽系惑星軌道シミュレータ  
相対性理論衛星軌道シミュレータ  
* [物理シミュレーション(ケプラー法とルンゲ・クッタ法)](Physics‐Simulations‐(Kepler‐&‐Runge‐Kutta)‐Japanese#物理シミュレーション-ケプラー--ルンゲクッタ)  
  
フレネル反射を用いた水面の表現  
* [カスタムThreeJS シェーダー](Custom‐ThreeJS‐Shaders‐Japanese)  
  
---
  
# 目次  
  
---
  
### Wiki 外部リンク  
  
* [NAS6LIB リポジトリ](https://github.com/NAS6mixfoolv/NAS6LIB)  
  
* [LICENCE.md](LICENCE‐Japanese) : GPLv3.0  
* [README.md](README‐Japanese) : はじめに  
* [ClassMethod.md](ClassMethod‐Japanese) : クラスメソッドリファレンス  
* [AdvancedReadMe.md](AdvancedReadMe‐Japanese) : 詳細情報  
* [DeepRelativityDiscussion.md](DeepRelativityDiscussion‐Japanese) : Deep Relativityに関するディスカッション  
* [Zipファイルリンク](README‐Japanese#zipファイル-リンク) : 頻繁に更新されるZipファイルの一覧  
  
---
  
### Wiki内部リンク  
  
* [English version 英語版](Home)  
  
* [リリースノート](Release‐Notes‐Japanese)  
* [NAS6LIB_2_1_1](Release‐Notes‐Japanese#nas6lib_2_1_1)  
* [NAS6LIB_2_1_2](Release‐Notes‐Japanese#nas6lib_2_1_2)  
  
* [学習順序](Study‐order‐Japanese) : ご希望の場合各学習順序の目次をご覧になるには、ここをクリックしてください。  
  
* [プロジェクトテンプレートと基本チュートリアル](Basic‐Tutorials‐Japanese#プロジェクトテンプレートと基本チュートリアル) : シンプルテンプレートの紹介  
  * [インストールとセットアップガイド](Basic‐Tutorials‐Japanese#インストールとセットアップガイド)  
  * [最小チュートリアル](Basic‐Tutorials‐Japanese#最小チュートリアル)  
  * [行列とベクトル（基本演算）](Basic‐Tutorials‐Japanese#行列とベクトル基本演算)  
  * [N6LMatrixとN6LVectorの基本](Basic‐Tutorials‐Japanese#-n6lmatrix-と-n6lvector-の基本)  
    * [作成、初期化](Basic‐Tutorials‐Japanese#-作成初期化)  
    * [加算、減算、乗算（ベクトルと行列、行列と行列）、除算（便宜上）](Basic‐Tutorials‐Japanese#-加算減算乗算ベクトルと行列行列と行列除算便宜上)  
    * [正規化、絶対値](Basic‐Tutorials‐Japanese#-正規化絶対値)  
    * [内積、外積 (ベクトル)](Basic‐Tutorials‐Japanese#-内積外積-ベクトル)  
    * [転置、逆行列 (行列)](Basic‐Tutorials‐Japanese#-転置逆行列-matrix)  
    * [座標変換の基本](Basic‐Tutorials‐Japanese#-座標変換の基本)  
    * [回転、平行移動、スケール行列の作成と適用](Basic‐Tutorials‐Japanese#-回転平行移動スケール行列の作成と適用)  
    * [ローカル座標とワールド座標間の変換](Basic‐Tutorials‐Japanese#-ローカル座標とワールド座標の変換)  
    * [回転行列の行優先と列優先の配置について](Basic‐Tutorials‐Japanese#回転行列の行優先と列優先の配置について)  
    * [同次座標とbHomoフラグ](Basic‐Tutorials‐Japanese#-同次座標と-bhomo-フラグ)  
    * [NAS6LIBにおける同次座標の特別な配置が計算上問題ないことの証明](Basic‐Tutorials‐Japanese#nas6libにおける同次座標の特別な配置が計算上問題ないことの証明)  
    * [NAS6LIBにおける型識別による抽象化N6L](Basic‐Tutorials‐Japanese#n6l-における型識別による抽象化)  
  * [クォータニオン (N6LQuaternion)](Basic‐Tutorials‐Japanese#-クォータニオン-n6lquaternion)  
    * [クォータニオンの基礎](Basic‐Tutorials‐Japanese#-クォータニオンの基礎)  
    * [回転表現としてのクォータニオンの利点 (ジンバルロックの回避など)](Basic‐Tutorials‐Japanese#-回転表現としてのクォータニオンの利点-ジンバルロックの回避)  
    * [作成、初期化](Basic‐Tutorials‐Japanese#-作成初期化-1)  
    * [乗算、正規化](Basic‐Tutorials‐Japanese#-乗算正規化)  
    * [行列との相互変換 (N6LQuaternion、N6LVector、およびN6LMatrix)](Basic‐Tutorials‐Japanese#-行列の相互変換-n6lquaternionn6lvectorn6lmatrix-の連携)  
    * [アニメーションSlerp（球面線形補間）などへの応用](Basic‐Tutorials‐Japanese#-アニメーションslerp球面線形補間などへの応用)  
    * [クォータニオン球面補間表示](Basic‐Tutorials‐Japanese#-クォータニオン球面補間表示)  
  * [カメラと投影](Basic‐Tutorials‐Japanese#-カメラと投影)  
    * [簡単な透視投影テスト](Basic‐Tutorials‐Japanese#シンプルな透視投影テスト)  
    * [スクリーン(x,y)から3D(X,Y,Z)座標への変換(ピッキング)](Basic‐Tutorials‐Japanese#スクリーン座標-xy-から-3d-座標-xyz-への変換-ピッキング)  
    * [ビューマトリックス](Basic‐Tutorials‐Japanese#-ビューマトリックス)  
    * [LookAtマトリックスの構築](Basic‐Tutorials‐Japanese#-lookat-行列の構築)  
    * [カメラの移動と回転](Basic‐Tutorials‐Japanese#-カメラの移動と回転)  
    * [投影マトリックス](Basic‐Tutorials‐Japanese#-投影行列)  
    * [透視投影の設定](Basic‐Tutorials‐Japanese#-透視投影の設定)  
    * [正投影の設定](Basic‐Tutorials‐Japanese#-正投影の設定)  
  * [N6LTimerManによる時間管理](Basic‐Tutorials‐Japanese#-n6ltimerman-による時間管理)  
    * [メインスレッドの構築](Basic‐Tutorials‐Japanese#メインスレッドの構築)：メインスレッドの作成方法を習得することが最も重要です。  
    * [N6LTimerMan を使えば、JavaScript でマルチスレッドを簡単に実装できます](Basic‐Tutorials‐Japanese#n6ltimerman-を使えばjavascript-でマルチスレッドを簡単に実装できます)  
* [数学と物理学の基礎](Mathematical‐and‐physical‐foundations‐Japanese)  
  * [ベクトル](Mathematical‐and‐physical‐foundations‐Japanese#ベクトル)  
  * [行列](Mathematical‐and‐physical‐foundations‐Japanese#行列)  
  * [四元数](Mathematical‐and‐physical‐foundations‐Japanese#クォータニオン)  
  * [数学的付録](Mathematical‐and‐physical‐foundations‐Japanese#数学的付録)  
    * [虚数単位の幾何学的解釈と回転](Mathematical‐and‐physical‐foundations‐Japanese#虚数単位と回転の幾何学的解釈)  
    * [ベクトルの内積、外積、直交軸の関係](Mathematical‐and‐physical‐foundations‐Japanese#ベクトルの内積外積直交軸の関係)  
* [N6LDate/暦ライブラリ](N6LDateJapanese#n6ldate-%E9%AB%98%E7%B2%BE%E5%BA%A6%E6%9A%A6%E8%A8%88%E7%AE%97%E3%82%AF%E3%83%A9%E3%82%B9)  
* [N6LBigFloatCulclator/任意桁数計算ライブラリ](N6LBigFloatCalculatorJapanese#-n6lbigfloatcalculator--%E4%BB%BB%E6%84%8F%E7%B2%BE%E5%BA%A6%E5%AE%9F%E6%95%B0%E8%A8%88%E7%AE%97%E3%82%AF%E3%83%A9%E3%82%B9)
* [物理シミュレーション(ケプラー法とルンゲ・クッタ法)](Physics‐Simulations‐(Kepler‐&‐Runge‐Kutta)‐Japanese#物理シミュレーション-ケプラー--ルンゲクッタ)  
  * [ケプラー方程式](Physics‐Simulations‐(Kepler‐&‐Runge‐Kutta)‐Japanese#ケプラー方程式)  
  * [ルンゲ・クッタ法](Physics‐Simulations‐(Kepler‐&‐Runge‐Kutta)‐Japanese#ルンゲクッタ法)  
* [3Dレンダリングライブラリとの統合](Integration‐with‐3D‐Rendering‐Libraries‐Japanese)  
  * [一般的な配置ルールによるNAS6LIBへのアクセス](Integration‐with‐3D‐Rendering‐Libraries‐Japanese#一般的な配置ルールでnas6libにアクセスする)  
  * [X3DOMとの共存](Integration‐with‐3D‐Rendering‐Libraries‐Japanese#x3dom-との共存)  
    * [testpoly.htm](Integration‐with‐3D‐Rendering‐Libraries‐Japanese#testpolyhtm)  
    * [rottest.htm](Integration‐with‐3D‐Rendering‐Libraries‐Japanese#rottesthtm)  
  * [Three.js (3JS)との共存](Integration‐with‐3D‐Rendering‐Libraries‐Japanese#threejs-3js-との共存)  
    * [NAS6LIBとThree.js](Integration‐with‐3D‐Rendering‐Libraries‐Japanese#nas6lib-と-threejs-の連携の概要)  
    * [test3JS000.htm](Integration‐with‐3D‐Rendering‐Libraries‐Japanese#test3js000htm)  
    * [test3js.htm](Integration‐with‐3D‐Rendering‐Libraries‐Japanese#test3jshtm)  
    * [rottest3js.htm](Integration‐with‐3D‐Rendering‐Libraries‐Japanese#rottest3jshtm)  
* [入力処理（キーボード）](Advanced‐Topics‐Japanese#-入力処理-キーボード)  
  * [将来の実装アイデア：統合N6LInputシステム](Advanced‐Topics‐Japanese#将来の実装アイデア統合-n6linput-システム)  
* [カスタムThreeJS シェーダー](Custom‐ThreeJS‐Shaders‐Japanese)  
  * [TransparentShader.js](Custom‐ThreeJS‐Shaders‐Japanese#transparentshaderjs)  
  * [WaterPlane.js](Custom‐ThreeJS‐Shaders‐Japanese#waterplanejs)  
* [高度なトピック](Advanced‐Topics‐Japanese)  
  * [高度なトピックのためのデバッグ手法](Advanced‐Topics‐Japanese#高度なトピックのためのデバッグ手法)  
  * [プログラミングのヒント](Advanced‐Topics‐Japanese#プログラミングのヒント)  
    * [非同期処理のための同期ソリューション](Advanced‐Topics‐Japanese#-非同期処理のための同期ソリューション)  
    * [マネージクラスの模倣としてのクラステンプレート](Advanced‐Topics‐Japanese#マネージクラスの模倣としてのクラステンプレート)  
    * [クラス設計は、マネージクラスにおける二項演算子の考え方に基づいています](Advanced‐Topics‐Japanese#クラス設計はマネージクラスにおける二項演算子の考え方に基づいています)  
  * [最適化のヒント](Advanced‐Topics‐Japanese#-最適化のヒント)  
    * [回転を高速化するためにクォータニオンを使用する](Advanced‐Topics‐Japanese#回転を高速化するにはクォータニオンを使用する)  
  * [数値安定性、Quaternion、および丸め誤差のデバッグ](Advanced‐Topics‐Japanese#-数値安定性Quaternionおよび丸め誤差のデバッグ)  
    * [クォータニオンの正規化とデバッグの落とし穴（SLERPの前提条件）](Advanced‐Topics‐Japanese#クォータニオンの正規化とデバッグの落とし穴SLERPの前提条件)  
    * [対数クォータニオンの正規化とデバッグの落とし穴（リー代数空間）](Advanced‐Topics‐Japanese#対数クォータニオンの正規化とデバッグの落とし穴リー代数空間)  
    * [浮動小数点丸め誤差への効果的な解決策（イプシロン・スナップ）](Advanced‐Topics‐Japanese#浮動小数点丸め誤差への効果的な解決策イプシロンスナップ)  
  * [カスタマイズ](Advanced‐Topics‐Japanese#-カスタマイズ)  
  * ■■■ **[FAQ](Advanced‐Topics‐Japanese#-faq)** ■■■  
    * [Q: Three.js を R148 以降にアップグレードした時](Advanced‐Topics‐Japanese#q-threejs-を-r148-以降にアップグレードした後)  
    * [X3domxxx.jsの修正に関する-faq](Advanced‐Topics‐Japanese#x3domxxxjs-の修正に関する-faq)  
  * [円周率多角形近似アルキメデスとピタゴラスの図形](Archimedes%E2%80%90and%E2%80%90Pythagoras's%E2%80%90Figures%E2%80%90Japanese)  
  
---
  
[NAS6LIB リポジトリに戻る [Wiki 外のリンク]](https://github.com/NAS6mixfoolv/NAS6LIB/)  


