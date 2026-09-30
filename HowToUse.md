# UkagakaGhostMessenger 説明書

# ゴースト使用者向け
* UGM導入後、ファイアウォールから「ugm_server.exe」の動作を許可するかどうか聞かれる場合があります
![image](https://github.com/user-attachments/assets/f8e567b3-10c6-4fac-a7c0-20a48817e0c7)
  * 「ugm_server.exe」は、受信履歴のページ（ブラウザで開くページ）を表示するためのアプリです
    * プラグインが動いている間だけ起動し、プラグインを無効にしたりSSPを終了したりすると、自動で終了します
    * プラグインが動いていないときにページを開けてしまうと、既読を付けられないなどの問題が起きるため、このようにしています
  * 深刻な不具合などの無いように気を付けますが、何か不利益があっても補償はできない、ということをご理解の上で許可してください
  * 許可しなかった場合、メッセージ受信履歴を閲覧できなくなります
  * 「ugm_server.exe」を有効にしていない状態でも、プラグイン自体が有効であれば、メッセージ受信のみ動作します

* UGM起動直後の数秒間だけ、マウスカーソルが砂時計状態になります
  * ugm_server.exeの起動によるもので、仕様です

* 以下のどれかの状態に当てはまる時、メッセージの送受信は行われません
  * ベースウェアが起動中でない
  * UGMが未インストール
  * UGMが無効化されている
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
* スクリプト作成には[UGM補助ゴースト](https://github.com/lost-nd-xxx/UGMNavigator_Umechan/wiki)を使うと便利です
  * 必須ではありません

* この説明書の里々の記述例で`【タブ】`と書いた部分は、タブ文字に置き換えてください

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

### 里々での記述例（あっさり版）
	＊OnUkagakaGhostMessenger_Ringing
	：何か鳴ってるね～

### 里々での記述例（もりもり版）
	＊OnUkagakaGhostMessenger_Ringing
	＄UGMで何か鳴ってる_内容【タブ】（loop,UGMで何か鳴ってる_情報格納ループ,（Rの数））
	＞自分の特定のメッセージが鳴った【タブ】（vncall,count,UGMで何か鳴ってる_内容,UGMで何か鳴ってる_判定したい内容１）>0
	＞自分のメッセージが鳴った【タブ】（vncall,count,UGMで何か鳴ってる_内容,UGMで何か鳴ってる_判定したい内容２）>0
	：何か鳴ってるね～

	＊自分の特定のメッセージが鳴った
	：あっ　さっき私の送ったのが届いたね！

	＊自分のメッセージが鳴った
	：あっ　もしかして私が送ったやつかな？

	＠UGMで何か鳴ってる_判定したい内容１
	（バイト値,2）ゴースト名（バイト値,1）送信者名※未設定の場合ゴースト名と同じ（バイト値,1）メッセージ識別子（バイト値,2）
	＃追加情報（EventReference）を設定している場合はそれも考慮する

	＠UGMで何か鳴ってる_判定したい内容２
	（バイト値,2）ゴースト名（バイト値,1）送信者名※未設定の場合ゴースト名と同じ（バイト値,1）

	＃↓ここから下は基本的に改変不要↓
	＠UGMで何か鳴ってる_情報格納ループ
	（バイト値,2）（Ｒ（UGMで何か鳴ってる_情報格納ループカウンタ））（バイト値,2）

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
  * [UGMから届くイベント](#UGMから届くイベント)のうち、デフォルトスクリプトのあるものに対し、適宜さくらスクリプト`\C\e`を返す

### UGMから届くイベント
* プラグインの動作やユーザによる操作で発生するもの（デフォルトスクリプトあり）
  * OnPluginExec
    * メッセージの受信時の通知、通知のクリック、プラグインのメニューから一覧を開いたときに、この名前で届く
    * Reference0：`Version=UkagakaGhostMessenger/バージョン`
    * Reference1：`From=UkagakaGhostMessenger`（UGMからのものかどうかは、これで判定する）
    * Reference2：`Script=デフォルトスクリプト`
    * Reference3：`Event=元のイベント名`（受信時の通知は`OnSecondChange`、通知のクリックは`OnTrayBalloonClick`、メニューは`OnMenuExec`）
    * Reference4以降：元のイベントのReference
  * OnUkagakaGhostMessenger_SendToPlugin
    * 受信履歴のページで操作したとき（既読を付ける、履歴を削除するなど）に届く（Referenceは無し）
    * ページからの操作は、ゴーストを経由してプラグインに届けている
* ゴーストの動作で発生するもの（デフォルトスクリプトなし）
  * OnUkagakaGhostMessenger_Response
  * OnUkagakaGhostMessenger_Ringing
  * OnUkagakaGhostMessenger_SendComplete
  * OnUkagakaGhostMessenger_SendFailure

### `\t`と`\C\e`の違い
* `\t`：プラグインによる割り込み中断が、まったく行われない
  * 作者の意図しないスクリプトを、プラグインによって喋らされることが無い
* `\C\e`：見た目の上ではほとんど何も起きないが、厳密にはゴーストが`\C\e`を喋ることになる
* どちらの場合も、プラグインの用意するさくらスクリプトを喋ることが前提の動作は行われない
  * 受信時の通知：メッセージは受信履歴に残るが、トレイ通知は出ず、OnUkagakaGhostMessenger_Ringingも次の通知まで届かない
  * 通知のクリックやメニュー：受信履歴のページが開かない
  * OnUkagakaGhostMessenger_SendToPlugin：ページでの操作（既読を付ける、履歴を削除するなど）がプラグインに届かない

### 里々での記述例（【推奨】\tを入れる版）
	＊中断されたくないイベント
	：\tこのトークを喋っている間は、プラグインによって割り込み中断されません。
	＃\tを入れる例
	＃効果が続くのは\eが来るまでです。
	＃選択肢のジャンプ先などでは\tを再度記述する必要があります。

### 里々での記述例（\C\eを返す版）
	＊OnPluginExec
	＞UGMからのイベント【タブ】（compare，（R1），From=UkagakaGhostMessenger）
	
	＊UGMからのイベント
	＞何もしないをする【タブ】（中断不可フラグ）==1
	
	＊何もしないをする
	＄スクリプトの一番頭【タブ】\C\e
	：φ（UGMのスクリプトを止めましたφ）
	＃\C\eを返す例
	＃UGMからのイベントで、変数「中断不可フラグ」の中身が1の時のみ無反応になります
	＃何も返さなかった時は、デフォルトスクリプトが実行されます
	＃本文（：の行）が無いと、里々は何も返さないので、表示されない文を本文に置いています
	＃（スクリプトは最初の\eで終わるので、本文は表示されません）

----

# その他

## 不具合やエラーが出たら
### セキュリティソフトに各種ファイルが弾かれていないかどうか
* `yaya.dll`、`ugm_server.exe`が特に弾かれやすいかもしれません。
* プラグインのフォルダや上記のファイルを除外設定するなどしてみてください。

### ブラウザの拡張機能と干渉していないかどうか
* localhostのウェブページを書き換えるような動作をするものとは特に相性が悪いです。
#### 相性の悪いものの例
* [Novel Speech](https://chromewebstore.google.com/detail/novel-speech/pfgfmacedbcmpaeappacgggabelhebah)
  * UGMの使用中はこの拡張機能を無効化すると問題を回避できます
  * 以下の手順で共存させることもできます
    * ① ブラウザ側の拡張機能の設定の「サイトへのアクセス」の「`*://localhost/*`」を不許可にする
    * ② 拡張機能側の設定の「音声合成エンジン」を「ブラウザ」か「棒読みちゃん」に設定する
      * VOICEVOXやCOEIROINKの音声を使いたい場合は棒読みちゃんを経由する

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
* このファイル内の`//server_log,server_log.txt`の行頭の`//`を消して上書き保存し、プラグインを再起動すると、動作ログ（`server_log.txt`）が出力されます。
  * ログの詳しい内容は[うまく動かないとき（server_log,ファイル名）](#うまく動かないときserver_logファイル名)を参照してください。
  * 1.x系にあった`akari_log`の設定は、2.0.0で廃止しました。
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
  * 画像は`【SSPのプラグインフォルダ】\UkagakaGhostMessenger\localweb\html\res\image\<ゴースト名の冒頭(上限は半角40字)>_<被り除け文字列>\`に保存されています。
  * 表示に必要な画像が削除された場合、履歴の表示が不格好になります。

----

## 受信履歴を直に閲覧できない
* ベースウェア起動中＆UGM有効化中であるとき以外は受信履歴を閲覧できません
  * ugm_server.exeはssp.exeが起動していない場合、すぐに終了します
  * 左上ボタンから保存したhtmlファイルではない内部htmlを直接開いても、正常に動作しません

----

## ugm_config.txt の設定
プラグインフォルダにある「ugm_config.txt」を書き換えると、次の設定を変更できます。\
※プラグインを再起動するまで設定は反映されません。\
プラグインエクスプローラから、UGMを右クリックし、無効にした後有効に戻してください。

### ローカルホストのポート番号（localhost_number,数値）
UGMの使用するポート番号を変更できます（デフォルト：8000）。\
以下の場合などにご活用ください。
* UGM以外のツールを使おうとしてUGMのページが開かれてしまった
* UGMのページを開こうとして関係ないツールのページが開かれてしまった

### メッセージの受信条件を照合する間隔（check_interval,数値）
メッセージの受信条件を照合する間隔を、秒単位で指定できます（デフォルト：1）。\
対応ゴーストが多く、メッセージが大量に予約されている場合に値を大きくすると、処理の負荷を軽減できます。

### うまく動かないとき（server_log,ファイル名）
受信履歴のページが開かない、ポート番号を変えたのに反映されない、といったときは、ugm_server.exeの動作ログで原因を確かめられます。
1. 「ugm_config.txt」の`//server_log,server_log.txt`の行頭の`//`を消して、保存する
2. プラグインを再起動する
3. プラグインフォルダに作られる`server_log.txt`を開いて、中身を確かめる

ログには、次のようなことが記録されます。
* 実際に使われたポート番号（無効な番号を指定したときは、8000番に戻したこと）
* ほかのアプリがポートを使っているなどで、ページを表示するためのサーバーを起動できなかったこと
* サーバーを終了したことと、その理由

※記録されるのは、ugm_server.exe（受信履歴のページの表示）の動作だけです。メッセージの受信の動作は記録されません。\
ログを書き出している間は、ファイルに追記され続けます。調べ終わったら、行頭に`//`を戻してプラグインを再起動すると、書き出しが止まります。`server_log.txt`は、不要になったら消してもかまいません。

----

## 変更する予定のある仕様
[修正困難と判断したものは移動しました](#現状では修正の難しい仕様)

----

## 現状では修正の難しい仕様
開発者の技術力の限界などが主な原因です\
よい方法があればpull requestなどお待ちしております
* [ゴースト名を扱う時、「ghost name」＆「ghost_name」などの酷似した組み合わせを区別できない](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/issues/9)
  * メッセージ発動条件においての場合です。メッセージ送信元のゴースト名は正しく保持されます。
* [ベースウェアとプラグインの未起動中には受信条件が達成されない](https://github.com/lost-nd-xxx/UkagakaGhostMessenger/issues/10)
  * 構想していた仕様は、仕様書の[実装を見送った仕様](./Specification#実装を見送った仕様)にまとめています。

----