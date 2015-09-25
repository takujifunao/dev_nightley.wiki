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

UILabelクラスは、ラベルを管理するクラスです。画面に文字を表示させたい時に使用します。

```objective-c

// 生成例
UILabel *label = [[UILabel alloc] init];

// サイズを指定した生成例
UILabel *label = [[UILabel alloc] initWithFrame:CGRectMake(0,0,100,30)];

```

## 4.画面の表示（UIImageView）

UIImageViewクラスは、画面上での画像表示を管理するクラスです。画面上に画像を表示するときに使用します。また、UIImageViewクラスにはアニメーションを行う機能もあり、複数の画像を指定してパラパラマンガみたいな表示を行うこともできます。

```objective-c

// 生成例
UIImageView *iv = [[UIImageView alloc] init];

// UIImageを指定した生成例
UIImage *image = [UIImage imageNamed:@"Sample.png"];
UIImageView *iv = [[UIImageView alloc] initWithImage:image];

```

## 5.リソース画像を表示

まず、UIImageViewを追加します。

![](images/level6_01.png)

そして、Images.xcassetsに画像を追加します。

![](images/level6_02.png)

追加したUIImageViewに画像をドラッグ＆ドロップします。

![](images/level6_03.png)

完成です！

## 6.パラパラアニメの作成

UIImageViewには複数の画像を連続して切り替えることでパラパラアニメのように表示する機能があります．

```objective-c

- (void)viewDidLoad
{
    [super viewDidLoad];
 
    CGRect rect = CGRectMake(0, 0, 128, 128);
    UIImageView *imageView = [[UIImageView alloc]initWithFrame:rect];
    imageView.image = [UIImage imageNamed:@"image01.png"];
    [self.view addSubview:imageView];
 
    // アニメーション用画像を配列にセット
    NSMutableArray *imageList = [NSMutableArray array];
    for (NSInteger i = 1; i < 4; i++) {
        NSString *imagePath = [NSString stringWithFormat:@"image%02d.png", i];
        UIImage *img = [UIImage imageNamed:imagePath];
        [imageList addObject:img];
    }
 
    // アニメーション用画像をセット
    imageView.animationImages = imageList;
     
    // アニメーションの速度
    imageView.animationDuration = 0.5;
     
    // アニメーションのリピート回数
    imageView.animationRepeatCount = 1;
 
    // アニメーション実行
    [imageView startAnimating];
}

```


## 7.NSTimerを使ったアニメーションの作成

時間を指定して処理をする場合はNSTimerを使う

```objective-c

@interface ViewController ()
@property (weak, nonatomic) IBOutlet UIImageView *image;

@end

@implementation ViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    
    [NSTimer
     scheduledTimerWithTimeInterval:0.1
     target:self
     selector:@selector(doNext:)
     userInfo:nil
     repeats:YES];
    
}

- (void)doNext:(NSTimer *)timer{
    float posY = _image.center.y;
    posY += 5;
    
    _image.center = CGPointMake(_image.center.x, posY);
}

```

## 8.ボタンの配置（UIButton）

UIButtonクラスは、ボタンを管理するクラスです。

イベントの発生によく使われます。

①UIButtonを追加する

![](images/level6_04.png)

②変更するUILabelを追加する

![](images/level6_05.png)

③プログラムに部品を接続する

![](images/level6_06.png)

④出来た！

![](images/level6_07.png)

```objective-c

//生成
UIButton *btn = [UIButton buttonWithType:ボタンタイプ名];
btn.frame = CGRectMake(0, 0, 50, 30);

```

## 9.テキストフィールドの表示（UITextField）

UITextFieldクラスは、テキストフィールドコントロールを管理するクラスです。
テキストフィールドコントロールはユーザから文字や数字の入力を受け付けたい時に使用します。

```objective-c

// 生成例
UITextField *tf = [[UITextField alloc] init];

// サイズを指定した生成例
UITextField *tf =
    [[UITextField alloc] initWithFrame:CGRectMake(10, 10, 200, 30)];

```


## 10.長い文字列の表示（UITextView）

UITextViewクラスは、複数行のテキスト表示をするテキストビューコントローラを管理するクラスです。

```objective-c

// 生成例
UITextView *tv = [[UITextView alloc] init];

// サイズを指定した生成例
UITextView *tv = [[UITextView alloc] initWithFrame:CGRectMake(0, 0, 200, 200)];

```


## 11.オン、オフのスイッチ（UISwitch）

switchをchangeSwitchにIBOutletとして接続
switchをswitchにactionとして接続

こんな感じ

![](images/level6_08.png)

```objective-c

#import "ButtonViewController.h"

@interface ButtonViewController ()

@property (weak, nonatomic) IBOutlet UILabel *label;
@property (weak, nonatomic) IBOutlet UISwitch *changeSwitch;
@end

@implementation ButtonViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

- (IBAction)switch:(id)sender {
    if(_changeSwitch.on == 0){
        _label.text = @"aaaaaa";
    }else{
        _label.text = @"bbbbbb";
    }
}


```

## 12.スライダーの作成（UISlider）

sliderをIBOutlet接続でchangeSliderに接続する
sliderをIBAction接続でchangeに接続する

![](images/level6_09.png)

```objective-c

#import "ButtonViewController.h"

@interface ButtonViewController ()

@property (weak, nonatomic) IBOutlet UILabel *label;
@property (weak, nonatomic) IBOutlet UISlider *changeSlider;
@end

@implementation ButtonViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}

- (IBAction)change:(id)sender {
    NSLog(@"value:%f", _changeSlider.value);
}

```

## 13.日付の値を設定（UIDatePicker）

UIDatePickerをIBOutlet接続でdatedateに接続

UIDatePickerをIBAction接続でchangeDateに接続

![](images/level6_10.png)

```objective-c

#import "ButtonViewController.h"

@interface ButtonViewController ()

@property (weak, nonatomic) IBOutlet UIDatePicker *datedate;

@end

@implementation ButtonViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
}

- (void)didReceiveMemoryWarning {
    [super didReceiveMemoryWarning];
    // Dispose of any resources that can be recreated.
}


- (IBAction)changeDate:(id)sender {
    
    UIDatePicker* myPicker = _datedate;
    
    NSDateFormatter *df = [[NSDateFormatter alloc]init];
    
    df.dateFormat = @"yyyy/MM/dd HH:mm";
    
    NSLog(@"%@", [df stringFromDate:myPicker.date]);
}


```

## 14.警告画面の表示（UIAlertController）

```objective-c

- (void)challengeUIActionSheet{
    
    UIAlertController *alertController = [UIAlertController alertControllerWithTitle:@"UIAlertControllerStyle.Alert"
                                                                             message:@"iOS8"
                                                                      preferredStyle:UIAlertControllerStyleAlert];
    
    [alertController addAction:[UIAlertAction actionWithTitle:@"はい"
                                                        style:UIAlertActionStyleDefault
                                                      handler:^(UIAlertAction *action) {[self otherButtonPushed];}]];
    
    [alertController addAction:[UIAlertAction actionWithTitle:@"いいえ"
                                                        style:UIAlertActionStyleDefault
                                                      handler:^(UIAlertAction *action) {[self cancelButtonPushed];}]];
    
    [self presentViewController:alertController
                       animated:YES
                     completion:nil];
    
}

- (void)cancelButtonPushed {}
- (void)otherButtonPushed {}

```