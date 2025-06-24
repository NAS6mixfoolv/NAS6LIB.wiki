# NAS6LIB wiki へようこそ！  
  
このwikiでは、チュートリアル、アーキテクチャ、高度な機能、詳細な技術仕様など、  
NAS6LIBに関する詳細な情報を提供しています。  
**このwikiの主な目的は、ユーザーがNAS6LIBを効果的に活用し、  
一般的な質問を自力で解決できるようにすることで、  
直接的なサポートの必要性を最小限に抑えることです。**  
  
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
* [N6LTimerMan を使えば JavaScript で簡単にマルチスレッドを実装できます](Basic-Tutorials-Japanese#n6ltimerman-makes-it-easy-to-implement-multi-threading-in-javascript)  
  
キーボード入力のカスタマイズ  
* [入力処理 (キーボード)](Advanced-Topics-Japanese#-input-handling-keyboard)  
  
太陽系惑星軌道シミュレータ  
相対性理論衛星軌道シミュレータ  
* [物理シミュレーション (ケプラー & ルンゲ・クッタ)](Physics-Simulations-(Kepler-&-Runge-Kutta)-Japanese)  
  
フレネル反射を用いた水面の表現  
* [カスタム ThreeJS シェーダー](Custom-ThreeJS-Shaders-Japanese)  
  
---
  
# 目次  
  
---
  
### Wiki 外部リンク  
  
* [NAS6LIB リポジトリ](https://github.com/NAS6mixfoolv/NAS6LIB)  
  
* [LICENCE.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/LICENCE.md) : GPLv3.0  
* [README.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/README.md) : はじめに  
* [ClassMethod.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/ClassMethod.md) : クラスメソッドリファレンス  
* [AdvancedReadMe.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/AdvancedReadMe.md) : 詳細情報  
* [DeepRelativityDiscussion.md](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/DeepRelativityDiscussion.md) : Deep Relativityに関するディスカッション  
* [Zipファイルリンク](https://github.com/NAS6mixfoolv/NAS6LIB/blob/main/README.md#zip-files-links) : 頻繁に更新されるZipファイルの一覧  
  
---
  
### Wiki内部リンク  
  
* [English version 英語版](Home)  
  
* [リリースノート](Release-Notes-Japanese#release-notes)  
* [NAS6LIB_2_1_1](Release-Notes-Japanese#nas6lib_2_1_1)  
* [NAS6LIB_2_1_2](Release-Notes-Japanese#nas6lib_2_1_2)  
  
* [学習順序](Study-order-Japanese#study-order) : ご希望の場合各学習順序の目次をご覧になるには、ここをクリックしてください。  
  
* [プロジェクトテンプレートと基本チュートリアル](Basic-Tutorials-Japanese#project-template-and-basic-tutorials) : シンプルテンプレートの紹介  
  * [インストールとセットアップガイド](Basic-Tutorials-Japanese#installation-and-setup-guide)  
  * [最小チュートリアル](Basic-Tutorials-Japanese#minimal-tutorial)  
  * [行列とベクトル（基本演算）](Basic-Tutorials-Japanese#matrices-and-vectors-fundamental-operations)  
  * [N6LMatrixとN6LVectorの基本](Basic-Tutorials-Japanese#-n6lmatrix--n6lvector-basics)  
    * [作成、初期化](Basic-Tutorials-Japanese#-creation-initialization)  
    * [加算、減算、乗算（ベクトルと行列、行列と行列）、除算（利便性のため)  
    * [正規化、絶対値](Basic-Tutorials-Japanese#-normalization-absolute-value)  
    * [内積、外積 (ベクトル)](Basic-Tutorials-Japanese#-inner-product-cross-product-vector)  
    * [転置、逆行列 (行列)](Basic-Tutorials-Japanese#-transpose-inverse-matrix-matrix)  
    * [座標変換の基本](Basic-Tutorials-Japanese#-coordinate-transformation-basics)  
    * [回転、平行移動、スケール行列の作成と適用](Basic-Tutorials-Japanese#-creating-and-applying-rotation-translation-and-scale-matrices)  
    * [ローカル座標とワールド座標間の変換]座標](Basic-Tutorials-Japanese#ローカル座標とワールド座標間の変換)  
    * [回転行列の行優先と列優先の配置について](Basic-Tutorials-Japanese#回転行列の行優先と列優先の配置について)  
    * [同次座標とbHomoフラグ](Basic-Tutorials-Japanese#同次座標--bhomoフラグ)  
    * [NAS6LIBにおける同次座標の特別な配置が計算上問題ないことの証明](Basic-Tutorials-Japanese#nas6libにおける同次座標の特別な配置が計算上問題ないことの証明)  
    * [NAS6LIBにおける型識別による抽象化N6L](基本チュートリアル#nにおける型識別による抽象化6l)  
  * [クォータニオン (N6LQuaternion)](Basic-Tutorials-Japanese#-quaternions-n6lquaternion)  
    * [クォータニオンの基礎](Basic-Tutorials-Japanese#-quaternion-basics)  
    * [回転表現としてのクォータニオンの利点 (ジンバルロックの回避など)](Basic-Tutorials-Japanese#-benefits-of-quaternions-as-rotation-representation-avoiding-gimbal-lock)  
    * [作成、初期化](Basic-Tutorials-Japanese#-creation-initialization-1)  
    * [乗算、正規化](Basic-Tutorials-Japanese#-multiplication-normalization)  
    * [行列との相互変換 (N6LQuaternion、N6LVector、およびN6LMatrix)](Basic-Tutorials-Japanese#-相互変換--n6lquaternion-n6lvector-and-n6lmatrix)  
    * [アニメーションSlerp（球面線形補間）などへの応用](Basic-Tutorials-Japanese#-アニメーションSlerp-球面線形補間などへの応用)  
  * [カメラと投影](Basic-Tutorials-Japanese#-カメラと投影)  
    * [簡単な透視投影テスト](Basic-Tutorials-Japanese#簡単な透視投影テスト)  
    * [スクリーン(x,y)から3D(X,Y,Z)座標への変換(ピッキング)](Basic-Tutorials-Japanese#スクリーンxy座標から3Dxyz座標への変換-ピッキング)  
    * [ビューマトリックス](Basic-Tutorials-Japanese#-view-matrix)  
    * [LookAtマトリックスの構築](Basic-Tutorials-Japanese#-constructing-the-lookat-matrix)  
    * [カメラの移動と回転](Basic-Tutorials-Japanese#-camera-movement-and-rotation)  
    * [投影マトリックス](Basic-Tutorials-Japanese#-projection-matrix)  
    * [透視投影の設定](Basic-Tutorials-Japanese#-setting-perspective-projection)  
    * [正投影の設定](Basic-Tutorials-Japanese#-setting-orthographic-projection)  
  * [N6LTimerManによる時間管理](Basic-Tutorials-Japanese#-time-management-with-n6ltimerman)  
    * [メインスレッドの構築](Basic-Tutorials-Japanese#building-the-main-thread)：メインスレッドの作成方法を習得することが最も重要です。  
    * [N6LTimerMan を使えば、JavaScript でマルチスレッドを簡単に実装できます](Basic-Tutorials-Japanese#n6ltimerman-makes-it-easy-to-implement-multi-threading-in-javascript)  
* [数学と物理学の基礎](Mathematical-and-physical-foundations-Japanese)  
  * [ベクトル](Mathematical-and-physical-foundations-Japanese#vector)  
  * [行列](Mathematical-and-physical-foundations-Japanese#matrix)  
  * [四元数](Mathematical-and-physical-foundations-Japanese#quaternion)  
  * [数学的付録](Mathematical-and-physical-foundations-Japanese#mathematical-appendix)  
    * [虚数単位の幾何学的解釈と回転](数学と物理学の基礎#虚数単位と回転の幾何学的解釈)  
    * [ベクトルの内積、外積、直交軸の関係](数学と物理学の基礎#ベクトルの内積、外積、直交軸の関係)  
* [物理シミュレーション(ケプラー法とルンゲ・クッタ法)](物理シミュレーション(ケプラー法とルンゲ・クッタ法))  
  * [ケプラー方程式](物理シミュレーション(ケプラー法とルンゲ・クッタ法))  
  * [ルンゲ・クッタ法](物理シミュレーション(ケプラー法とルンゲ・クッタ法))  
* [3Dレンダリングライブラリとの統合](Integration-with-3D-Rendering-Libraries-Japanese)  
  * [一般的な配置ルールによるNAS6LIBへのアクセス](Integration-with-3D-Rendering-Libraries-Japanese#access-nas6lib-with-general-placement-rules)  
  * [X3DOMとの共存](Integration-with-3D-Rendering-Libraries-Japanese#coexistence-with-x3dom)  
    * [testpoly.htm](Integration-with-3D-Rendering-Libraries-Japanese#testpolyhtm)  
    * [rottest.htm](Integration-with-3D-Rendering-Libraries-Japanese#rottestthtm)  
  * [Three.js (3JS)との共存](Integration-with-3D-Rendering-Libraries-Japanese#coexistence-with-threejs-3js)  
    * [NAS6LIBとThree.js](3Dレンダリングライブラリとの統合#nas6libとthreejsの連携の概要)  
    * [test3JS000.htm](3Dレンダリングライブラリとの統合#test3js000htm)  
    * [test3js.htm](3Dレンダリングライブラリとの統合#test3jshtm)  
    * [rottest3js.htm](3Dレンダリングライブラリとの統合#rottest3jshtm)  
* [入力処理（キーボード）](高度なトピック#入力処理-キーボード)  
  * [将来の実装アイデア：統合N6LInputシステム](高度なトピック#将来の実装アイデア-統合n6linputシステム)  
* [カスタムThreeJS シェーダー](Custom-ThreeJS-Shaders-Japanese)  
  * [TransparentShader.js](Custom-ThreeJS-Shaders-Japanese#transparentshaderjs)  
  * [WaterPlane.js](Custom-ThreeJS-Shaders-Japanese#waterplanejs)  
* [高度なトピック](Advanced-Topics-Japanese)  
  * [高度なトピックのためのデバッグ手法](Advanced-Topics-Japanese#debugging-techniques-for-advanced-topics)  
  * [プログラミングのヒント](Advanced-Topics-Japanese#programing-tips)  
    * [非同期処理のための同期ソリューション](Advanced-Topics-Japanese#-synchronization-solutions-for-asynchronous-processing)  
    * [クラス設計は、マネージクラスにおける二項演算子の考え方に基づいています](Advanced-Topics-Japanese#class-design-is-based-on-the-idea-of-マネージクラスの二項演算子  
  * [最適化のヒント](Advanced-Topics#-optimization-tips-Japanese)  
    * [回転を高速化するためにクォータニオンを使用する](Advanced-Topics-Japanese#use-quaternions-for-faster-rotation)  
  * [数値問題のデバッグ](Advanced-Topics-Japanese#-debugging-numerical-issues)  
    * [クォータニオンの正規化とデバッグの落とし穴](Advanced-Topics-Japanese#quaternion-normalization-and-debugging-pitfalls)  
    * [浮動小数点の丸め誤差に対する効果的な解決策](Advanced-Topics-Japanese#effective-solutions-to-floating-point-rounding-errors)  
  * [カスタマイズ](Advanced-Topics-Japanese#-customization)  
  * ■■■ **[FAQ](Advanced-Topics-Japanese#-faq)** ■■■  
    * [Q: Three.js を R148 以降にアップグレードした時](Advanced-Topics-Japanese#q-after-upgrading-threejs-beyond-r148)  
  
---
  
[NAS6LIB リポジトリに戻る [Wiki 外のリンク]](https://github.com/NAS6mixfoolv/NAS6LIB/)  


