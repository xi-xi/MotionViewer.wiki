# How to install -インストール方法-
このプログラムのインストール方法(環境構築・ダウンロード方法・ビルドの通し方)から起動までをここに書いておきます．

## 1. 環境の構築
このプログラムはQt 5.5で動作を確認しています．
ちなみにこの原稿執筆時点の最新版(5.7)では **動作しない** ので注意してください

### 1.1. Qtのインストール
[ここ](http://www.qt.io/developers "qt")から適当にQtをダウンロードしてインストールしてください．
色々バージョンが有ると思いますが，Open Source版でOKです．
結構時間がかかると思いますが我慢してください

### 1.2. Qtコンポーネントの設定
通常のインストールをしたのであれば，ユーザーホーム以下にQtというディレクトリが作成されていると思います．
その中にMaintenanceTool.appがあるので起動してください．
おそらくユーザ登録的な画面が出ると思いますがSkipで飛ばします．
「コンポーネントの追加または削除」を選択し，「続き」を押します．
![コンポーネントの追加](./howtoinstallimg/addcom.png)

追加可能なコンポーネントの一覧が表示されます．
その中から「Qt5.5」の「clang 64-bit」を選択し，続きを押してください．
![コンポーネントの選択](./howtoinstallimg/selectver.png)

あとは更新ボタンを押せば自動でやってくれるはずです．
無事インストールが終われば環境構築終了です．
おめでとうございます!

## 2. プログラムのダウンロード
[ここ](https://github.com/xi-xi/MotionViewer)にアクセスしてください．
このドキュメントの上部にある「Code」リンクでもOKです．
ページ右上にある緑色の「Clone or download」ボタンを押し，zipをダウンロードしてください．
(もちろん，あなたがgitを使えるのであればcloneでもOkです)
![Clone or download](./howtoinstallimg/cloneorzip.png)

ファイルを適当なところに移動し，解凍してください．
無事プログラム(のソースコード)をダウンロードすることに成功しました!

## 3. プログラムの起動
### 3.1. Qt Creatorの起動
山程あるファイルの中から，「MotionViewer.pro」ファイルを探してダブルクリックしてください．
もし無事にQtがインストールできているのであれば．「Qt Creator」というIDE(統合開発環境: Visual Studioのようなもの)が起動するはずです．
幾つかある選択肢の中から，5.5系列のバージョンを選び，それ以外のバージョンのチェックを外してしまいましょう．
![Configure](./howtoinstallimg/qtcre.png)
右下の「Configure Project」を選択すると無事起動するはずです．
![Qt](./howtoinstallimg/qtcre2.png)

### 3.2. コンパイル
左上にある「MotionViewer」と書かれたフォルダ名を右クリックしましょう．
メニューの中にある「Rebuild」をクリックします．
しばらく時間はかかりますが，無事コンパイルが通るはずです．
![Rebuild](./howtoinstallimg/rebuild.png)

### 3.3. 起動
画面左下にある緑色の三角印(「Run」ボタン)を押してください．
![Run](./howtoinstallimg/run.png)

プログラムが無事起動するはずです．
![Application](./howtoinstallimg/app.png)
