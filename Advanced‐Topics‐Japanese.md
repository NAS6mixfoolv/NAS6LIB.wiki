# * 高度なトピック  
  
# 高度なトピックのためのデバッグ手法  
  
高度な数学および物理学のシミュレーションにおいて、複雑な係数や「マジックナンバー」を扱う場合、  
それらの正確な数値特性を理解することが不可欠です。非常に効果的なデバッグ手法としては、  
**極端な値（非常に大きい値、非常に小さい値、ゼロ、またはゼロに近い値など）を**  
**これらの係数に代入し、システムの動作を綿密に観察すること**が挙げられます。  
  
このアプローチにより、以下のことが可能になります。  
  
* **数値的不安定性の特定:**  
ストレス下でのシステムの反応を確認し、オーバーフロー、アンダーフロー、またはゼロ除算の問題の可能性を明らかにします。  
  
* **コンポーネント効果の分離:**  
各係数を限界まで押し上げることで、シミュレーション全体への具体的な寄与を理解します。  
  
* **理論的仮定の検証:**  
実際の数値的挙動が、係数の背後にある数学理論と一致しているかどうかを確認します。  
  
シミュレーションを意図的に数値限界まで押し上げることで、その堅牢性とコンポーネント間の複雑な相互作用  
についてより深い洞察が得られ、複雑なアルゴリズムを改良する上で非常に役立ちます。  
  
---
  
# プログラミングのヒント  
  
