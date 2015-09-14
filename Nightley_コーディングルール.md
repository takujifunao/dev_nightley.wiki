##ルール

1. 何をしているかわかるコメントは残さない
2. ヘッダーファイル（.h）には公開するインスタンスのみ置くこと
3. 行の文字数80文字？
4. タブは半角スペース4字文
5. UIButtonのActionは必ずソースで指定してください

##モジュールの明示的インポート

良い例

```objective-c

#pragma mark -Framework

@import  UIKit;

#pragma mark -View

#import “HogeViewController.h"
#import “HogeHogeViewController.h"

#pragma mark -Method

#import “HogeMethod"

```

悪い例

```objective-c

#pragma mark -Framework

#import <UIKit.h>;

#pragma mark -View

#import “HogeViewController.h"
#import “HogeHogeViewController.h"

#pragma mark -Method

#import “HogeMethod"

```

##変数名の付け方

何を表す変数なのかを明示的に表現する

###UI***の場合

良い例

```objective-c

UIButton *addHogeButton;

```

悪い例

```objective-c

UIButton *button;

```

###NS***

良い例

```objective-c

NSMutableArray *gettingHogeMutableArray;

```

悪い例

```objective-c

NSMutableArray *array;

```
##ローカルクラスインスタンス

プロパティには属性を明示的に設定する

[参考URL](http://qiita.com/uasi/items/80660f9aa20afaf671f3)


良い例

```objective-c

@interface Hoge:NSObject

@property (nonatomic,weak) NSMutableString *hogeMutableString;
@property (nonatomic,copy ) NSString *hogeStr;

@end

```

悪い例

```objective-c

@interface Hoge:NSObject{
     NSMutableString *hogeMutableString;
     NSString *hogeStr;
}

@end

```

##リテラル

良い例

```objective-c

NSArray *hogeArray = @[@“abc”,@“Hoge”,@“HogeHoge"];
NSDictionary *hogeDictionary = @{@“iPhone”:@“abc”,@“Android”:@“Hoge”};
NSNumber *boolNumber = @YES;
NSNumber *intNumber = @123;

```

##nilを追加したい場合

nilを追加する場合には、可変配列を採用し、addObjectメソッドで"null"を追加する

良い例

```objective-c

NSMutableArray *hogeMutableArray = [hogeArray mutableCopy];
[hogeMutableArray addObject:[NSNull null]];

```

悪い例

```objective-c

NSArray *hogeArray = [NSArray arrayWithObject:@“abc”,@“Hoge”,@“HogeHoge”,nil];

```

##メソッドの書き方

ちゃんとインデントをそろえる

良い例

```objective-c

- (void)getimageWithURL(NSURL*)url;

```

悪い例

```objective-c

-(void)getimageWithURL(NSURL*)url;

```

##メソッドの呼び出し方①

selfメソッドは、メソッド名のみを使用する

良い例

```objective-c

_hogeStr;

```

悪い例

```objective-c

self.hogeStr;

```

##メソッドの呼び出し方②

メソッド名は[]では囲わない

良い例

```objective-c

_hogeStr.length;

```

悪い例

```objective-c

[_hogeStr length];

```

##if文

if文には{}を使用する

良い例

```objective-c

if(!error){
     NSLog(@“success”);
}

```

悪い例

```objective-c

if(!error) NSLog(@“success”);

```
```objective-c

if(!error)
     NSLog(@“success”);

```

###if文の悪い例を探す正規表現

リファクタリングする際にはこちらを使用する

```objective-c

\b(|_)if\([^\)]*\)[^\{]*;

```

##BOOL判定

良い例

```objective-c

UIImage *image = nil;

if(!image){
    NSLog(@“空”); 
}

BOOL *hoge = YES;

if(hogs){
     NSLog(@“OK”);
}

```

悪い例

```objective-c

UIImage *image = nil;

if(image==nil){
    NSLog(@“空”); 
}

BOOL *hoge = YES;

if(hogs==YES){
     NSLog(@“OK”);
}

```

##座標・サイズ

座標やサイズはCGRectクラスを使用する

良い例

```objective-c

CGRect frame = self.view.frame;
CGFloat x = CGRectGetMinX(frame);
CGFloat y = CGRectGetMinY(frame);
CGFloat width = CGRectGetWidth(frame);
CGFloat height = CGRectGetHeight(frame);

```

悪い例

```objective-c

CGRect frame = self.view.frame;
CGFloat x = frame.origin.x;
CGFloat y = frame.origin.y;
CGFloat width = frame.size.width;
CGFloat height = frame.size.height;

```

##改行

長い場合”:”前のキーワードで改行する1行に1つの引数で”:”で整列させる。

良い例

```objective-c

NSArray *hogeArray = @[@“hogehoge”,@199,];
NSString *hogeString = [NSString stringWithFormat:@“%@“,[hogeArray
                                                            objectAtIndex:0]];
```

悪い例

```objective-c

NSArray *hogeArray = @[@“hogehoge”,@199,];
NSString *hogeString = [NSString stringWithFormat:@“%@“
                                        ,[hogeArray objectAtIndex:0]];

```


##UIButtonのアクションメソッド

ボタンメソッドとひと目でわかる様にする

良い例

```objective-c

- (IBAction)abcButtonMethod:(id)sender{

}

```

悪い例

```objective-c

- (void)abcButtonMethod:(id)sender{

}

```

##for文の書き方

配列のサイズは新しい変数に入れて使用する

良い例

```objective-c

NSArray *array = @[@“abc”,@“Hoge”,@“HogeHoge"];
int count = array.count;
for(int i = 0 ; i < count; ++i){
     NSLog(@“%@“,[array objectAtIndex:i]);
}

```

悪い例

```objective-c

NSArray *array = @[@“abc”,@“Hoge”,@“HogeHoge"];
for(int i = 0 ; i <array.count; i++){
     NSLog(@“%@“,[array objectAtIndex:i]);
}

```