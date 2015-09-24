##  1.Objective-Cの基本的な文法

### メソッドの作成

```objective-c
-(void)newMethod:(NSString *)name;
```

返り値の型・メソッド名・引数の型・引数名

の並びで記載する。

### メソッドの呼び出し

同じクラス内のメソッドの場合

```objective-c
[self newMethod];
```

他クラスのメソッドの場合

```objective-c
#import "otherClassName.h"

otherClassName *instanceName = [[otherClassName alloc] init];
[instanceNAme newMethod];
```

##  2.変数

変数とは、一時的にデータを保存しておく箱のようなものです。

```objective-c
NSDate *today;
```

これでtodayという変数が作成されました。
実際には、この変数に本日の日付を格納して、プログラム内で使用します。

##  3.変数と型とObjective-Cで扱える値

先ほど、説明した変数には型と呼ばれるものがあります。
型とは、変数の中にどんな内容のデータが入るのか？ということをあらかじめ決めておくためのルールのような物です。

この規定した型以外のデータを変数になかに格納しようとするとエラーが発生します。

```objective-c

NSString * hello = 1;

```

上記の文章をxcode上で書いてみて下さい。エラーが出ると思います。今回は、Stringと型を指定したのに、数字を格納しようとしたためにエラーが発生しました。

### 型一覧です

* 整数型　int	符号付き整数型	４バイト	-2147483648～2147483647
* 整数型　long	符号付き整数型	４バイト	-2147483648～2147483647
* 整数型　short	符号付き短長整数型	２バイト	-32768～32767
* 整数型　unsigned int	符号無し整数型	４バイト	0～4294967295
* 整数型　unsigned long	符号無し整数型	４バイト	0～4294967295
* 整数型　unsigned short	符号無し短長整数型	２バイト	0～65535
* 文字型　char	文字型	１バイト	-128～127
* 文字型　unsigned char	符号無し文字型	１バイト	0～255
* 実数型　float	単精度実数型	４バイト	有効桁数７桁
* 実数型　double	倍精度実数型	８バイト	有効桁数１４桁
* BOOL型　BOOL	ブール値型
* 整数型　NSInteger	符号付き整数型
* 整数型　NSUInteger	符号無し整数型
* 実数型　CGFloat	実数型
* id型　id	動的オブジェクト型
* SEL型　SEL	セレクタのデータ型
* IMP型　IMP	

##  4.変数を使用するための手順

### 変数の宣言の書き方

```objective-c
データ型 変数名;
int star;
```

### 定数の宣言の書き方（おまけ）

```objective-c
#define 定数名 数値
#define Moon 1
```

定数は読んで時のごとく、定まった値をもつ箱です。プログラム中に内容が変更される事はありません。

##  5.ポインター変数と文字データ

ポインタ変数とは、変数が格納されているメモリの場所を指し示すものです。具体的には、以下の"*"のマークがある変数のことをさします。普通の変数との違いは、数値だけでなく文字なども扱えるという点です。

```objective-c
NSString *star_name = [[NSString alloc] initWithString:@"木星"];
int star_num;
```
まず、[NSString alloc]で文字列を入れるスペースをメモリ上に確保します。
次にinitWithStringで確保したメモリ領域を初期化するのですが、その際に入力する文字列が":"以降になります。

##  6.配列

objective-cには、大きく４つの配列の種類があります。

###「NSArray」

普通の配列です。要素数を変更する事ができません。

```objective-c
要素数６個の配列が作成される
NSArray* newNSArray = @[@"はじめまして",@"こんにちは",@"こんばんは",@"久しぶり！",@"元気かい？",@"わっしょい"];

６が返り値として与えられる
(int)newNSArray.count;

要素番号０の”はじめまして”が呼び出される
newNSArray[0];
```

###「NSMutableArray」

普通の配列ですが後から、要素を追加していく事が可能です。

```objective-c
要素数１個の配列を作成
NSMutableArray* newNSMutalbeArray = [@[@"1"] mutableCopy];

ループをまわす
for (int i=2; i < 10; i++) {
    NSString *x = [NSString stringWithFormat:@"%d", i];

    addObjectで配列の最後に追加
    [newNSMutalbeArray addObject: x];
}

配列の要素数が返ってくる
(int)newNSMutalbeArray.count;

０番目の1が返ってくる
newNSMutalbeArray[0];
```

###「NSDictionary」

連想配列です。要素数を変更する事ができません。

