# Serialのライブラリ(執筆中)  
こちらはSerial通信のライブラリに関して解説するページです。特にUARTに関するライブラリです。

## サンプルプロジェクト  
Serialを使用したサンプルはhttps://github.com/Cocoas-Lab/LPC1549Sample/tree/master/Serial です。  

## 関連ファイル  
Serialに直結したファイルは`Serial.(hpp | cpp)`です。   
また、補佐ファイルとしてその他の様々なファイルを利用しています。が、これらの補佐ファイルは今後の変更で取り除かれる可能性があります。  
Serialを使用するためにはプロジェクトに`Serial.(hpp | cpp)`を追加し、その他の補佐ファイルも追加した上で`Serial.hpp`をインクルードしてください。  

***
## ライブラリの使用方法  
~~Serialを使用するには、このライブラリと関係なしに`Chip_SWM_Init()`と`Chip_GPIO_Init(LPC_GPIO)`を実行する必要があります。~~  
GPIOライブラリの更新に伴い、これらの関数を呼び出す必要はなくなりました。  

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
出力するための関数は11種類があります。  
```
void Write(const char _c);
void Write(const uint8_t* _data, size_t _sz);
void Write(const char* _str);
void Write(const std::vector<uint8_t>& _data);
void Write(const std::string& _text);
void Write(const int _data);
void Write(const float _data);
void WriteLine();
void WriteLine(const std::string& line);
void WriteLine(const char* line);
void WriteLine(const std::vector<uint8_t>& bytes);
```

`Write()`系の関数は、Serialピンに対して1Byteのデータを出力します。  
例えば、先ほど定義した`serial`に対して1文字出力するときには次のようになります。  
`serial.Write('A');`  

また、数値を引数として直接与えた場合には、その数値を文字列に変換した上で送信処理が行われます。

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
次に、`<<`演算子で出力する方法です。この演算子は7つの型に対してサポートされています。それは以下のようになります。  
```
void operator<<(const std::string& _str)
void operator<<(char _c);
void operator<<(const std::vector<uint8_t>& _data);
void operator<<(const char* _str);
void operator<<(const int _d);
void operator<<(const float _f);
void operator<<(Serial& _serial);
```
これらの演算子は、内部的に`Write()`関数を呼び出しています。そのため、関数を呼ぶのと実質的には変わりません。使用方法は以下のようになります。  
`serial << "Hello World!";`  

さらに、面白いことにSerialピンを引数として受け受けることが許容されています。  
この演算子のデータの流れる方向は右から左であるため、右辺に指定したSerialピンから1Byte読み込んで左辺に指定したSerialピンへと出力します。その一例が以下のような式です。  
`serial << serial;`  
この場合、右辺と左辺に同じSerialピンを指定しているためループバック動作が発生します。  


なお出力バッファのサイズは128Byteになっており、2次バッファは持っていません。そのため、それ以上の文字列を送信しようとした時、データは分断されて送信されることなく129Byte目以降は破棄されます。この仕様は以降の変更で修正される可能性があります。

### Serialピンからの入力  
Serialピンからデータを受け取るには、関数を使用した方法と`>>`演算子を使用した方法の2通りがあります。  

#### 関数による入力
入力を受け取るための関数は次の4つです。
```
char ReadByte();
std::string Read(const size_t _sz);
std::string Read();
std::string ReadLine();
```  

データを1文字だけ読み取るためには  
`ReadByte()`  
を使用するか、あるいは  
`Read(1)`  
とします。  
これら両者の違いは、返却値の型です。前者が文字型であるのに対して後者は文字列型であることに注意してください。  
また、`Read()`関数に受信量を指定しなかった場合には、受信バッファから全ての文字列を取得して文字列として返却します。  
`ReadLine()`は、改行コードである`\r`に遭遇するまでデータの読み込みを続け、改行コードに遭遇した場合には末尾に`\0`を付け足して文字列として返却します。  

これらの関数の挙動の違いを以下に示します。  
```
受信文字列：Qwerty0902\rkoron
ReadByte() : `Q`(char)  
Read(1)    : "Q"(std:string)  
Read()     : "Qwerty0902\rkoron"(std::string)  
ReadLine() : "Qwerty0902\0"(std::string)
```

なお、これらの関数は、割り込み処理を除いて全ての処理をブロックします。

#### `>>`演算子による入力  
次に、`>>`演算子による入力方法を示します。この演算子でサポートしているのは以下のです。  
```
void operator>>(char& _c);
void operator>>(std::string& str);
void operator>>(int& _d);
void operator>>(long& _ld);
void operator>>(float& _f);
void operator>>(Serial& _serial);
``` 
これらの演算子のうち、`>>(char& c)`は`ReadByte()`を、`>>(std::string& str)`は`ReadLine()`を内部的に呼び出しています。  また、`int`や`float`などの数値型を引数として与えた場合、受信文字列が数値であればそのまま格納されますが、文字が混じっていたりと数値として成立しない場合には`0`が格納されます。  
また、`Serial`型に接続した場合、左辺の`Serial`で受け取った文字列を右辺のそれに流します。この時、値の読み出しには`Read()`が用いられます。  

### コールバック関数  
Serialピンからデータを受け取った時、割り込みが発生します。この時、登録された関数を実行することができます。  
関数を登録するには以下の関数を使用します。
```
void Serial::SetCallback(const std::function<void(void)>& _callback);
void SetCallback(const std::function<void(void)>&& _callback);
```

基本的な使用方法は、Timerなどに関数を登録する場合と変わりません。具体的には以下のように行います。  
```
関数を登録する場合：
void func(){~~~~}
~~~~~~
serial.SetCallback(func);

ラムダ式を登録する場合：
serial.SetCallback([](){~~~~});
```

ここで、コールバック関数には引数を与えることはできませんし、何かしらの値を返すこともできません。なお、ラムダ式の場合は変数をキャプチャすることで間接的に値のやり取りをすることは可能です。

### 送受信速度の変更  
もしかしたら途中で送受信の速度を変更したくなることがあるかもしれません。そのようなときには、以下の関数を実行してください。  
`Serial::setBaud(const uint32_t _baud);` 
この関数が実行されたタイミングで、そのシリアルポートの通信速度は変更されます。  
例えば通信速度を57.6Kに変更したい場合は以下のようになります。  
`serial.setBaud(57600);`

### 補佐関数  
Serialライブラリには様々な補佐関数が用意されています。  
これには、以下のものがあります。  
```
bool IsEmpty(); ... 受信バッファが空かどうか
bool IsFull();  ... 受信バッファがいっぱいかどうか
bool IsBusy();  ... 送信バッファにデータがあるか
bool IsExist(const char _c); ... 受信バッファ内に指定の文字があるか
void Clear();   ... 受信バッファをクリア
```
