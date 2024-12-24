# UkagakaGhostMessenger 説明書

## 目次
- [ゴースト使用者向け](#ゴースト使用者向け)
  - [メッセージを受信する](#メッセージを受信する)
  - [受信したメッセージの履歴を読む](#受信したメッセージの履歴を読む)
  - [通知を非表示にする(受信は続けたい時)](#通知を非表示にする受信は続けたい時)
  - [受信済みメッセージを保存する](#受信済みメッセージを保存する)
  - [送信者一覧の表示設定を変える](#送信者一覧の表示設定を変える)
  - [メッセージをブロックする](#メッセージをブロックする)
  - [メッセージを削除する](#メッセージを削除する)
  - [連絡先を削除する](#連絡先を削除する)
- [ゴースト制作者向け](#ゴースト制作者向け)
  - [メッセージを送信する](#メッセージを送信する)
  - [送信が成功したか判定する](#送信が成功したか判定する)
  - [送信予約を取り消す(単体)](#送信予約を取り消す単体)
  - [送信予約を取り消す(全部)](#送信予約を取り消す全部)
  - [ユーザがメッセージを受信したときに反応する](#ユーザがメッセージを受信したときに反応する)
  - [メッセージの状態を調べる](#メッセージの状態を調べる)
  - [メッセージの発動に影響するトリガーを引く](#メッセージの発動に影響するトリガーを引く)
  - [トリガーを引かれたらメッセージを発動させる](#トリガーを引かれたらメッセージを発動させる)
  - [UGMから呼び出された場合に反応を変える](#UGMから呼び出された場合に反応を変える)
  - [UGMからのスクリプトでイベントを中断されたくない](#UGMからのスクリプトでイベントを中断されたくない)
- [その他](#その他)
  - [不具合やエラーが出たら](#不具合やエラーが出たら)
    - [セキュリティソフトに各種ファイルが弾かれていないかどうか](#セキュリティソフトに各種ファイルが弾かれていないかどうか)
    - [ネットワーク更新をする](#ネットワーク更新をする)
    - [SSPを最新版にする](#sspを最新版にする)
    - [PCを再起動する](#pcを再起動する)
    - [不具合報告をする](#不具合報告をする)
  - [受信した画像の保存場所](#受信した画像の保存場所)
  - [受信履歴を直に閲覧できない](#受信履歴を直に閲覧できない)
  - [ポート番号の変更について](#ポート番号の変更について)
  - [変更する予定のある仕様](#変更する予定のある仕様)

----

# ゴースト使用者向け
* UGM導入後、ファイアウォールから「ugm_server.exe」の動作を許可するかどうか聞かれる場合があります
![Windows11でのファイアウォールのダイアログ例](https://gist.github.com/user-attachments/assets/f575998f-f2e3-4d2b-9031-71aff5ef050e "Windows11でのファイアウォールのダイアログ例")
  * 「ugm_server.exe」はSSPと情報をやりとりできるようにするためのアプリです
  * 深刻な不具合などの無いように気を付けますが、何か不利益があっても補償はできない、ということをご理解の上で許可してください
  * 許可しなかった場合、メッセージ受信履歴を閲覧できなくなります
  * 「ugm_server.exe」を有効にしていない状態でも、プラグイン自体が有効であれば、メッセージ受信のみ動作します

* UGM起動直後の数秒間だけ、マウスカーソルが砂時計状態になります
  * ugm_server.exeの起動によるもので、仕様です

* 以下のどれかの状態に当てはまる時、メッセージの送受信は行われません
  * ベースウェアが起動中でない[※仕様追加予定あり](#変更する予定のある仕様)
  * UGMが未インストール
  * UGMが無効化されている[※仕様追加予定あり](#変更する予定のある仕様)
  * UGM非対応環境でゴーストが起動されている
    * 2024年8月時点では、SSPとWindows以外での動作は未確認です

* 1分間に20件以上メッセージを受信すると、60秒後までメッセージの受信が一時停止されます

----

## ファイアウォールの設定を後から変更する手順（Windows11＆Microsoft Defenderの場合）
1. [Windowsの設定画面を開く](ms-settings:)
2. 左部の「設定の検索」ボックスへ『Windows Defender ファイアウォール』と入力し、レンガの壁と地球のアイコンのものをクリック
3. 左部の「Windows Defender ファイアウォールを介したアプリまたは機能を許可」をクリック
4. リスト右上の「設定の変更(N)」をクリック
  * 管理者権限を求められる場合があります
5. リストの中から「ugm_server」を探す
6. 動作を許可するなら左部のチェックを入れる、許可しないならチェックを外す
  * 動作を許可する場合、「ugm_server」の右側の2つのチェックボックスの状態も確認してください
    * チェックボックスの外れているネットワークでは動作しません
7. ウインドウ下部の「OK」をクリック

----

## メッセージを受信する
1. UGMを導入し、有効にしておく
2. 対応ゴーストにメッセージを送信してもらう
  * UGM導入済みでも無効化されていると受信できません

----

## 受信したメッセージの履歴を読む
1. 表示された通知をクリックする
  * メッセージ送信者の個別ページが開きます
2. UGMを有効にした状態で、以下のどちらかを行う
  * 右クリックメニューから「プラグイン(P)」→「UkagakaGhostMessenger」をクリック
  * ゴーストエクスプローラの上部「種類(T)」を「プラグイン(P)」にし、「UkagakaGhostMessenger」をクリック

----

## 通知を非表示にする(受信は続けたい時)
1. UGMを有効にした状態で、以下のどれかを行う
  * 受信したメッセージの通知をクリックし、左上の「一覧へ移動」をクリック
  * 右クリックメニューから「プラグイン(P)」→「UkagakaGhostMessenger」をクリック
  * ゴーストエクスプローラの上部「種類(T)」を「プラグイン(P)」にし、「UkagakaGhostMessenger」をクリック
2. 左上の「通知:通常」をクリック
  * 状態は順繰りに変更され、一周すると元に戻ります
  * 文言が「通知:一時非表示」「通知:非表示」の場合は既に通知が非表示になっています
  * 「通知:一時非表示」は次回のUGM起動時に通常の状態に戻ります

----

## 受信済みメッセージを保存する
1. UGMを有効にした状態で、以下のどれかを行う
  * 受信したメッセージの通知をクリックする
  * 右クリックメニューから「プラグイン(P)」→「UkagakaGhostMessenger」をクリック
  * ゴーストエクスプローラの上部「種類(T)」を「プラグイン(P)」にし、「UkagakaGhostMessenger」をクリック
2. 保存したい送信者のページを開く
3. 左上の「保存する」をクリック
4. html形式のファイルがブラウザで設定された場所にダウンロードされます

----

## 送信者一覧の表示設定を変える
1. UGMを有効にした状態で、以下のどれかを行う
  * 受信したメッセージの通知をクリックし、左上の「一覧へ移動」をクリック
  * 右クリックメニューから「プラグイン(P)」→「UkagakaGhostMessenger」をクリック
  * ゴーストエクスプローラの上部「種類(T)」を「プラグイン(P)」にし、「UkagakaGhostMessenger」をクリック
2. 左上のろうとアイコンをクリックすると、表示状態が切り替わります
  * 状態は順繰りに変更され、一周すると元に戻ります

----

## メッセージをブロックする
1. UGMを有効にした状態で、以下のどれかを行う
  * 受信したメッセージの通知をクリックする
  * 右クリックメニューから「プラグイン(P)」→「UkagakaGhostMessenger」をクリック
  * ゴーストエクスプローラの上部「種類(T)」を「プラグイン(P)」にし、「UkagakaGhostMessenger」をクリック
2. ブロックしたい送信者のページを開く
3. 左上の「管理・設定」をクリック
4. 出てきたボタンの中の「ブロックする」をクリック

----

## メッセージを削除する
1. UGMを有効にした状態で、以下のどれかを行う
  * 受信したメッセージの通知をクリックする
  * 右クリックメニューから「プラグイン(P)」→「UkagakaGhostMessenger」をクリック
  * ゴーストエクスプローラの上部「種類(T)」を「プラグイン(P)」にし、「UkagakaGhostMessenger」をクリック
2. 削除したい送信者のページを開く
3. 左上の「管理・設定」をクリック
4. 出てきたボタンの中の「履歴削除」をクリック
  * 連絡先そのものは残ります

----

## 連絡先を削除する
1. UGMを有効にした状態で、以下のどれかを行う
  * 受信したメッセージの通知をクリックする
  * 右クリックメニューから「プラグイン(P)」→「UkagakaGhostMessenger」をクリック
  * ゴーストエクスプローラの上部「種類(T)」を「プラグイン(P)」にし、「UkagakaGhostMessenger」をクリック
2. 削除したい送信者のページを開く
3. 左上の「管理・設定」をクリック
4. 出てきたボタンの中の「連絡先削除」をクリック
  * メッセージごと消えます

----

# ゴースト制作者向け
* スクリプト作成には[UGM補助ゴースト](#https://github.com/lost-nd-xxx/UGMNavigator_Umechan/wiki)を使うと便利です
  * 必須ではありません

* 以下のどれかの状態に当てはまる時、メッセージの送受信は行われません
  * ベースウェアが起動中でない
  * UGMが未インストール
  * UGMが無効化されている
  * UGM非対応環境でゴーストが起動されている
    * 2024年8月時点では、SSPとWindows以外での動作は未確認です

----

## メッセージを送信する
1. [スクリプトを作る](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#OnUkagakaGhostMessenger_Send)
2. ゴーストにスクリプトを読ませる

----

## 送信が成功したか判定する
1. [OnUkagakaGhostMessenger_SendComplete](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#OnUkagakaGhostMessenger_SendComplete)および[OnUkagakaGhostMessenger_SendFailure](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#OnUkagakaGhostMessenger_SendFailure)をゴースト辞書に記述する

### 里々での記述例
	＊OnUkagakaGhostMessenger_SendComplete
	：UGMへのメッセージ（when，（compare，（R0），send），送信，取り消し）に成功しました。
	★送信者識別子
	\_?（R1）\_?
	★メッセージ識別子
	\_?（R2）\_?

	＊OnUkagakaGhostMessenger_SendFailure
	：UGMへのメッセージ送信に失敗しました。
	★送信者識別子
	\_?（R1）\_?
	★メッセージ識別子
	\_?（R2）\_?
	★理由
	（when，（count，（R0），ブロックされています）>0，ユーザにブロックされている，（R0））

----

## 送信予約を取り消す(単体)
1. 送信したメッセージと同じ[SenderId](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#senderid)と[MessageId](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#messageid)で、[OnUkagakaGhostMessenger_Send](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#onukagakaghostmessenger_send)の[Enable](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#enable)を0にしたスクリプトを作る
2. ゴーストにスクリプトを読ませる

### 里々での記述例
	＊メッセージの取り消し実行
	：UGMに送信予約したメッセージを取り消します。
	\![raiseplugin,6f0415e0-3c00-11ef-9a9c-0800200c9a66,OnUkagakaGhostMessenger_Send,--SenderId=【送信者識別子】,--MessageId=【メッセージ識別子】,--Enable=0]

----

## 送信予約を取り消す(全部)
1. [OnUkagakaGhostMessenger_Cancel](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#OnUkagakaGhostMessenger_Cancel)をゴースト辞書に記述する
  * 指定した送信者識別子の送信予約が全て取り消されます
  * 送信者識別子を省略すると、そのゴーストに属する全ての送信者のメッセージを取り消します

### 里々での記述例
	＊メッセージの取り消し実行
	：UGMに送信予約したメッセージをすべて取り消します。
	\![raiseplugin,6f0415e0-3c00-11ef-9a9c-0800200c9a66,OnUkagakaGhostMessenger_Cancel,【送信者識別子】]

----

## ユーザがメッセージを受信したときに反応する
1. [OnUkagakaGhostMessenger_Ringing](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#OnUkagakaGhostMessenger_Ringing)をゴースト辞書に記述する

### 里々での記述例
	＊OnUkagakaGhostMessenger_Ringing
	：UGMで何かを受信したみたいです。
	★送信元ゴースト名
	\_?（R0）\_?
	★送信者識別子
	\_?（R1）\_?
	★メッセージ識別子
	\_?（R2）\_?
	（when，（Rの数）<=3，追加情報は特にないです。，（for，3，（Rの数）-1，★追加情報\n\_?（R（C0））\_?\n））

----

## メッセージの状態を調べる
1. [スクリプトを作る](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#OnUkagakaGhostMessenger_Request)
2. [OnUkagakaGhostMessenger_Response](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#OnUkagakaGhostMessenger_Response)をゴースト辞書に記述する
3. ゴーストにスクリプトを読ませる

### 里々での記述例
	＊メッセージ状態の問い合わせ実行
	：UGMにメッセージの状態を問い合わせます。
	\![raiseplugin,6f0415e0-3c00-11ef-9a9c-0800200c9a66,OnUkagakaGhostMessenger_Request,【ゴースト名】,【送信者識別子】,【メッセージ識別子】]

	＊OnUkagakaGhostMessenger_Response
	：UGMからメッセージの状態問い合わせの返事が来ました。
	★ゴースト名
	\_?（R0）\_?
	★送信者識別子
	\_?（R1）\_?
	★メッセージ識別子
	\_?（R2）\_?
	★このメッセージ識別子の発生済み回数
	(再度の予約でリセットされる)
	（R3）
	★メッセージ発動時刻
	（when、（R4）==0、未発動、（R4））
	★メッセージ既読時刻
	（when、（R5）==0、未発動または未読、（R5））
	（when，（Rの数）>6，（for，6，（Rの数）-1，★ランダム選択の結果\n\_?（R（C0））\_?\n））

----

## メッセージの発動に影響するトリガーを引く
1. [スクリプトを作る](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#OnUkagakaGhostMessenger_Trigger)
2. ゴーストにスクリプトを読ませる

----

## トリガーを引かれたらメッセージを発動させる
1. 発動条件に[Ghost_Triggered（トリガーを引かれた）](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/wiki/Specification#Ghost_Triggered%E3%82%A4%E3%83%99%E3%83%B3%E3%83%88%E8%AD%98%E5%88%A5%E5%AD%90%E3%83%88%E3%83%AA%E3%82%AC%E3%83%BC%E3%82%92%E7%AB%8B%E3%81%A6%E3%81%A6%E3%81%8D%E3%81%9F%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E5%90%8D)を持ったメッセージを[送信する](#メッセージを送信する)
2. [発動のトリガーを引く、あるいは引かれるのを待つ](#メッセージの発動に影響するトリガーを引く)

----

## UGMから呼び出された場合に反応を変える
1. 辞書にOnGhostCalledを記述する
2. Reference1に`\\![notifyplugin,6f0415e0-3c00-11ef-9a9c-0800200c9a66,OnCallingGhost]`が含まれているかどうかで分岐する
  * 含まれていればUGMからの呼び出しです
  * どのゴーストから呼び出されるかは予測できません

### 里々での記述例
	＊OnGhostCalled
	＞UGMからの呼び出し【タブ】（vncall,count,R1,OnGhostCalled_UGM判定文字列）==1
	＞（R0）から呼び出し
	＞通常起動
	
	＊UGMからの呼び出し
	：UGM経由で呼び出されました。
	
	＠OnGhostCalled_UGM判定文字列
	\![notifyplugin,6f0415e0-3c00-11ef-9a9c-0800200c9a66,OnCallingGhost]

----

## UGMからのスクリプトでイベントを中断されたくない
* 以下のどちらかを行う
  * (推奨)ゴースト側の中断されたくないイベントにさくらスクリプト`\t`を入れる
  * プラグインのイベントでデフォルトスクリプトのあるものに対し、適宜さくらスクリプト`\C\e`を返す
    * ユーザによる操作で発生するイベント（デフォルトスクリプトあり）
      * OnUkagakaGhostMessenger_RaiseNotification
      * OnUkagakaGhostMessenger_SendToPlugin
      * OnUkagakaGhostMessenger_TrayBalloonClick
    * ゴーストの動作で発生するイベント（デフォルトスクリプトなし）
      * OnUkagakaGhostMessenger_Response
      * OnUkagakaGhostMessenger_Ringing
      * OnUkagakaGhostMessenger_SendComplete
      * OnUkagakaGhostMessenger_SendFailur

### 里々での記述例
	＊中断されたくないイベント
	：\tこのトークを喋っている間は、プラグインによって割り込み中断されません。
	＃\tを入れる例
	＃効果が続くのは\eが来るまでです。
	＃選択肢のジャンプ先などでは\tを再度記述する必要があります。

	＊OnUkagakaGhostMessenger_RaiseNotification
	＞何もしないをする【タブ】（中断不可フラグ）==1
	＄今回は喋らない【タブ】有効	
	＊何もしないをする
	＄スクリプトの一番頭【タブ】\C\e
	＃\C\eを返す例
	＃変数「中断不可フラグ」の中身が1の時のみ無反応になります

----

# その他

## 不具合やエラーが出たら
### セキュリティソフトに各種ファイルが弾かれていないかどうか
* `akari.dll`、`yaya.dll`、`ugm_server.exe`が特に弾かれやすいかもしれません。
* プラグインのフォルダや上記のファイルを除外設定するなどしてみてください。

### ネットワーク更新をする
* 配布用に梱包されたファイルは、最新の状態でないときもあります。
* プラグインエクスプローラから、UkagakaGhostMessengerを右クリックし、ネットワーク更新を実行してみてください。

### SSPを最新版にする
* SSPのバージョンが古いと、作者の想定したとおりに動作が行われないかもしれません。
1. キャラクターまたはタスクトレイアイコンを右クリック
2. 「機能(F)」→「本体更新をチェック(U)」を実行
3. 更新可能な場合、「はい(Y)」で更新実行

### PCを再起動する
* PCを再起動すると不具合が起こらなくなることがあります。

### 不具合報告をする
* プラグインのルートフォルダに`ugm_config.txt`というファイルがあります。
* このファイル内の`//server_log,server_log.txt`と`//akari_log,akari_log.txt`の行頭の`//`を消して上書き保存し、プラグインを再起動すると、動作ログが出力されます。
  * プラグインを再起動するには、以下のどちらかの方法を行ってください。
    * プラグインエクスプローラから、UGMを右クリックし、無効にした後有効に戻す
    * SSPを再起動する
* このログがあると、不具合の特定に役立ちます。
* 報告窓口は[GithHubのIssues](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/issues)か、[ウェブサイト](https://lnx.flop.jp/form/postmail.html)にあります。
  * GitHubのアカウントがない場合、ログのファイルは[ギガファイル便](https://gigafile.nu/)などから送ってください。

----

## 受信した画像の保存場所
* ゴーストから受信した画像は、履歴や連絡先を削除しても、プラグイン内に残ります。
* プラグインをアンインストールすると、全て消えます。
  * 受信履歴・受付済みの送信予約も全て消えます。
* 画像を手動で削除することもできます。
  * 画像は`【SSPのプラグインフォルダ】\UkagakaGhostMessenger\localweb\html\res\image\【ゴースト名】\`に保存されています。
  * 表示に必要な画像が削除された場合、履歴の表示が不格好になります。

----

## 受信履歴を直に閲覧できない
* ベースウェア起動中＆UGM有効化中であるとき以外は受信履歴を閲覧できません
  * ugm_server.exeはssp.exeが起動していない場合、すぐに終了します
  * 左上ボタンから保存したhtmlファイルではない内部htmlを直接開いても、正常に動作しません

----

## ポート番号の変更について
プラグインフォルダにある「ugm_config.txt」内、「localhost_number,数値」という行の数値を書き換えることで、UGMの使用するポート番号を変更できます。\
※プラグインを再起動するまで設定は反映されません。\
プラグインエクスプローラから、UGMを右クリックし、無効にした後有効に戻してください。

以下の場合などにご活用ください。
* UGM以外のツールを使おうとしてUGMのページが開かれてしまった
* UGMのページを開こうとして関係ないツールのページが開かれてしまった

----

## 変更する予定のある仕様
* ベースウェアとプラグインの未起動中には受信条件が達成されない
  * 未起動中に受信条件を達成するかどうか、選択できるようにします
* 1秒につき1件しかメッセージ受信の判定が行われない
  * 同時に複数件のメッセージを判定するようにします
  * 同時に複数件のメッセージが受信条件を達成した場合、「〇件の通知があります」のようにまとめられます

----