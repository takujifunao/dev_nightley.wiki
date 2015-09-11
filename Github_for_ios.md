# Github for ios #

ソースコードの管理＆チケットの管理にはbitbucketを使用します。

## workflow ##


### １、開発開始 ###

* 各エンジニアは中央リポジトリを自分のローカルにclone

![スクリーンショット 2015-09-10 16.56.54.png](https://bitbucket.org/repo/4ra9Eo/images/164099990-%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202015-09-10%2016.56.54.png)

_________________________

### ２、Issueの作成 ###

* 随時改善点を追加する
* チケットのステータスを new【新規】で作成する

![スクリーンショット 2015-09-10 16.58.16.png](https://bitbucket.org/repo/4ra9Eo/images/3668028374-%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202015-09-10%2016.58.16.png)

_________________________
### ３、Issueの割り当て ###

* 毎週のMTG時に決定する
* チケットのアサインを決定する

![スクリーンショット 2015-09-10 17.00.12.png](https://bitbucket.org/repo/4ra9Eo/images/465910214-%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202015-09-10%2017.00.12.png)

_________________________
### ４、Branchの作成 ###

* 開発用のfeatureブランチを自分が機能を追加するバージョンのブランチからcheckout（[gitの操作はここで練習](http://www.backlog.jp/git-guide/)）
* チケットのステータスを open【開く】 に変更します。

![スクリーンショット 2015-09-10 16.59.36.png](https://bitbucket.org/repo/4ra9Eo/images/2147413465-%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202015-09-10%2016.59.36.png)
_________________________
### ５、Pull Requestを出す ###

* 開発を進めて確認して欲しい段階まで進んだらPull Request
* 他のユーザに、mergeしてもらう為のレビューをしてもらいたくなったタイミングでチケットのステータスを on hold【保留中】 に変更します。
* レビュワーはやり直しを命じる場合は、チケットのステータスを invalid【無効】に変更します。 

![スクリーンショット 2015-09-10 17.24.27.png](https://bitbucket.org/repo/4ra9Eo/images/470670360-%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202015-09-10%2017.24.27.png)

_________________________
### ６、Pull Requestがmergeされる ###

* レビューが終わり、Pull Requestがマージされたらチケットのステータスを resolved【解決済み】 に変更します。

![スクリーンショット 2015-09-10 18.20.50.png](https://bitbucket.org/repo/4ra9Eo/images/110714109-%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88%202015-09-10%2018.20.50.png)
_________________________
### ７、デプロイ ###

developブランチで動かして、無事に完成していたら、リリースブランチにマージ
申請作業を行う

無事、app storeへの申請が完了し、実際にリリースされた段階で
リリースブランチから、develop、masterにマージを行う。


## Branch_Name ##

### master ###
* 現在AppStoreで配布中の最新バージョンと常にイコール

### release ###
* リリース準備ができたらdevelopから分岐する。AppStoreでリリース申請通過後にリリース完了した時点でmasterとdevelopにマージする。
* リリース前にrelease上で変更があった場合は適宜develop featureにマージする。
* リリース後にタグを打つのを忘れずに。git tag -a v1.0.1 -m 'my version 1.0.1'

### develop ###
* 開発ブランチ。次期バージョンの要件を満たしたらreleaseブランチを作成する。

### feature ###
* developブランチから作成して、作業完了したらdevelopにマージする。

### hotfix ###
* AppStoreで配布中のバージョンで障害が発生した場合にmasterから作成する。AppStoreでリリース申請通過後にリリース完了した時点でmasterとdevelopに(必要であればrelease featureにも)マージする。

![git-model@2x.png](https://bitbucket.org/repo/4ra9Eo/images/2474730202-git-model@2x.png)



## iOSの場合の補足

* コンフリクトを避けるために、Storyboardを基本的に1画面（≒1 View Controller)の単位に分割する





## 参考URL

iOSアプリ開発のGit運用（ブランチ名の参考にしました）
http://blog.hika69.com/blog/2014/12/16/git-flow/


LINE iOSアプリ開発についてのご紹介（ワークフローの参考にしました）
http://developers.linecorp.com/blog/?p=2921


開発フロー研修 @ Wantedly（ワークフローの参考にしました）
http://qiita.com/awakia/items/c571e93e96a1ec28044f


Storyboardを1画面ごとに分割した話
http://blog.kishikawakatsumi.com/entry/20140730/1406686120