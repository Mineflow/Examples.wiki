# プレイヤーがサーバに参加したときにメッセージを送る

## ダウンロード
https://github.com/aieuo/MineflowExamples/blob/master/JoinMessage.json  

## 作り方
### レシピを作成する
`/mineflow recipe add`を実行してレシピを作成します  
![レシピ作成](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_1.png?raw=true)  

### プレイヤーにメッセージを送るアクションを追加する
レシピのメニューから`<アクションを編集する>` > `<アクションを追加する>` > `プレイヤー` > `チャット欄にメッセージを送る` ボタンを押しアクションを追加します  
![アクション追加1](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_0.png?raw=true)  

### サーバーに参加したときに反応するようにする
レシピのメニューから`トリガーを編集する` > `<トリガーを追加する>` > `イベント` と進み `プレイヤーがサーバーに参加した時`を追加します  
![トリガー追加](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_2.png?raw=true)  

### 完成!
これでサーバーに参加したときにこんにちはと表示されます  

***

### 送るメッセージを設定ファイルから変更できるようにしてみる
レシピのメニューから`<アクションを編集する>` > `<アクションを追加する>` > `スクリプト` > `設定ファイルを作成する` ボタンを押しアクションを追加します  
![トリガー追加](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_3.png?raw=true)  
  
追加したアクションを`移動させる`ボタンからチャット欄に送るアクションの上に移動させます
![トリガー追加](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_4.png?raw=true)  
  
追加している`チャット欄にメッセージを送信する`を編集し、送信するメッセージを`{config.message}`に変更します
![トリガー追加](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_10.png?raw=true)  
  
このままでも設定ファイルから読みこんで動きますが、設定ファイルの中にメッセージがないときにエラー文が送られるのでメッセージがない場合はメッセージを追加するようにします  

レシピに`スクリプト > もし～なら...する`を追加し、その条件に`スクリプト > not`を追加します  
更に`not`の条件に`スクリプト > 設定ファイルのデータが存在するか`を追加します  
![条件追加](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_5.png?raw=true)  
  
`もし～なら...する`のアクションに`スクリプト > 設定ファイルにデータをセットする`を追加し`key`にmessageを,`value`に初期値を入力します  
![アクション追加3](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_6.png?raw=true)  
  
`もし～なら...する`の移動させるボタンでチャット欄にメッセージを送るアクションの上に移動させます  
![トリガー追加](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_7.png?raw=true)  

完成:  
![トリガー追加](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_8.png?raw=true)  

一度サーバーに入るとこのような`mineflow/configs/JoinMessage.yml`が作成されます  
![トリガー追加](https://github.com/aieuo/images/blob/master/mineflow/jpn/JoinMessage_9.png?raw=true)  
このファイルの`こんにちは`の部分を書き換えてサーバーを再起動することで送るメッセージを変更できます  