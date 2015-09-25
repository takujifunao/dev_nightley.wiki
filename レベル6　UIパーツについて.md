## 1.画面の土台（UIViewクラス）

UIViewは画面表示を管理するクラスです。
画面表示を管理するクラスなので、ラベルやボタンといった各種コントロールのクラスは全てこのUIViewを継承しています。
各種コントロール部品の最も基本的なクラスです。

## 2.簡易アニメーションの作成

```objective-c

UIView *animView = [[UIView alloc] initWithFrame:CGRectMake(0, 0, 320, 50)];

//アニメーション開始のコンテキストを設定
[UIView beginAnimations:nil context:nil];

//アニメーションの実行時間を設定（例では2秒）
[UIView setAnimationDuration:2.0];

//アニメーションイベントを受け取るデリゲート先
[UIView setAnimationDelegate:self];

//アニメーション終了後に実行されるコールバック
[UIView setAnimationDidStopSelector:@selector(endAnimation)];

//アニメーションの詳細
animView.frame = CGRectMake(0, 0, 320, 100);
//...以下、アニメーションしたいものを列挙していく。


//アニメーション開始
[UIView commitAnimations];

```

## 3.文字を表示（UILavel）


## 4.画面の表示（UIImageView）


## 5.リソース画像を表示


## 6.パラパラアニメの作成


## 7.NSTimerを使ったアニメーションの作成


## 8.ボタンの配置（UIButton）


## 9.テキストフィールドの表示（UITextField）


## 10.長い文字列の表示（UITextView）


## 11.オン、オフのスイッチ（UISwitch）


## 12.スライダーの作成（UISlider）


## 13.日付の値を設定（UIDatePicker）


## 14.警告画面の表示（UIAlertController）


## 15.アクションシートを表示（UIActionSheet）

