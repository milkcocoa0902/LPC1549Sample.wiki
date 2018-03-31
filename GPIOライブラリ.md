# GPIOのライブラリ  
こちらは、GPIOのライブラリに関して解説するページです。

## サンプルプロジェクト  
GPIOを使用したサンプルはhttps://github.com/Cocoas-Lab/LPC1549Sample/tree/master/LEDBlink です。  

## 関連ファイル  
GPIO関連のファイルは `DigitalIO.(hpp | cpp)` です　。  
GPIOを使用するためにはプロジェクトに `DigitalIO.(hpp | cpp)` を追加し、 `DigitalIO.hpp` をインクルードする必要があります。  

***

## ライブラリの使用方法  
~~GPIOを使用するには、このライブラリと関係なしに `Chip_SWM_Init()` と `Chip_GPIO_Init(LPC_GPIO)` を実行する必要があります。 なお、この使用に関しては今後修正される可能性があります。~~  
2018年3月31日現在、本仕様は修正されました。  
よって、`Driver::GPIO::Digital`の初回インスタンス生成時にこれらの関数が呼び出されます
  
### ピンの定義  
ディジタルピンは次のように宣言します。  
`Driver::GPIO::Digital [pinname](GPIO_Group, Group_Number);`  

例えば、使用するピンが `PIO0_4` で、 *LED0* というピンを定義するには次のようになります。  
`Driver::GPIO::Digital LED0(0, 4);`  

また、スイッチが `PIO0_9`に接続されているとしたら  
`Driver::GPIO::Digital Switch(0, 9);`  
となります。

### 入出力方向の決定  
ピンを定義したら、ピンの入出力の方向を決める必要があります。この動作は、関数オブジェクトを呼び出すことで行うことができます。呼び出す際に指定する引数は以下の通りです。  
`Driver::GPIO::Direction::In`  ... ピンを入力として扱う  
`Driver::GPIO::Direction::Out` ... ピンを出力として扱う  

例えば先ほど定義したLED0とSwitchは大抵の場合はそれぞれ出力、入力になるかと思います。その場合には以下のようにします。  
```
LED0(Driver::GPIO::Direction::Out);
Switch(Driver::GPIO::Direction::In);
``` 

###  ピンのオプション指定  
LPCのGPIOには色々なオプションを指定することができます。例えばプルダウンやプルアップなどがそれです。これらの機能も関数オブジェクトを呼び出すことで実装することができます。  
指定できる機能の一例を以下に示します。  
`Driver::GPIO::Option::InAct` ... ピンのプルアップ/ダウン機能は使用しません  
`Driver::GPIO::Option::PullUp` ... ピンのプルアップ機能を使用します  
`Driver::GPIO::Option::PullDown` ... ピンのプルダウン機能を使用します  
この他にも指定したい機能を *OR結合* で関数オブジェクトに引き渡します。  

例えば、Switchはプルダウンしておきたいとします。その際には以下のようにします。  
`Switch(Driver::GPIO::Option::PullDown);`  

### Switch Matrixの指定  
後日記入します。  

### Fixed Functionの指定  
後日記入します。  

### 関数オブジェクトの一斉呼び出し  
これらの関数オブジェクトは以下のように連結して呼び出すことができます。  
`Switch(Driver::GPIO::Direction::In)(Driver::GPIO::Option::PullDown);`  

### ピンへの出力  
ピンへの出力を指定する方法は2通りあります。  
一つ目は関数オブジェクトに論理を指定する方法です。これは以下の方法で行われます。  
`LED0(false)` ... ピンLED0への出力をLにする。  
`LED0(true)` ... ピンLED0への出力をHにする。  

もう一つの方法は、 `<<` 演算子です。これは、以下のように指定されます。  
`LED0 << false` ... ピンLED0への出力をLにする。  
`LED0 << true` ... ピンLED0への出力をHにする。  

これらのうち好きな方を使用することができます。
なお、関数オブジェクトを使用する場合には、方向指定などをした後に最後尾に連結することができます。 

### ピンからの入力  
ピンからの入力を受け取る方法は2通りあります。  
一つ目は関数オブジェクトを使用する方法です。具体的には以下のようになります。  
`bool isPushed = Switch();`  

もう一つの方法は、 `>>` 演算子です。これは以下のようにして使用することができます。
```
bool isPushed;
Switch >> isPushed;
```

### 出力の反転  
出力を反転するには `Toggle()` 関数を使用します。LED0のへの出力を反転させる場合には以下のようになります。  
`LED0.Toggle();`  

### ピン割り込み  
DigitalIOライブラリでは、ピンの状態変化割り込みをサポートします。  
状態変化割り込みを使用するにはライブラリとは別に`Chip_PININT_Init(LPC_GPIO_PIN_INT);`を実行する必要があります。なお、この使用に関しては今後修正される可能性があります。  
ピンに対して割り込みを登録するには以下の関数を使用します。  
`EnableInt(IntCh, IntEdge, CallBack);`  

ここで、`IntEdge`に登録できるのは以下の3種類です。  
```
Driver::GPIO::IntEdge::Negative ... 立ち下がりエッジ
Driver::GPIO::IntEdge::Positive ... 立ち上がりエッジ
Driver::GPIO::IntEdge::Both ... 両エッジ
```
また、使用できるチャンネル(`IntCh`)は0 ~ 7までです。この指定に関しては今後の修正で列挙隊に変更される可能性があります。  

例えば先ほどの`Switch`の立ち下がりで`LED0`の状態を変化させたいとします。そうした場合には以下のように関数が呼び出されます。  
```
Switch.EnableInt(0, 
    Driver::GPIO::IntEdge::Negative, 
    [&LED0](){
      LED0.Toggle();
});
```

なお、今回はチャンネル0を使用しています。また、ラムダ式ではなく実行したい関数へのポインタを直接渡すことも可能です。その場合には以下のように登録を行います。
```
Driver::GPIO::Digital LED0(0, 18);
void Callback(){
  LED0.Toggle();
}

int main(){
  LED0(Driver::GPIO::Direction::Out)(Driver::GPIO::Option::InAct);

  Switch.EnableInt(0, 
    Driver::GPIO::IntEdge::Negative, 
    Callback);
}
```
ただし、呼び出したい関数に引数を与えることはできません。これはラムダ式の場合も同様です。ですが、ラムダ式を用いる場合にはキャプチャを用いることで関節できにオブジェクトを与えることが可能となります。  

割り込みを登録解除したい場合には以下の関数を実行します。  
`DisableInt();`  

先ほど`Switch`に登録した割り込みを解除するには  
`Switch.DisableInt();`  
となります。  
この関数を呼び出すと、ピンに登録したエッジは全て解除されます。片方の**エッジだけ割り込みを解除する**というのは現段階ではサポートされていません。