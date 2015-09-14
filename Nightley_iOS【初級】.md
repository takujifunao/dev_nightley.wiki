NightleyのiOS開発初級トレーニングです。この初級では基本的なStoryBoardの使い方（AutoLayoutなどを含む）や、StoryboardとControllerの結び付けなどを覚えます。

最初の第一歩が上手く行けば後は応用なので、じっくり勉強していきましょう！

## ①Hello World!を表示する

StoryBoardを使用してHelloworld!を表示しましょう。

### 使う要素

#### StoryBoard

* UILabel

#### Controller

* なし

### 注意するポイント

* 左右中央に位置出来るようにAuto Layoutを有効に使用しましょう
* 文字を中央に位置出来るように文字のセンタリングを行いましょう。

### 完成系

![画像の説明](images/ele01.png)

#### 参考URL

Auto Layoutについて

https://github.com/mixi-inc/iOSTraining/wiki/Auto-Layout%E5%85%A5%E9%96%80

## ②ボタンを実装する

UIButtonを使用して、ボタンを押した際にUILabelに自分の名前を表示しましょう。

### 使う要素

#### StoryBoard

* UILabel
* UIButton

#### Controller

* 任意のクラス

### 注意するポイント

* StoryboardとControllerの連携を正確に行いましょう。多くの場面で使われる技術になります。

### 完成系

![画像の説明](images/ele02.png)

#### 参考URL

StoryboardとControllerの関連付け

https://github.com/mixi-inc/iOSTraining/wiki/1.3-UIViewController1---UIViewController-%E3%81%AE%E3%82%AB%E3%82%B9%E3%82%BF%E3%83%9E%E3%82%A4%E3%82%BA(storyboard)

## ③テキストフィールドから情報を取得する機能を実装する

UITextFeildをつけ、ボタンを押した時にUILabelにUITextFeildの内容を表示する

### 使う要素

#### StoryBoard

* UILabel
* UIButton
* UITextField

#### Controller

* 任意のクラス

### 注意するポイント

* ①、②と同じ

### 完成系

![画像の説明](images/ele03.png)

## ④UITextView(A,B)を2つ用意してAに入力した内容をBに表示する機能を実装する

UITextView(A,B)を2つ用意してAに入力した内容をBに表示する

### 使う要素

#### StoryBoard

* UITextView
* UITextView

#### Controller

* 任意のクラス

### 注意するポイント

* ①、②と同じ

### 完成系

![画像の説明](images/ele04.png)