```objective-c

    要素数３つの連想配列を作成
    NSDictionary *newDic = @{@"key1":@"わたがし",
                             @"key2":@"りんごあめ",
                             @"key3":@"じゃがばた"};
    要素数が返ってくる
    int arrayCount = (int)newDic.count;

    key1のわたがしが返ってくる
    newDic["key1"];

```

###「NSMutableDictionary」

連想配列です。そして、要素数を変更する事が出来ます。

```objective-c

    NSMutableDictionary *newMutableDic = [@{@"key4":@"串カツ",
                                            @"key5":@"焼き鳥",
                                            @"key6":@"ビール"}
                                          mutableCopy];
    
    [newMutableDic setObject:@"花火" forKey:@"key7"];

    int arrayCount = (int)newMutableDic.count;
    
    newMutableDic[mergeStr];

```

##  7.式と演算子

###算術演算子

* 加算（足し算）	`x + y`
* 減算（引き算）	`x ? y`
* 乗算（かけ算）	`x * y`
* 除算（割り算）	`x / y`
* 剰余算（割り算の余り）	`x % y`

###比較演算子

* イコール（等しい）	`a == b`（aとbは等しい）
* ノットイコール（異なる）	`a != b`（aとbは等しくない）
* 小なり（より小さい）	`a < b`（aはbより小さい）
* 小なりイコール（以下）	`a <= b`（aはb以下）
* 大なり（より大きい）	`a > b`（aはbより大きい）
* 大なりイコール（以上）	`a >= b`（aはb以上）

###論理演算子

* 論理積（AND）	`a && b`（aかつb）
* 論理和（OR）	`a || b`（aまたはb）
* 否定（NOT）	`!a`（aではない）

###代入演算子

* 右辺を左辺に代入	`a = b`
* 右辺を左辺に加算後代入	`a += b`（a = a + bと同じ）
* 右辺を左辺から減算後代入	`a -= b`（a = a - bと同じ）
* 右辺を左辺に乗算後代入	`a *= b`（a = a * bと同じ）
* 右辺で左辺を除算後代入	`a /= b`（a = a / bと同じ）
* 右辺で左辺を剰余算後代入	`a %= b`（a = a % bと同じ）
* 左辺を右辺分左シフトした結果を代入	`a <<= b`（a = a << bと同じ）
* 左辺を右辺分右シフトした結果を代入	`a >>= b`（a = a >> bと同じ）

###インクリメント・デクリメント

* インクリメント（1加算）	`a++`（後置演算）、`++a`（前置演算）
* デクリメント（1減算）	`a--`（後置演算）、`--a`（前置演算）

##  8.制御文（if、switch、while、for）

###if文

if文とは、条件分岐を行うための制御文です。

```objective-c
int a = 10;
int b = 5;
if(a > b){
    NSLOG(@"こんにちは");
else{
    NSLOG(@"こんばんは");
}
```
今回は、aがbよりも大きいので”こんにちは”が出力されます。

###switch文

switch文は、複数の条件分岐を行うときに便利な制御文です。

```objective-c
int a = 10;
switch(a){
    case 0:
    NSLOG(@"こんにちは");
    break;

    case 1:
    NSLOG(@"わーーー");
    break;

    case 10:
    NSLOG(@"しゃーーー");
    break;
}
```
今回は、変数aが10なので”しゃーーー”と出力されます。

###while文

while文とは、ある条件でのループを行うための制御文です。

```objective-c
int a = 0;
while(a < 10){
    NSLOG(@"こんにちは");
    a++;
}
```
今回は、”こんにちは”が10回出力されます。

###for文

for文とは、指定された回数だけ処理をループするための制御文です。

```objective-c
for(int i=0; i < 10; i++){
    NSLOG(@"こんにちは");
}
```
今回は、”こんにちは”が10回出力されます。


##  9.関数の基本的な使い方

関数とは、ほぼメソッドと同じだと認識してよいです。詳しい違いを知りたい人はコチラを参考にして下さい。

[メソッドと関数の違い](http://deepfolte.hatenablog.com/entry/20080513/1210662275)

### メソッドの作成

```objective-c
-(void)newMethod:(NSString *)name;
```

返り値の型・メソッド名・引数の型・引数名

の並びで記載する。

### メソッドの呼び出し

同じクラス内のメソッドの場合

```objective-c
[self newMethod];
```

他クラスのメソッドの場合

```objective-c
#import "otherClassName.h"

otherClassName *instanceName = [[otherClassName alloc] init];
[instanceNAme newMethod];
```

##  10.総合演習

それでは、今まで学んだ事を活かして以下の課題に取り組みましょう

##### ループを使用して、好きな食べ物を５つ表示する（配列を使用する事）

出力には、NSLOGを使用してください。