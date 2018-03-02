# Timerライブラリ  
こちらはTimerのライブラリについて解説するページです  

## サンプルプロジェクト  
Timerを使用したサンプルはhttps://github.com/koron0902/LPC1549Sample/tree/develop/Timer です。  

## 関連ファイル  
Timerに関連するファイルは`Timer.(hpp | cpp)`と`type.(hpp | cpp)`です。  
Timerを使用するためにはプロジェクトに`Timer.(hpp | cpp)`と`type.(hpp | cpp)`を追加し、`Timer.hpp`をインクルードする必要があります。  

## ライブラリの使用方法  
### タイマーの定義  
タイマーのオブジェクトは以下のように宣言されます。  
`Driver::Timer [name](channel);`  
ここで、`channel`には0~3までを指定することができます。  

例えば、`timer0`というオブジェクトは以下のように宣言されます。  
`Driver::Timer timer0(0);`  

### 関数の登録  
タイマー割り込みが発生した時に登録した処理を実行することができます。させたい処理を登録するには`SetCallback()`関数を呼び出します。この関数には関数やラムダ式を登録することができますが、引数と返り値はvoidでなければなりません。この関数の形式は以下のようになっています。  
```
const Timer& SetCallback(const uint32_t _hz, const Util::CallBackRef _handler = nullptr)const;
const Timer& SetCallback(const uint32_t _hz, const Util::CallBackRRef _handler)const;
```
ここで、`_hz`はタイマーの周波数ですが、0を指定してはいけません。必ず非0にしてください。  
この関数は、次の2通りの呼び出し方が存在します。一つ目は別個で宣言した関数を登録する方法です。  
```
void funcA(){
 /* 何かしらの処理 */
}
~~~~~~
timer0.SetCallback(100, funcA);
```
以上の例ではfuncAという関数を100[Hz]で実行するように指定しています。
もう一つの例は以下の通りです。  
```
timer0.SetCallback(100, 
    [](){
        /* 何かしらの処理 */
    });
```
この例では、ラムダ式を登録しています。周波数は先ほどと同じように100[Hz]です。今回は何もキャプチャしていませんが、もちろんキャプチャすることも可能です。  

### タイマーのスタート方法  
登録したタイマーは`Start()`によって開始されます。今回の例では以下のようになります。  
`timer0.Start();`  

### タイマーの停止方法  
動いているタイマーを停止状態にするには`Stop()`関数を使用します。今回の例では以下のようになります。  
`timer0.Stop()`  