# * 非同期処理のための同期ソリューション  
[目次に戻る](Home‐Japanese#目次)  
  
シンプルな同期ソリューションとして、  
メインループを実行しながら制御をシステムに戻し、  
ループ内で対象のインスタンスの有効性をチェックします。  
有効でない場合はスキップして待機し、有効な場合はプロセスを実行します。  
  
実際の実装例  
  
```JabvaScript
// --- グローバル変数 ---
// アニメーションループを制御するためのタイマーマネージャー
var TMan = new N6LTimerMan();
// メインアニメーションタイマーのID
var TimerID = -1;
var intvl = 50;
// シーン操作用のX3DOMランタイムオブジェクト
var x3domRuntime;

// --- Document Ready 時の初期化 ---
// HTML ドキュメント全体が読み込まれ解析されたときに実行されます。
jQuery(document).ready(function(){
  //ToDo: 初期化コードを記述する
  
  TimerID = TMan.add(); // N6LTimerMan に新しいタイマーインスタンスを追加する
  GLoop(TimerID); // 最初の実行をスケジュールしてメインループを開始する
});

// --- メインループ ---
// X3D シーンを処理およびレンダリングするコアループ。
function GLoop(id){
  // x3domRuntime がまだ取得されていない場合は初期化する
  if(x3domRuntime == undefined) x3domRuntime = document.getElementById('x3dabs').runtime;
  else {
    //ToDo: x3domRuntime が利用可能になった後、プロセスを記述し、X3D シーンをレンダリングします。
  }

  // タイマーマネージャーを使用して、メインループを 'intvl' ミリ秒後に再実行するようにスケジュールします。
  // intvl 値を調整することで、アニメーションの滑らかさと CPU 負荷を制御できます。
  TMan.timer[id].setalerm(function() { GLoop(id); }, intvl);
}

```
---
  
# マネージクラスの模倣としてのクラステンプレート  
[目次に戻る](Home‐Japanese#目次)  
  
[Javascriptによるマネージドクラスの模倣 [Wiki 外のリンク]](https://nas6.net/prg3d023.htm#maneged)  
[マネージドクラステンプレート解説 [Wiki 外のリンク]](https://nas6.net/mymanagedclass.htm)  
  
<h1><a name = "maneged">Javascriptによるマネージドクラスの模倣</a></h1>
  
```JabvaScript  
  
/**
//################################################################################################################################
 * MyManagedClass　：　マネージドクラスの模倣クラスのクラステンプレート
 * MyManagedClass.property　にクラスのデータを一括管理させる
 * ディープ/シャローマージ対応
 * マージするときに配列をオブジェクトに自動変換します(キーの衝突/結合の複雑さの回避)
 * 配列にしたい場合はfunction toArrayIfIndexed(obj, force = false, sparseHandling = 'keep')を
 * 逐次利用してください
 * 注意：MyManagedClass.property　の要素にMyManagedClass自身を含めると循環参照の危険があり避けてください
 */

/**
 * MyManagedClassの結果はオブジェクトとして返されるが、配列型が必要な場合はtoArrayIfIndexedを使用。
 * 例: const items = toArrayIfIndexed(instance.property.profile.items, true);
 */
/**
 * MyManagedClassは配列をオブジェクトとして処理します。
 * 配列型が必要な場合、toArrayIfIndexedを使用して変換してください。
 * 例:
 * const instance = new MyManagedClass({ items: [{ id: 1 }, { id: 2 }] });
 * const itemsArray = toArrayIfIndexed(instance.property.items, true); // [{ id: 1 }, { id: 2 }]
// 配列プロパティの取得
const instance = new MyManagedClass({ profile: { items: [{ id: 1 }, { id: 2 }] } });
const items = toArrayIfIndexed(instance.property.profile.items, true);
items.forEach(item => console.log(item.id)); // 1, 2

// トップレベルが配列
const arrayInstance = new MyManagedClass([{ id: 1 }, { id: 2 }]);
const array = toArrayIfIndexed(arrayInstance.property, true);
console.log(array); // [{ id: 1 }, { id: 2 }] */
/**
 * 数字文字列のキーを持つオブジェクトを配列に整形する
 * @param {Object} obj - 変換対象のオブジェクト
 * @param {boolean} [force=false] - キーが数字文字列でない場合も強制的に配列に変換
 * @param {String} [sparseHandling = 'keep'] - 空白配列のコンパクト化の選択
 * @returns {Array|Object} 配列（変換可能な場合）または元のオブジェクト
 */
function toArrayIfIndexed(obj, force = false, sparseHandling = 'keep') {
  if (!obj || typeof obj !== 'object' || Array.isArray(obj)) return obj;
  const keys = Object.keys(obj);
  const isIndexed = keys.every((key, i) => String(i) === key);
  if (!isIndexed && !force && process.env.NODE_ENV !== 'production') {
    console.warn('Non-sequential keys detected; consider using force=true or sparseHandling="compact"');
  }
  const maxIndex = keys.length > 0 ? Math.max(...keys.map(Number)) + 1 : 0;
  const result = new Array(maxIndex);
  for (const key of keys) {
    result[Number(key)] = obj[key];
  }
  if (sparseHandling === 'compact') {
    return result.filter(x => x !== undefined);
  }
  return result;
}

// フォールバック用の簡易クローン関数
function fallbackClone(item, seen = new WeakSet()) {
  if (item === null || typeof item !== 'object') return item;
  if (seen.has(item)) {
    throw new Error('Circular reference detected in fallbackClone');
  }
  seen.add(item);
  if (typeof item.clone === 'function') {
    return item.clone();
  }
  if (Array.isArray(item)) return item.map(item => fallbackClone(item, seen));
  if (item instanceof Date) return new Date(item);
  if (item instanceof Map) return new Map(fallbackClone([...item], seen));
  if (item instanceof Set) return new Set(fallbackClone([...item], seen));
  if (item instanceof RegExp) return new RegExp(item);
  const cloned = {};
  for (const key in item) {
    cloned[key] = fallbackClone(item[key], seen);
  }
  return cloned;
}

// 安全なstructuredCloneラッパー
function safeStructuredClone(item) {
  try {
    return structuredClone(item);
  } catch (e) {
    return fallbackClone(item);
  }
}

function recursiveClone(item, seen = new WeakSet()) {
  // 循環参照のチェック
  if (item && typeof item === 'object' && seen.has(item)) {
    throw new Error('Circular reference detected');
  }
  if (item && typeof item === 'object') {
    seen.add(item);
  }

  // 1. clone() メソッドを持つ場合
  if (item && typeof item.clone === 'function') {
    return item.clone();
  }

  // 2. 配列の場合
  if (Array.isArray(item)) {
    return item.map(element => recursiveClone(element, seen));
  }

  // 3. プレーンなオブジェクトの場合
  if (item && typeof item === 'object' && item.constructor === Object) {
    const clonedObject = {};
    for (const key in item) {
      clonedObject[key] = recursiveClone(item[key], seen);
    }
    return clonedObject;
  }

  // 4. その他（プリミティブ値など）
  return safeStructuredClone(item);
}

function simpleDeepMerge(target, source, seen = new WeakSet(), deep = true) {
    if (!deep) {
        return Object.assign({}, target, source);
    }    
    // ターゲットが有効なオブジェクトであることを確認
    // ターゲットがオブジェクトでなければ、ソースをディープコピーして返す（上書き）
    if (target === null || typeof target !== 'object') {
        // ターゲットが無効な場合、処理を継続する意味がないので、ソースをそのまま返すか、safeStructuredCloneを使う
        return safeStructuredClone(source); 
    }
    
    // ソースが有効なオブジェクトであることを確認
    if (source === null || typeof source !== 'object') {
        return target; // マージするものがないため、ターゲットをそのまま返す
    }
    
    // 1. 循環参照チェックと登録
    // この層での処理が確定したら登録
    if (seen.has(target) || seen.has(source)) {
        throw new Error('Circular reference detected');
    }
    seen.add(target);
    seen.add(source);

    // 配列をオブジェクトに変換するヘルパー関数
    const arrayToObject = arr => ({ ...arr });


    if (Array.isArray(target) && process.env.NODE_ENV !== 'production') {
      console.warn('Target array converted to object in simpleDeepMerge. Use toArrayIfIndexed to convert back.');
    }


    // 配列処理の統一: 配列はすべてインデックス付きのプレーンなオブジェクトとして扱う
    if (Array.isArray(target)) {
        // targetはマージのターゲットであり、型を維持するため、新しいオブジェクトに変換
        // 既存の target の内容を維持しつつ、オブジェクトとしてマージするために、新しいオブジェクトを作る
        target = Object.assign({}, target); 
    }
    if (Array.isArray(source)) {
        source = arrayToObject(source);
    }
    
    // 2. マージロジック
    for (const key in source) {
        const sourceValue = source[key];
        const targetValue = target[key];

        // ターゲットの値がオブジェクトで、ソースの値もオブジェクトの場合にのみ再帰する
        if (sourceValue && typeof sourceValue === 'object' && sourceValue.constructor === Object) {
            
            // ターゲットの値がオブジェクトでなければ、新しい空のオブジェクトで初期化
            if (!targetValue || typeof targetValue !== 'object' || Array.isArray(targetValue)) {
                 target[key] = {}; 
            }
            // 配列をオブジェクトとして扱うため、ここでは Array.isArray(targetValue) のチェックは削除しても良いが、
            // ターゲットが配列として存在していた場合は既に Object.assign({}, target) でオブジェクトになっているはず
            
            simpleDeepMerge(target[key], sourceValue, seen); // 再帰

        } else if (typeof sourceValue?.clone === 'function') {
            // カスタムクラスは clone() で上書き
            target[key] = sourceValue.clone();
            
        } else {
            // プリミティブ、その他のオブジェクトは safeStructuredClone でディープコピーして上書き
            target[key] = safeStructuredClone(sourceValue);
        }
    }
    
    return target;
}

const MyManagedClassDefaultProperty = Object.freeze({
  variablename: "MyManagedClassDefaultProperty",
  profile: Object.freeze({ name: "Default Name", age: 25 }),
  settings: Object.freeze({ theme: "light", notifications: true })
});

class MyManagedClass {
  constructor(p) {
    const target = recursiveClone(MyManagedClassDefaultProperty);
    this.property = simpleDeepMerge(target, p);
  }
  clone() {
    return new MyManagedClass(this.property);
  }
  merge(p, deep = true) {
    // 1. コピー先のベースとなるプロパティを決定する
    let baseProperty;
    if (deep) {
      // ディープコピーしてからマージするために、まず自身のpropertyをディープコピーする
      baseProperty = recursiveClone(this.property);
    
      // 2. 新しいプロパティオブジェクト (baseProperty) に新しいデータ (p) をディープマージする
      //    （simpleDeepMergeがターゲットをインプレイスで更新すると仮定）
      simpleDeepMerge(baseProperty, p); 
    } else {
      // シャローマージ: Object.assignでthis.propertyのシャローコピーにpのプロパティを上書き
      baseProperty = Object.assign({}, this.property, p);
    }
    // 3. 不変性を維持するため、新しいプロパティを持つ新しいインスタンスを返す
    return new MyManagedClass(baseProperty);
  }
  isThisType(rh){
    return rh instanceof MyManagedClass; 
  }
  toString(){
    try {
      // JSON.stringify(データ, リプレイサー, スペース数)
      // スペース数に「2」を指定することで、JSONは2スペースでインデントされます。
      const jsonString = JSON.stringify(this.property, null, 2); 
        
      // JSON文字列の各行の先頭に、カスタムヘッダーに合わせたインデント（ここでは2スペース）を追加
      // 最初の中括弧{は除く
      const indentedJson = jsonString.split('\n')
                                     .map((line, index) => (index > 0 ? '  ' : '') + line)
                                     .join('\n');
        
      // ヘッダーと整形されたJSONを結合
      if(this.property.variablename) return `MyManagedClass Instance (${this.property.variablename}) {\n  "property": ${indentedJson}\n}`;
      else return `MyManagedClass Instance {\n  "property": ${indentedJson}\n}`;
    } catch (e) {
      // 循環参照などが含まれる場合の処理
      return `MyManagedClass Instance [Serialization Error: ${e.message}]`;
    }
  }

  //ここにそのほかのメソッドを記述

}

const taroData = {
  variablename: "taroData",
  profile: { name: "Taro", nation: "Japan", items: {0: "ball", 1: "glove"} },
  settings: { theme: "red" }
};

const jiroData = {
  variablename: "jiroData",
  profile: { name: "Jiro", nation: "Japan" },
  settings: { theme: "dark" }
};

const zakoData = {
  variablename: "zakoData",
  profile: { name: "Zako", nation: "Japan" },
  settings: { theme: "blue" }
};

function enter5(){

  const data = new MyManagedClass(taroData);

  const elm = document.getElementById('TDATA');
  elm.value = data.toString();
  console.log(data.toString());
/*
MyManagedClass Instance (taroData) {
  "property": {
    "variablename": "taroData",
    "profile": {
      "name": "Taro",
      "age": 25,
      "nation": "Japan",
      "items": {
        "0": "ball",
        "1": "glove"
      }
    },
    "settings": {
      "theme": "red",
      "notifications": true
    }
  }
}
*/

  const MyManagedClassMap = {
    leader: new MyManagedClass(taroData),
    member: {
      subleader: new MyManagedClass(jiroData),
      bench: new MyManagedClass(zakoData)
    }
  };

  const clonedMM = recursiveClone(MyManagedClassMap);
  const tmpM = MyManagedClassMap.leader.clone();
  MyManagedClassMap.leader = MyManagedClassMap.member.bench.clone();
  MyManagedClassMap.member.bench = tmpM.clone();

  console.log(MyManagedClassMap);
/*
  const MyManagedClassMap = {
    leader: new MyManagedClass(zakoData),
    member: {
      subleader: new MyManagedClass(jiroData),
      bench: new MyManagedClass(taroData)
    }
  };
*/
  console.log(clonedMM);
/*
  const clonedPM = {
    leader: new MyManagedClass(taroData),
    member: {
      subleader: new MyManagedClass(jiroData),
      bench: new MyManagedClass(zakoData)
    }
  };
*/

}

```
<br>
<h1>【自己管理型オブジェクト設計】</h1>
本モデルは、JavaScriptで型安全なディープコピーと<br>
不変性の制御を実現するデザインパターンです。<br>
<br>
##1. マネージドクラスとしての役割 (MyManagedClass)<br>
<br>
MyManagedClass は、自身のデータ（状態）をデフォルト値に<br>
基づいて一元管理する「マネージドクラス」として機能します。<br>
<br>
・カプセル化と初期化: コンストラクタ内で カスタム関数 の simpleDeepMerge() を利用し<br>
　デフォルト値と入力データを確実にディープ/シャローマージして this.property を初期化します。<br>
　これにより、外部からの不正な変更や参照共有（シャローコピー）を防ぎ<br>
　オブジェクトの健全性を保ちます。<br>
<br>
・状態の更新: merge() メソッドもディープ/シャローマージを実行するため、既存のインスタンスの状態を安全かつ確実に更新できます。<br>
<br>
##2. 型を維持するディープコピー戦略 (.clone() メソッド)<br>
<br>
外部からコピーが要求された際、クラス自身が clone() メソッドを通じてコピー方法を制御します。<br>
<br>
・型安全性の保証: clone() は必ず new MyManagedClass(...) を実行することで<br>
　コピー後のオブジェクトが元のクラスの型情報（プロトタイプ）と<br>
　すべてのメソッドを保持することを保証します。<br>
<br>
・ディープコピーの委譲: 外部の汎用ユーティリティに頼るのではなく、自身が内部データ (this.property)<br>
　を使って新しいインスタンスを作成するため、データ構造が複雑化しても高い保守性を維持できます。<br>
<br>
##3. 汎用的な構造走査ユーティリティ (recursiveClone)<br>
<br>
recursiveClone 関数は、クラスに依存しないユニバーサルな処理層を提供します。<br>
<br>
・処理の優先順位: 処理の最上位で clone() メソッドの有無を確認することで<br>
　カスタムオブジェクトのディープコピーロジック（クラス自身によるディープコピー）を最優先します。<br>
<br>
・汎用性と再帰性: 配列やプレーンオブジェクト（連想配列）のネスト構造を再帰的に走査し<br>
　すべての要素を処理します。最下層のプリミティブ値は structuredClone で確実にコピーされます。<br>
<br>
結論: この関数は、MyManagedClass のインスタンスや、ネストされた配列<br>
他のプレーンオブジェクトが混在する複雑なデータ構造全体を<br>
型情報を保持しつつ安全にディープコピーするための抽象的なエントリーポイントとして機能します。<br>
<br>
##4. データ構造の制御された正規化 (toArrayIfIndexed 関数)<br>
<br>
・利用戦略の原則：予測可能性の最大化<br>
recursiveCloneは、内部で利用されるsimpleDeepMergeの仕様により<br>
ArrayがObjectへ自動変換されたデータ構造を受け取ります。しかし、toArrayIfIndexedを自動実行しないことで<br>
ディープコピー処理における意図しない再変換（ObjectからArrayへの再成形）を排除します。<br>
これにより、設計全体の予測可能性と副作用の抑制を最大化します。<br>
<br>
・責務と機能の分離<br>
recursiveCloneの責務: simpleDeepMergeによる変換後の現在のデータ構造（Object）<br>
を忠実に複製・保持するという核となる責務に専念します。<br>
<br>
toArrayIfIndexedの責務: ユーザーがデータを配列として利用したいと明示的に決定した際にのみ<br>
forceやsparseHandlingオプションに基づいて、複製されたObjectを配列へ再成形（正規化）するという二次的な処理を担います。<br>
<br>
結論: このモデルは、simpleDeepMergeによる初期変換後の構造（Object）を厳密にコピーしつつ<br>
ユーザー制御下のtoArrayIfIndexedによってのみ配列への再成形を許可することで、データの不変性と<br>
構造変更のタイミングと結果の透明性を両立させます。<br>
<br>
<br>
最終的な結論<br>
このモデルは、「オブジェクト自身にコピーの責任を負わせる (.clone())」というデザインパターンを実装しており<br>
Undo/Redo機能や履歴管理など、データの不変性が不可欠なアプリケーション開発において、非常に堅牢で拡張性の高い基盤となります。<br>
<br>
<br>
<h1>注意：MyManagedClass.property内にMyManagedClass自身を含ませると</h1>
<h1>　　：循環参照になるので避けてください</h1>
  
  
---
  
# クラス設計は、マネージクラスにおける二項演算子の考え方に基づいています。  
[目次に戻る](Home‐Japanese#目次)  
  
```JavaScript
ret = lh.MyMethod(rh);
```
マネージクラス設計では、二項演算子の概念に基づいたアプローチを採用することで、強力で直感的なフレームワークが実現します。  
これには、**左辺オペランド (lh)** と **右辺オペランド (rh)** を明確に定義することが含まれます。  
**左辺オペランド** は、メンバー関数の主要なアクター、つまり「主要部分」とみなされ、  
通常は this (または状況によっては me) で表されます。**右辺オペランド** は、左辺オペランドに作用する、  
または左辺オペランドによって処理されるエンティティとして定義されます。  
  
この構造は非常に便利です。左辺オペランドは、メソッドを呼び出すオブジェクトであるだけでなく、  
そのメソッドの操作の **初期コンテキストまたは設定** としても機能するからです。  
  
JavaScript は、従来のメソッドのオーバーロード (関数の動作が引数の型に基づいて自動的に異なる) をサポートしていませんが、  
次の例に示すように、typename などのプロパティを使用して型を識別することで、ポリモーフィックな動作をエレガントに実装できます。  
  
```JavaScript

class TypeA {
  constructor(...) {
    this.typename = "TypeA";
    // ... コンストラクタロジック ...
  }

  MyAdd(rh) {
    var ret; // ここで ret を宣言

    if (rh && rh.typename === "TypeA") {
      ret = new TypeA(this); // 新しいオブジェクトの初期化の一部として 'this' (lh) を使用する
      // rh が TypeA の場合の処理??
      return ret;
    } else if (rh && rh.typename === "TypeB") {
      ret = new TypeA(this); // 新しいオブジェクトの初期化の一部として 'this' (lh) を使用する
      // rh が TypeB の場合の処理??
      return ret;
    }
    // 他の型を処理するか、サポートされていない型の場合はエラーをスローする
    // 例: throw new Error("Unsupported operand type");
    return ret; // または、デフォルト/エラーの場合の処理??
  }
}

// ユーザーの使用例
var lh = new TypeA(...);
var rh = new TypeA(...); // または new TypeB(...)
var ret = lh.MyAdd(rh);
```
  
このアプローチにより、rh のクラスに基づいて MyAdd の動作を自動的に分岐させることができ、  
シンプルで明確なコード構造を維持できます。  
  
**実用的な応用例**  
N6LVector (ベクトル) クラスと N6LMatrix (行列) クラスを使用した以下の例を考えてみましょう。  
  
```JavaScript
var v1 = new N6LVector([1,2,3,4],true); // ベクトルインスタンス
var v2 = new N6LVector([1,5,6,7],true); // 別のベクトルインスタンス
var m1 = new N6LMatrix(4).UnitMat(); // 行列インスタンス (例: 4x4 単位行列)
var m2 = new N6LMatrix([[1,0,0,0],[0,0,0,1],[0,0,1,0],[0,-1,0,0]]); // 別の行列インスタンス

var ret1 = v1.Mul(v2);
var ret2 = v1.Mul(m1);
var ret3 = m1.Mul(m2);
var ret4 = m1.Mul(v1);
```
上記の例では、左辺と右辺のオペランドの明確な定義によって演算が決定されます。  
  
ret1 = v1.Mul(v2); は **2 つのベクトルの乗算** を意味します  
(実装によっては、内積、外積など)。  
ret2 = v1.Mul(m1); は **ベクトルと行列の右側からの乗算** を意味します  
(ベクトルと行列の乗算)。  
ret3 = m1.Mul(m2); は **2 つの行列の乗算** を意味します  
(行列とベクトルの乗算)。  
ret4 = m1.Mul(v1); は **行列とベクトルの右側からの乗算** を意味します  
(行列とベクトルの乗算)。  
これは、クラス設計において二項演算子の概念を遵守することで、  
特に物理シミュレーションのように様々な数学演算が頻繁に行われるコンテキストにおいて、  
非常に直感的で読みやすいコードが実現できることを示しています。  
  
---
  
# * 最適化のヒント  
[目次に戻る](Home‐Japanese#目次)  
  
# 回転を高速化するにはクォータニオンを使用する  
  
より高速で最適化されたコードを実現したい場合は、回転変換に行列ではなくクォータニオンを使用してください。  
  
行列の回転変換はロドリゲスの回転公式を用いて実装されています。また、sinとcosを導出するために  
必要な2つの三角関数呼び出しにおけるマクローリン展開は、クォータニオンを使用した回転よりも重い処理であるため、  
行列を使用した回転を避け、代わりにクォータニオンを使用する方が効率的です。  
  
```JavaScript

//最適化前
var m0 = new N6LMatrix(4).UnitMat();
var az = new N6LVector(4, true).UnitVec(3);//グローバルZ軸
var ay = new N6LVector(4, true).UnitVec(2);//グローバルY軸
var ax = new N6LVector(4, true).UnitVec(1);//グローバルX軸
var mWK = m0.RotAxis(az, 10 * Math.PI / 180.0);//Z軸を中心に10度回転
mWK = mWK.RotAxis(ay, 20 * Math.PI / 180.0);//Y軸を中心に20度回転
var ansM0 = mWK.RotAxis(ax, 30 * Math.PI / 180.0);//X軸を中心に30度回転
console.log(ansM0.x);
var ansV0 = ansM0.Vector()//回転ベクトル;
console.log(ansV0.x);
// この回転に対応するXYZオイラー角は、それぞれ30度、20度、10度です。
var fr = 1000; // オイラー角を特定の小数点以下の桁に丸める係数
// 行列 ansM0 からオイラー角（XYZ 順序：1=X、2=Y、3=Z）を抽出します。
var ea = ansM0.EulerAngle(1,2,3);
// オイラー角をカンマ区切りの文字列としてフォーマットし、度数に変換して丸めます。
var str = String(Math.floor(ea.x[1]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[2]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea.x[3]*(180.0/Math.PI)*fr)/fr);
console.log(str);

//最適化後
var m1 = new N6LMatrix(4).UnitMat();
var q0 = new N6LQuaternion().UnitQuat();//回転クォータニオン
var az1 = new N6LVector(4, true).UnitVec(3);//グローバルZ軸
var ay1 = new N6LVector(4, true).UnitVec(2);//グローバルY軸
var ax1 = new N6LVector(4, true).UnitVec(1);//グローバルX軸
var qWK = q0.RotAxisQuat(az1, 10 * Math.PI / 180.0);//Z軸を中心に10度回転
qWK = qWK.RotAxisQuat(ay1, 20 * Math.PI / 180.0);//Y軸を中心に20度回転
qWK = qWK.RotAxisQuat(ax1, 30 * Math.PI / 180.0);//x軸を中心に30度回転
var ansM1 = m1.Mul(qWK.Matrix());//回転を適用
console.log(ansM1.x);
var ansV1 = ansM1.Vector()//回転ベクトル
console.log(ansV1.x);
//この回転に対応するXYZオイラー角は、それぞれ30度、20度、10度です。
//行列ansM1からオイラー角（XYZ順序：1=X、2=Y、3=Z）を抽出します。
var ea1 = ansM1.EulerAngle(1,2,3);
//オイラー角をカンマ区切りの文字列としてフォーマットし、度数に変換して丸めます。
var str1 = String(Math.floor(ea1.x[1]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea1.x[2]*(180.0/Math.PI)*fr)/fr)+','+String(Math.floor(ea1.x[3]*(180.0/Math.PI)*fr)/fr);
console.log(str1);

// 等価性チェック // 結果: "成功！"
if(ansV0.EpsEqual(ansV1, 1e-6)) console.log("成功！");
else console.log("エラー！");

```

---
  
# * 数値安定性、Quaternion、および丸め誤差のデバッグ  
  
---
  
# クォータニオンの正規化とデバッグの落とし穴（SLERPの前提条件）  
[目次に戻る](Home‐Japanese#目次)  
  
クォータニオンのデバッグは難しい場合があります。一見些細な逸脱が重大な問題につながる可能性があるからです。  
以前のバージョンの実装(VB+C#+XNA)では、正規化関連のバグのほとんどは既に修正されていました。  
しかし、JavaScriptへの移植中に、特に加算演算において正規化を削除すると、計算が概念的に理解しやすくなることがわかりました。  
しかし、残念ながら、これにより**クォータニオンの正規化に関連する潜在的なバグ**が発生しました。  
  
クォータニオン補間LERP（線形補間）やSLERP（球面線形補間）などの補間手法は、効率的な計算のために**ベクトル成分の内積**に大きく依存しています。  
N6LQuaternion.Slerp2()メソッドでは、SLERPを  
ベクトル加算（または減算、アルゴリズムによって異なります）を利用して解くのが一般的なアプローチです。  
  
**ここで重大な問題が発生します。これらの加算（または同様の）演算に関係するクォータニオンが**  
**適切に正規化されていない場合、補間において致命的なエラーが発生します。**  
正規化されていないクォータニオンは、基本的な加算演算ではより直感的に思えるかもしれませんが、  
SLERPのように正確な正規化が最も重要となるコンテキストで使用すると、重大なリスクを伴います。  
したがって、**正規化されていないクォータニオンによる加算は概念的には単純に見えますが**  
**回転ベースの計算では危険です。** 回転や補間などの演算においてクォータニオンの大きさが重要な場合は、  
必ずクォータニオンが正規化されていることを確認してください。  
  
---
  
# 対数クォータニオンの正規化とデバッグの落とし穴（リー代数空間）  
  
・　対数クォータニオン (ln(q)) の場合  
対数クォータニオンは、回転 q が属するリー群（回転群 SO(3)）から  
そのリー代数（回転の瞬間の速度空間）への写像（マッピング）です。  
  
リー代数の空間は、回転の軸と角度の情報（ベクトル成分）のみで構成され、回転軸の大きさは角度に対応します。  
  
ln(q)=[0, (θ/2)v] （v は回転軸、θ は角度）  
  
この空間では、クォータニオンの大きさが 1 であること（単位クォータニオンであること）は関係ありません。  
むしろ、このベクトル（対数クォータニオン）の大きさ（ノルム）が回転角度の情報を含んでいます。  
  
したがって、対数クォータニオンを正規化してしまうと、重要な回転角度の情報（θ/2）が失われ、  
結果的に補間が破綻してしまいます。  
  
---
  
# 浮動小数点丸め誤差への効果的な解決策（イプシロン・スナップ）  
[目次に戻る](Home‐Japanese#目次)  
  
浮動小数点演算では避けられない**丸め誤差**が発生します。この誤差は気づかないうちに蓄積され、  
重大なバグにつながる可能性があります。特にクォータニオンや行列を扱うような複雑な計算では顕著です。  
これらの誤差に対処し、数学的な精度を確保するための非常に効果的な手法は、**値が許容誤差範囲内にある場合、  
明示的に理論上の理想値に強制的に設定すること**です。  
  
次のコードスニペットを検討してください。  
  
```JavaScript

if ((NUM - eps < P) && (P < NUM + eps)) {
  P = NUM;
}

```
  
ここで、NUMは理論的に正しい値、Pは計算値、eps（イプシロン）は小さな許容値（例：1e-6）を表します。  
このコードは、PがNUMの周囲の小さな範囲内にあるかどうかを確認します。範囲内にある場合、**Pは直接NUMにスナップされます。**  
この一見単純な操作は、丸め誤差に対して非常に強力です。 Math.acos() などの関数では、引数が -1.0 から 1.0 の範囲に  
厳密に収まる必要があるため、小さな差異が伝播して NaN (Not-a-Number) などの問題が発生するのを防ぎます。  
内積などの理論上は 1.0 になるはずの値が、極小値に近い場合は 1.0 に固定されるようにすることで、  
数値計算の堅牢性を大幅に向上させ、微妙ながらも重大なバグの発生を防ぎます。  

この手法は、理論上その値になることが保証されている場合に限って使用します。  
計算値が許容範囲を大きく逸脱している場合は、丸め誤差ではなくロジックエラーの可能性が高いため、  
スナップせずに原因を調査すべきです。    
この処理の目的は丸め誤差を除去することで、境界値判定の誤差や逆三角関数で発生する不要な NaN を防ぎます。
  
注意

イプシロン・スナップは浮動小数点丸め誤差を補正するための手法です。  
理論値から大きく外れた値まで補正してしまうと、ロジックエラーを隠してしまう恐れがあります。  
そのため、許容誤差を超えて範囲外へ逸脱した値は補正せず、例外処理やエラーとして扱うことを推奨します。  
  
---
  
# * カスタマイズ  
  
---
  
# * 入力処理 (キーボード)  
# N6LKeyBoard: 高度なキーボード入力管理  
[目次に戻る](Home‐Japanese#目次)  
  
N6LKeyBoard クラスは、JavaScript でキーボード入力を管理するための高度な機能を提供します。  
これは、基本的なイベント処理にとどまりません。複雑な入力パターンとユーザーカスタマイズをサポートするように設計されており、  
特にゲームや複雑なアプリケーションで役立ちます。  
  
**N6LKeyBoardのコアコンセプト**  
N6LKeyBoardは、3つの主要なコンセプトに基づいてキーボード入力を処理します。  
  
**1. 実ID:**  
これは、物理キーボードのキーに割り当てられた実際の識別子で、多くの場合、  
米国標準キーボードレイアウトのVK_定数（仮想キーコード）で表されます。  
例としては、「VK_N1」（テンキーの1）や「VK_A」（Aキー）などがあります。  
これらは、システムが認識する最も基本的なキーIDです。  
  
**2. エイリアスID:**  
1つの実ID、あるいは別のエイリアスIDに、複数の「エイリアス」  
または「別名」を割り当てることができます。  
例えば、VK_RETURN（Enterキー）には、VK_ENTERというエイリアスを設定できます。  
スペースキー (VK_SPACE) と「W」キー (VK_W) の両方で「JUMP」アクションをトリガーしたい場合は、  
両方の Real ID に「JUMP」エイリアスを作成します。  
これにより、プログラムは特定の物理キーを抽象化し、「JUMP」エイリアスが  
アクティブかどうかを簡単に確認できるようになります。  
  
**3. Unity エイリアス ID:**  
この概念により、複数の Real ID またはエイリアス ID を 1 つの論理エンティティにグループ化できます。  
  
例えば、VK_LSHIFT (左シフト) と VK_RSHIFT (右シフト) はそれぞれ異なる Real ID です。  
もしこれらがそれぞれ VK_SHIFT という汎用エイリアスを持っている場合、これらを「MODIFIER_SHIFT」という Unity エイリアスに統合できます。  
これにより、「Shift キー (左または右) が押されているか？」といったチェックが簡素化されます。  
Unity エイリアスは、コマンドに関連付けられたすべてのキーがいつ放されたかを判断するためにも重要であり、  
複合アクションに対する堅牢な入力処理を保証します。  
  
**N6LKeyBoard 機能の概要**  
N6LKeyBoard は、これらの概念を操作し、キーボードの状態を効率的に取得するための一連のメソッドを提供します。  
  
* **初期化とコールバック:**  
  
* **N6LKeyBoard コンストラクタ (initKeyBoard 関数経由):**  
キーボードマネージャーを初期化します。例 <body onload="initKeyBoard(tman, function() { func(); });"> に示されているように、  
タイマーマネージャー (tman) とカスタムキーボードチェックメソッド (func) を結び付けます。  
この関数は、キーの状態を監視するためにタイマーによって定期的に呼び出されます。  
* **N6LKeyBoard.setfunc(func):**  
キーボード状態チェックメソッドに初期化後。  
* パラメータ: func: method  
* **N6LKeyBoard.setenable(b):**  
このメソッドは、キーボード入力の監視とブラウザのテキストボックス入力などの競合を回避するために導入されました。  
キーボード入力処理を有効または無効にします。  
* パラメータ: b: enable (bool)  
  
* **ID 変換と情報取得:**  
  
* **N6LKeyBoard.indexof(str):**  
指定された **Real ID 文字列** の内部数値インデックス (整数) を取得します。  
  
このインデックスは、KeyB.keystate 配列/オブジェクト内のキーの状態にアクセスするために使用されます。  
* パラメータ: str: 文字列 (Real ID)  
* 戻り値: Real ID のインデックス (整数)  
* **N6LKeyBoard.ToAlias(str, ret):**  
**Real ID 文字列** を、それに関連付けられた **Alias ID** に変換します。  
ret 配列にはエイリアス ID のリストが格納され、このメソッドは「最も深い」エイリアス ID 文字列（おそらく最も具体的なもの）を返します。  
* パラメータ: str: 文字列 (実 ID)、ret: 配列 (エイリアス ID のリスト)  
* 戻り値: 最も深いエイリアス ID (文字列)  
* **N6LKeyBoard.ToReal(str):**  
**エイリアス ID 文字列** を対応する **実 ID 文字列** (物理キー識別子) に変換します。  
* パラメータ: str: 文字列 (エイリアス ID)  
* 戻り値: 実 ID (文字列)  
  
* **エイリアスと Unity エイリアスの管理:**  
  
* **N6LKeyBoard.addAlias(ary):**  
新しいエイリアスマッピングを追加します。 ary は [srcID, destID] という形式の配列である必要があります。  
ここで、srcID は既存の実 ID/エイリアス ID、destID はそれにリンクする新しいエイリアス ID です。  
* パラメータ: ary: 配列 ([srcID, destID])  
* **N6LKeyBoard.delAlias(str):**  
指定された **実 ID またはエイリアス ID** に関連付けられているエイリアス定義を削除します。  
* パラメータ: str: 文字列 (実 ID またはエイリアス ID)  
* **N6LKeyBoard.addUnityAlias(ary):**  
複数の ID (実 ID、エイリアス ID など) を単一の Unity エイリアス ID にリンクします。  
ary は [unityAliasID, tiedID1, tiedID2, ...] という形式の配列である必要があります。  
ここで、unityAliasID は統合名、tiedIDx はその下にグループ化される ID です。  
* パラメータ: ary: Array ([unityAliasID, tieD, ...])  
* **N6LKeyBoard.delUnityAlias(str):**  
指定された **Unity エイリアス ID** の定義を削除します。  
* パラメータ: str: 文字列 (エイリアス ID)  
  
* **状態の取得:**  
  
* **KeyB.keystate:**  
すべてのキーの現在の押下状態を保持するプロパティ (通常は内部数値 ID でインデックス付けされた配列)。  
特定のキー (テンキーの 1 など) が押されているかどうかを確認するには、if(KeyB.keystate[KeyB.indexof(KeyB.ToReal("VK_N1"))]) とします。  
* **N6LKeyBoard.UnityAlias(str):**  
指定された **エイリアス ID 文字列** が属する **Unity エイリアス ID 文字列** を取得します。  
* パラメータ: str: 文字列 (エイリアスID)  
* 戻り値: Unity エイリアス ID (文字列)  
* **N6LKeyBoard.isPressUnityAlias(str):**  
特定の **Unity エイリアス ID** が現在アクティブかどうか (つまり、その Unity エイリアスに関連付けられたキーが押されているかどうか)  
を示すブール値を返します。  
  
これにより、単一の論理名を使用して複雑なキーの組み合わせやバリエーションを確認できます。  
* パラメータ: str: 文字列 (エイリアスID)  
* 戻り値: Unity エイリアス ID の押下情報 (ブール値)  
  
---
  
**キーコード / 実 ID 表 (米国標準キーボード)**  
この表は、N6LKeyBoard が米国標準キーボードレイアウトで使用する「実 ID」(キーコード) をリストしたものです。  
  
0xYX はキー ID の 16 進数値を示します。  
  
| 0xYX | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| :-------- | :-------- | :-------- | :-------- | :-------- | :-------- | :-------- | :-------- | :-------- |
| 0xYX | 8 | 9 | A | B | C | D | E | F |
| 0x0X | VK_$00 | VK_LBUTTON | VK_RBUTTON | VK_CANCEL : Break | VK_MBUTTON | VK_XBUTTON1 | VK_XBUTTON2 | VK_$07 |
| 0x0X | VK_BACK : BackSpace | VK_TAB : Tab | VK_$0A | VK_$0B | VK_CLEAR | VK_RETURN : Enter | VK_$0E | VK_$0F |
| 0x1X | VK_SHIFT : Shift | VK_CONTROL : Ctrl | VK_MENU : Alt | VK_PAUSE | VK_CAPITAL | VK_KANA | VK_$16 | VK_JUNJA |
| 0x1X | VK_FINAL | VK_KANJI | VK_$1A | VK_ESCAPE : Esc | VK_CONVERT : 変換 | VK_NONCONVERT : 無変換 | VK_ACCEPT | VK_MODCHANGE |
| 0x2X | VK_SPACE : Space | VK_PRIOR : PgUp | VK_NEXT : PgDn | VK_END : End | VK_HOME : Home | VK_LEFT : ← | VK_UP : ↑ | VK_RIGHT : → |
| 0x2X | VK_DOWN : ↓ | VK_SELECT | VK_PRINT | VK_EXECUTE | VK_SNAPSHOT : Print Screen | VK_INSERT : Ins | VK_DELETE : Del | VK_HELP |
| 0x3X | VK_0 | VK_1 | VK_2 | VK_3 | VK_4 | VK_5 | VK_6 | VK_7 |
| 0x3X | VK_8 | VK_9 | VK_$3A | VK_$3B | VK_$3C | VK_$3D | VK_$3E | VK_$3F |
| 0x4X | VK_$40 | VK_A | VK_B | VK_C | VK_D | VK_E | VK_F | VK_G |
| 0x4X | VK_H | VK_I | VK_J | VK_K | VK_L | VK_M | VK_N | VK_O |
| 0x5X | VK_P | VK_Q | VK_R | VK_S | VK_T | VK_U | VK_V | VK_W |
| 0x5X | VK_X | VK_Y | VK_Z | VK_LWIN | VK_RWIN | VK_APPS | VK_$5E | VK_SLEEP |
| 0x6X | VK_NUMPAD0 | VK_NUMPAD1 | VK_NUMPAD2 | VK_NUMPAD3 | VK_NUMPAD4 | VK_NUMPAD5 | VK_NUMPAD6 | VK_NUMPAD7 |
| 0x6X | VK_NUMPAD8 | VK_NUMPAD9 | VK_MULTIPLY : numpad * | VK_ADD : numpad + | VK_SEPARATOR : numpad enter | VK_SUBTRACT : numpad - | VK_DECIMAL : numpad . | VK_DIVIDE : numpad / |
| 0x7X | VK_F1 | VK_F2 | VK_F3 | VK_F4 | VK_F5 | VK_F6 | VK_F7 | VK_F8 |
| 0x7X | VK_F9 | VK_F10 | VK_F11 | VK_F12 | VK_F13 | VK_F14 | VK_F15 | VK_F16 |
| 0x8X | VK_F17 | VK_F18 | VK_F19 | VK_F20 | VK_F21 | VK_F22 | VK_F23 | VK_F24 |
| 0x8X | VK_$88 | VK_$89 | VK_$8A | VK_$8B | VK_$8C | VK_$8D | VK_$8E | VK_$8F |
| 0x9X | VK_NUMLOCK : Num Lock | VK_SCROLL : Scroll Lock | VK_$92 | VK_$93 | VK_$94 | VK_$95 | VK_$96 | VK_$97 |
| 0x9X | VK_$98 | VK_$99 | VK_$9A | VK_$9B | VK_$9C | VK_$9D | VK_$9E | VK_$9F |
| 0xAX | VK_LSHIFT | VK_RSHIFT | VK_LCONTROL | VK_RCONTROL | VK_LMENU | VK_RMENU | VK_BROWSER_BACK | VK_BROWSER_FORWARD |
| 0xAX | VK_BROWSER_REFRESH | VK_BROWSER_STOP | VK_BROWSER_SERCH | VK_BROWSER_FAVORITES | VK_BROWSER_HOME | VK_VOLUME_MUTE | VK_VOLUME_DOWN | VK_VOLUME_UP |
| 0xBX | VK_MEDIA_NEXT_TRACK | VK_MEDIA_PREV_TRACK | VK_MEDIA_STOP | VK_MEDIA_PLAY_PAUSE | VK_LAUNCH_MAIL | VK_LAUNCH_MEDIA_SELECT | VK_LAUNCH_APP1 | VK_LAUNCH_APP2 |
| 0xBX | VK_$B8 | VK_$B9 | VK_OEM_1 : [;: ] | VK_OEM_PLUS : [+] | VK_OEM_COMMA : [,] | VK_OEM_MINUS : [-] | VK_OEM_PERIOD : [.] | VK_OEM_2 : [/?] |
| 0xCX | VK_OEM_3 : [`~ ] | VK_$C1 | VK_$C2 | VK_$C3 | VK_$C4 | VK_$C5 | VK_$C6 | VK_$C7 |
| 0xCX | VK_$C8 | VK_$C9 | VK_$CA | VK_$CB | VK_$CC | VK_$CD | VK_$CE | VK_$CF |
| 0xDX | VK_$D0 | VK_$D1 | VK_$D2 | VK_$D3 | VK_$D4 | VK_$D5 | VK_$D6 | VK_$D7 |
| 0xDX | VK_$D8 | VK_$D9 | VK_$DA | VK_OEM_4 : [{] | VK_OEM_5 : [｜] | VK_OEM_6 : [}] | VK_OEM_7 : ['] | VK_OEM_8 |
| 0xEX | VK_$E0 | VK_OEM_AX | VK_OEM_102 : [_] | VK_ICO_HELP | VK_ICO_00 | VK_PROCESSKEY | VK_ICO_CLEAR | VK_PACKET |
| 0xEX | VK_$E8 | VK_OEM_RESET | VK_OEM_JUMP | VK_OEM_PA1 | VK_OEM_PA2 | VK_OEM_PA3 | VK_OEM_WSCTRL | VK_OEM_CUSEL |
| 0xFX | VK_OEM_ATTN | VK_OEM_FINISH | VK_OEM_COPY | VK_OEM_AUTO | VK_OEM_ENLW | VK_OEM_BACKTAB | VK_ATTN | VK_CRSEL |
| 0xFX | VK_EXSEL | VK_EREOF | VK_PLAY | VK_ZOOM | VK_NONAME | VK_PA1 | VK_OEM_CLEAR | VK_$FF |
  
**実 ID、エイリアス ID のマッピング**  
この表は、実 ID とエイリアス ID の一般的なマッピングを示しています。  
  
| | | | | | | | |
| :------------------------ | :------------------------ | :------------------------ | :------------------------ | :------------------------ | :------------------------ | :------------------------ | :------------------------ |
| VK_RETURN, VK_ENTER | VK_ESCAPE, VK_ESC | VK_OEM_MINUS, VK_- | VK_OEM_7, VK_^ | VK_NUMPAD1, VK_N1 | VK_NUMPAD2, VK_N2 | VK_NUMPAD3, VK_N3 | VK_NUMPAD4, VK_N4 |
| VK_NUMPAD5, VK_N5 | VK_NUMPAD6, VK_N6 | VK_NUMPAD7, VK_N7 | VK_NUMPAD8, VK_N8 | VK_NUMPAD9, VK_N9 | VK_NUMPAD0, VK_N0 | VK_DECIMAL, VK_N. | VK_ADD, VK_N+ |
| VK_SUBTRACT, VK_N- | VK_MULTIPLY, VK_N* | VK_DIVIDE, VK_N/ | VK_NUMLOCK, VK_NLK | VK_OEM_5, VK_｜ | VK_OEM_3, VK_@ | VK_OEM_4, VK_[ | VK_OEM_PLUS, VK_; |
| VK_OEM_1, VK_: | VK_OEM_6, VK_] | VK_OEM_COMMA, VK_, | VK_OEM_PERIOD, VK_. | VK_OEM_2, VK_/ | VK_OEM_102, VK__ | VK_CONTROL, VK_CTRL | VK_MENU, VK_ALT |
| VK_CONVERT, VK_CNVT | VK_NONCONVERT, VK_NONCNVT | VK_PRIOR, VK_PGUP | VK_NEXT, VK_PGDN | VK_LEFT, VK_← | VK_UP, VK_↑ | VK_RIGHT, VK_→ | VK_DOWN, VK_↓ |
| VK_INSERT, VK_INS | VK_DELETE, VK_DEL | VK_SCROLL, VK_SLK | VK_SNAPSHOT, VK_PRTSCRN | VK_OEM_ATTN, VK_CLK | VK_OEM_COPY, VK_KANA | VK_OEM_ENLW, VK_ZEN | VK_OEM_AUTO, VK_ZEN2 |
| VK_PAUSE, VK_BRK | VK_CLEAR, VK_CLS | --- | --- | --- | --- | --- | --- |
  
**キーの使用例:**  
**キーの押下状態の確認:**  
キーが押されたかどうかは、Real ID を使用するか、または Alias ID を Real ID に変換することで確認できます。  
  
```JavaScript

if (KeyB.keystate[KeyB.indexof(KeyB.ToReal("VK_N1"))]) { // テンキーの 1 キーが押されているかどうかを確認
  // ... ここにコードを記述
}

```

* **エイリアスの管理:**  
* **エイリアスの追加:**  
KeyB.addAlias(["VK_A", "MOVE_LEFT"]); // 'A' キーは "MOVE_LEFT" として参照できます  
* **エイリアスの削除:**  
KeyB.delAlias("MOVE_LEFT"); // "MOVE_LEFT" エイリアスを削除します  
* **Unity エイリアスの管理:**  
* **Unity エイリアスの追加:**  
KeyB.addUnityAlias(["MOVE_FORWARD", "VK_W", "VK_UP"]); // 'W' キーと上矢印キーの両方が "MOVE_FORWARD" に関係します  
* **Unity エイリアスの削除:**  
KeyB.delUnityAlias("MOVE_FORWARD");  
* **Unity エイリアスの押下状態を確認します:**  
if (KeyB.isPressUnityAlias("MOVE_FORWARD")) { ... } // 'W' キーまたは上矢印キーのいずれかが押された場合は true を返します  
* **エイリアス ID から Unity エイリアス ID を取得します:**  
var unityID = KeyB.UnityAlias("VK_W");  
  
これらの関数を使用すると、複数の物理キーを単一の論理入力として処理できるため、入力処理の柔軟性と保守性が向上します。  
  
**キーボード監視の仕組み**  
N6LKeyBoard は、キーの実IDに対応する内部インデックス番号をトラップすることで、キーの押下を検出します。  
例えば、スペースキーを押すと、最終的にその実IDである VK_SPACE と、それに関連付けられた内部インデックス番号（通常は 0x20）との照合が行われます。  
  
キー押下検出プロセスの詳細は次のとおりです。  
  
**1. 物理キーの押下:**  
ユーザーがキーボードのキー（スペースバーなど）を押します。  
**2. システム/ブラウザイベント:**  
オペレーティングシステムまたはWebブラウザは、このキーの押下に対してイベントを生成します。  
このイベントには、N6LKeyBoardがVK_SPACEのような実IDとして理解する生のキーコード情報が含まれています。  
**3. イベントキャプチャ:**  
N6LKeyBoardはこのブラウザイベントをインターセプトします。  
次に、生のキーコードを対応する実IDと固有の内部インデックス番号（例：VK_SPACEの場合は0x20）に変換します。  
**4. 状態の更新:**  
N6LKeyBoardは内部のKeyB.keystateプロパティを更新します。  
たとえば、KeyB.keystate[0x20]をtrueに設定して、スペースキーが押されたことを示します。  
この重要なステップは通常、ライブラリのイベントハンドラ内で実行されます  
（例：document.onkeydown = function(e) { KeyB.keystate[e.keyCode] = true; ... }）。  
**5. アプリケーションでの使用:**  
アプリケーションコードでこの状態を照会し、キーの押下に対応できます。  
通常は、if (KeyB.keystate[KeyB.indexof("VK_SPACE")]) { ... } を使用して確認します。  
  
N6LKeyBoard は、より抽象的で柔軟な入力処理のために **エイリアス ID** と **Unity エイリアス ID** を提供しています  
（特定のキーではなく、if (KeyB.isPressUnityAlias("JUMP")) で確認することができます）。  
これらの高度な機能は、Real ID とそれに対応するインデックス番号を監視するという基本的なメカニズムを直接利用しています。  
  
**ブラウザ入力との競合の防止**  
N6LKeyBoard.setenable(b) メソッドは、N6LKeyBoard の直接キー監視と、テキストボックス  
（＜input type="text"＞ または ＜textarea＞）などの標準的なブラウザ入力フィールドとの競合を防ぐ上で重要な役割を果たします。  
N6LKeyBoard が有効（setenable(true)）になっている場合、キーイベントを積極的にキャプチャします。  
これにより、ブラウザのデフォルトのテキスト入力動作が妨げられる可能性があります。  
N6LKeyBoard.setenable(false) を呼び出すと、N6LKeyBoard のイベントキャプチャが一時的に無効になります。  
これにより、ブラウザはテキストボックスへの入力を妨げなく処理できるようになります。  
その後、ゲームプレイ中など、キーボードによる直接的な制御が再び必要になったときに、N6LKeyBoard の監視を再度有効にすることができます。  
  
# 将来の実装アイデア：統合 N6LInput システム  
[目次に戻る](Home‐Japanese#目次)  
  
N6LKeyBoard は現在、キーボード入力を堅牢かつ柔軟に管理する機能を提供していますが、NAS6LIB の将来の大きな方向性として、  
これをより包括的な N6LInput システムに拡張することが挙げられます。  
この統合システムは、特定の入力デバイスを抽象化することで、キーボード、マウス、ゲームパッド、タッチスクリーンなど、  
ユーザーアクションの種類を問わず、アプリケーションがユーザーアクションに応答できるようにします。  
  
**統合入力システムの魅力**  
単一の統合されたN6LInputレイヤーには、次のような大きなメリットがあります。  
  
* **真のデバイス非依存:**  
アプリケーションロジックは入力ソースを区別する必要がありません。「ATTACK」アクションは、キーボードのキー、マウスのクリック、  
ゲームパッドのボタンのいずれからでもトリガーでき、すべて一貫したAPIで処理されます。  
* **簡素化されたアプリケーションロジック:**  
開発者は、N6LInput.isActionActive("JUMP")のように、単一のシステムに対してアクションの状態を照会できるため、コードが大幅に簡素化されます。  
* **拡張カスタマイズ:**  
強力なユーザー定義可能なキーとボタンの再マッピングが可能になり、複数のデバイス間で複雑なバインディングが可能になります。  
* **クロスプラットフォーム開発の容易化:**  
PC、モバイルデバイス、コンソール間の入力処理の違いは、入力レイヤー自体で吸収できます。  
  
**高い技術的ハードル**  
しかしながら、このような包括的なN6LInputシステムを実現するには、相当な技術的課題があります。  
  
**1.多様なデバイスAPI:**  
各入力デバイス（キーボード、マウス、タッチ、ゲームパッド）には、それぞれ独自のイベント、プロパティ、インタラクションパラダイムがあり、  
それらを統合・標準化する必要があります。  
これには、ブラウザ固有のイベントモデル、タッチジェスチャ、ゲームパッドのポーリングへの対応が含まれます。  
**2.イベントの正規化と競合解決:**  
異なるソースからの生の入力イベントは、共通の理解しやすい形式に変換する必要があります。  
さらに重要なのは、複数のデバイスで同じアクションがトリガーされる場合の競合処理と優先順位設定には、複雑なロジックが必要になることです。  
**3. マウスとタッチの繊細な処理:**  
キーボードイベントでは return false; を返すことでブラウザのデフォルトアクションを安全に阻止できることが多いのに対し、  
マウスイベントやタッチイベントを完全に遮断すると、ウェブページの基本的な機能（リンクのクリック、スクロール、テキストの選択など）  
が損なわれる可能性があります。統合システムでは、ブラウザのコアインタラクションを損なうことなく、絶対に必要な場合にのみデフォルトを阻止するために、  
非常にきめ細かな制御が必要になります。  
**4. 複雑な状態管理:**  
キーの押下に関する単純なブール値の状態に加えて、統合システムでは、マウスの座標、スクロールホイールのデルタ、ゲームパッドのスティックの軸、  
マルチタッチの位置やジェスチャなどの連続データを効率的に管理する必要があります。  
**5. 高度なマッピングシステム:**  
ユーザーがあらゆる物理入力（例：Gamepad0_ButtonA）をあらゆる論理アクション（例：FIRE_WEAPON）にマッピングし、修飾キー（例：Shift + 左クリック）  
もサポートできるように、堅牢な内部構造と公開APIを構築しています。  
設計と実装に多大な労力がかかります。  
**6. パフォーマンス最適化:**  
リアルタイムアプリケーションでは、パフォーマンスのボトルネックを生じさせずに、多様な入力データのストリームを継続的に処理し、  
状態を更新するには、綿密な最適化が必要です。  
  
統合された N6LInput システムへの意欲は魅力的ですが、それに伴う膨大な複雑さが、N6LKeyBoard が主にキーボード入力に特化した、  
特化されながらも強力なソリューションであり続ける理由を浮き彫りにしています。  
  
今後、このような拡張を行うには、多大な開発労力と細部への細心の注意が必要になります。  
  
---
  
# * FAQ  
  
# Three.js の R148 以降のバージョンアップグレードに関する FAQ  
[目次に戻る](Home‐Japanese#目次)  
  
# Q: **Three.js を R148 以降にアップグレードした後**、  
  
以前は正常に動作していた JavaScript コードでエラーが発生するようになりました。  
  
**A: Three.js は R148 (2022 年 12 月リリース)** で大幅な変更を受け、主に **ES モジュール (ESM)** の完全導入を推進しました。  
これは根本的な変更です。Three.js ライブラリまたはそのアドオンを使用するすべての JavaScript ファイルは、  
HTML で <script type="module"> を使用して読み込む必要があります。  
この変更により、以前のバージョンでは一般的だったグローバルスコープに依存するコードは、デフォルトでは動作しなくなります。  
モジュール内で定義された関数と変数は、自動的にグローバルに公開されません。  
  
以下は、この変更によって発生する一般的なエラーとその解決策です。  
  
**1. インポートパス解決の変更**  
ESM はモジュールの読み込みに import ステートメントを使用します。Three.js R148 以降では、  
特にコアライブラリのパス解決がより厳密になりました。  
  
**解決策**  
インポートする前に、HTML 内で **importmap** を使用してモジュールパスを定義することを強くお勧めします。  
これにより、JavaScript ファイル内の import 文がより簡潔でわかりやすくなり、コードの可読性と保守性が向上します。  
  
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
  
この importmap を使用すると、JavaScript ファイル内でモジュールを簡単にインポートできるようになります。  
  
```JavaScript

import * as THREE from 'three'; // "./javascripts/threejs/build/three.module.js" に解決されます
import { OrbitControls } from 'three/addons/controls/OrbitControls.js'; // "./javascripts/threejs/examples/jsm/controls/OrbitControls.js" に解決されます

```
  
**importmap サポートに関する注意:** importmap は比較的新しい Web 標準です。最新のブラウザでは広くサポートされていますが、  
一部の古いブラウザバージョンではサポートされていない場合があります。そのような場合は、モジュールバンドラー (Vite、Webpack、Rollup など)  
を使用するか、import 文で直接相対 URL または絶対 URL を指定する必要があります。  
大規模または複雑なプロジェクトでは、依存関係の管理と最適化を向上させるために、一般的にモジュールバンドラーの使用が推奨されます。  
  
**2. インラインスクリプトの非推奨**  
＜script type="module"＞ 環境では、onclick や onload などの HTML 属性内に JavaScript 関数を直接埋め込むことは推奨されなくなりました。  
モジュール内で定義された関数は **グローバルスコープに公開されない** ため、HTML 属性から直接呼び出すと  
**「関数が定義されていません」** エラーが発生します。  
  
**解決策**  
HTML要素からインラインスクリプト属性を削除し、addEventListenerを使用してJavaScriptモジュール内にイベントハンドラーを登録します。  
これは、DOMイベントを処理するための最新かつ堅牢な方法です。  
  
変更前（HTML）:  
  
````HTML

<input type='button' value='BTN' id='IDBTN' onclick='BTNFUNC();'>

````
  
変更後（HTML）:  
  
````HTML

<input type='button' value='BTN' id='IDBTN'>

````
  
JavaScript（<script type="module">内、または別の.jsファイル内）:    
    
````JavaScript

// DOMが完全に読み込まれた後に初期化コードを実行します
window.addEventListener("DOMContentLoaded", init);

function init() {
  // ボタン要素を取得します
  const ELMBTN = document.getElementById('IDBTN');

  // ボタンが存在する場合は、イベントリスナーを追加します
  if (ELMBTN) {
    ELMBTN.addEventListener('click', () => {
      BTNFUNC(); // モジュール内で定義またはインポートされた関数を呼び出します
    });
  }

  // その他の初期化コードを追加します (例: Three.js のセットアップ)
}

// BTNFUNC の定義 (このモジュール内、または適切にインポートされたモジュール内である必要があります)
function BTNFUNC() {
  console.log("Button clicked!");
}

````
  
---
  
# X3DomXXX.js の修正に関する FAQ  
  
unloadイベントが非推奨になったためX3DomXXX.jsを編集して  
'unload'を検索して'pagehide'に書き換えてください  
多分警告を回避して最初の設計通りに動作するはずです  
この修正箇所はx3dom.reload()内にあり  
イベントハンドラの追加に際して非推奨の  
'unload'から代替の'pagehide'へと変更するものです  
  
---

[目次に戻る](Home‐Japanese#目次)  
[NAS6LIB リポジトリに戻る [Wiki 外のリンク]](https://github.com/NAS6mixfoolv/NAS6LIB/)  

