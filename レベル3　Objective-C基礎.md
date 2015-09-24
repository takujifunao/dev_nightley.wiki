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
##  3.変数と型
##  4.変数を使用するための手順
##  5.ポインター変数
##  6.文字データ
##  7.配列
##  8.Objective-Cで扱える値
##  9.式と演算子
##  10.制御文（if、switch、while、for）
##  11.関数の基本的な使い方
##  12.総合演習