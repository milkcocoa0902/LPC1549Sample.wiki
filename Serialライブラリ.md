# Serialのライブラリ(執筆中)  
こちらはSerial通信のライブラリに関して解説するページです。特にUARTに関するライブラリです。

## サンプルプロジェクト  
Serialを使用したサンプルはhttps://github.com/Cocoas-Lab/LPC1549Sample/tree/master/Serial です。  

## 関連ファイル  
Serialに直結したファイルは`Serial.(hpp | cpp)`です。   
また、補佐ファイルとしてその他の様々なファイルを利用しています。が、これらの補佐ファイルは今後の変更で取り除かれる可能性があります。  
Serialを使用するためにはプロジェクトに`Serial.(hpp | cpp)`を追加し、その他の補佐ファイルも追加した上で`Serial.hpp`をインクルードしてください。  

## ライブラリの使用方法  
Serialを使用するには、このライブラリと関係なしに`Chip_SWM_Init()`と`Chip_GPIO_Init(LPC_GPIO)`を実行する必要があります。  

### ピンの定義  
Serialに使用するピンは以下のように定義されます。  
`Driver::Serial [pinname](txPin, rxPin, id, baudRate);`  

ここで、`txPin`と`rxPin`の形式は`std::pair<uint8_t, uint8_t>`です。これらが意味するものは、GPIOグループとピン番号です。また、`id`はuartのチャンネルであり、0~2で指定される必要があります。`baudRate`は通信速度であり、デフォルトでは115200に設定されています。  

例えば、`txPin`に`PIO0_15`, `rxPin`に`PIO0_14`を使用しチャンネル0を利用するとき、通信速度を38400としたいならば  
`Driver::Serial serial({0, 15}, {0, 14}, 0, 38400);`  
と宣言されます。  
また、通信速度にデフォルトの115200を使用するならば通信速度を省略することができ、  
`Driver::Serial serial({0, 15}, {0, 14}, 0);`  
と記述できます。  

### Serialピンへの出力  
Serialピンにデータを出力するには、関数を使用した方法と`<<`演算子を使用した方法の2通りがあります。  
#### 関数による出力
出力するための関数には以下の9つがあります。  
```
void Write(const char _c);
void Write(const uint8_t* _data, size_t _sz);
void Write(const char* _str);
void Write(const std::vector<uint8_t>& _data);
void Write(const std::string& _text);
void WriteLine();
void WriteLine(const std::string& line);
void WriteLine(const char* line);
void WriteLine(const std::vector<uint8_t>& bytes);
```

`Write()`系の関数は、Serialピンに対して1Byteのデータを出力します。  
例えば、先ほど定義した`serial`に対して1文字出力するときには次のようになります。  
`serial.Write('A');`  

この関数に複数の文字からなる文字列が与えられた時、Serialピンからは連続したバイト列が出力されます。例えば以下のようなコードです。  
`serial.Write("Hello World!");`

`WriteLine()`系の関数は、`Write()`関数を呼び出した後、それに続いて`Write('\r')`によって改行を出力します。例えば、先ほどの例2つを`WriteLine()`によって書き込んだ場合、次のような2つの処理が発生します。  
```
serial.Write('A');
serial.Write('\r');
```

```
serial.Write("Hello World!");
serial.Write('\r');
```  

2つの関数が呼び出されるため、`Write()`よりもオーバーヘッドが大きくなってしまいます。そのため、コード量を突き詰めたいときで、送信する文字列が定数の場合には以下のようにすることでコードの肥大化を抑えることができます。  
`serial.Write("Hello World!\r");`　　

#### `<<`演算子による出力
次に、`<<`演算子で出力する方法です。この演算子は8つの型に対してサポートされています。それは以下のようになります。  
```
void operator<<(const std::string& _str)
void operator<<(char _c);
void operator<<(const std::vector<uint8_t>& _data);
void operator<<(const char* _str);
void operator<<(const int _d);
void operator<<(const long _ld);
void operator<<(const float _f);
void operator<<(Serial& _serial);
```
これらの演算子は、内部的に`Write()`関数を呼び出しています。そのため、関数を呼ぶのと実質的には変わりません。使用方法は以下のようになります。  
`serial << "Hello World!";`  
また、この演算子では数値を直接書き込むこともできます。  
`serial << 5;`  

さらに、面白いことにSerialピンを引数として受け受けることが許容されています。  
この演算子のデータの流れる方向は右から左であるため、右辺に指定したSerialピンから1Byte読み込んで左辺に指定したSerialピンへと出力します。その一例が以下のような式です。  
`serial << serial;`  
この場合、右辺と左辺に同じSerialピンを指定しているためループバック動作が発生します。  


なお出力バッファのサイズは128Byteになっており、2次バッファは持っていません。そのため、それ以上の文字列を送信しようとした時、データは分断されて送信されることなく129Byte目以降は破棄されます。この仕様は以降の変更で修正される可能性があります。

### Serialピンからの入力  
Serialピンからデータを受け取るには、関数を使用した方法と`>>`演算子を使用した方法の2通りがあります。  

### コールバック関数  
Serialピンからデータを受け取った時、割り込みが発生します。この時、登録された関数を実行することができます。  

### 補佐関数  
Serialライブラリには様々な補佐関数が用意されています。