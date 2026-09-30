# プラグイン「UkagakaGhostMessenager」
## これなに
![「UkagakaGhostMessenager」のスクリーンショット](https://github.com/user-attachments/assets/02820dac-eea4-4591-ad5e-dde4f79e1ee2)
* 起動していないゴーストからも連絡が来るかもしれない！というプラグインです。
  * ゴースト側で対応されている場合に限ります。
  * 連絡の受信が行われるのはベースウェア＆プラグイン起動中のみです。
* [導入後、ファイアウォールからugm_server.exeの動作を許可するかどうか聞かれる場合があります](./HowToUse#%E3%82%B4%E3%83%BC%E3%82%B9%E3%83%88%E4%BD%BF%E7%94%A8%E8%80%85%E5%90%91%E3%81%91)

## ダウンロード
* [こちらからどうぞ。](../releases/latest/download/UkagakaGhostMessenger.nar)

## バージョン2.x系への移行（2026/10/01）
2.0.0で、プラグインの中身を作り直しました（akariを使わず、YAYAだけで動くようにしました）。

<details>
<summary>移行の手順と、主な変更点</summary>

### 移行の手順（1.x系の受信履歴や予約を引き継ぐ場合）
1. [1.0.5](../releases/tag/1.0.5)をインストールし、SSPを一度起動する
   * 1.0.4からは、ネットワーク更新でも1.0.5になります
2. [2.0.0以降（最新版）](../releases/latest/download/UkagakaGhostMessenger.nar)を上書きでインストールする
   * 1.x系から2.0.0以降へは、ネットワーク更新では上がりません。こちらからダウンロードしてください

* 移行の結果は、UGMからのメッセージ（差出人「システム通知」）でお知らせします
* 1.0.5を経ずに2.0.0以降を入れた場合は、引き継げなかったことをお知らせします
  * その場合は、1.0.5をインストールしてSSPを一度起動してから、2.0.0以降を入れ直してください
* 1.x系は、GitHubのmainブランチに残しています

### ゴースト使用者向けの主な変更点
* 本文に添付した画像が表示されない不具合を修正しました（受信済みの履歴も直ります）
* 長いメッセージで、吹き出しとアイコンの位置がずれる不具合を修正しました
* 「:ampm:」が常に「午前」になる不具合を修正しました
* ugm_config.txtの`akari_log`の設定を廃止しました
* プラグインのライセンス（MIT）を定めました

### ゴースト制作者向けの主な変更点
いずれも、[仕様書](./Specification)どおりの動作に直したものです。
* [Enable](./Specification#Enable)を省略すると、取り消し扱いになっていたのを修正しました（省略時は有効）
* [OnUkagakaGhostMessenger_Cancel](./Specification#OnUkagakaGhostMessenger_Cancel)で、[OnUkagakaGhostMessenger_SendComplete](./Specification#OnUkagakaGhostMessenger_SendComplete)を返すようにしました
* 取り消し（Cancel、Enable=0）で、条件を満たして受信を待っているメッセージも取り消すようにしました
* 送信時の指定（`--キー=値`）の値に`=`を含むと、2つ目の`=`より後ろが捨てられていたのを修正しました
* 条件の判定を修正しました
  * Time_During：10時台以前の時刻を正しく比べられていなかった
  * Ghost_IsInAddressBook：仕様書の書き方（ゴースト名だけ）では達成されなかった
  * Ghost_Exists、Ghost_NotExists：インストール済みのゴーストを正しく照合できていなかった
  * Ghost_Triggered：トリガーを立てたゴースト名を指定すると、達成されなかった
  * Message_IsNotRead：常に達成されていた
  * Message_IsRead、Message_IsNotRead：何度か受信したメッセージは、最後に受信したもので判定するようにした
  * Message_Read：別のゴーストの受信記録を見ていた
* ゴースト名は、[差し替え](./Specification#差し替え対象のシステム予約字)の前・後どちらの形で書いても、同じゴーストとして扱うようにしました
* [OnUkagakaGhostMessenger_Request](./Specification#OnUkagakaGhostMessenger_Request)でゴースト名を省略すると、記号や空白を含む名前の履歴が見つからなかったのを修正しました
* 能動条件は1つのメッセージに1つまで、という制限を[仕様書](./Specification#能動条件と受動条件)に明記しました（動作は1.x系と同じです）
* Ugm_IsRunningは、[実装を見送った仕様](./Specification#実装を見送った仕様)に移しました

</details>

## ドキュメント
* [説明書(ユーザ向け)](./HowToUse#ゴースト使用者向け)
* [説明書(デベ向け)](./HowToUse#ゴースト制作者向け)
* [仕様書](./Specification)

## サポートゴースト
* [配布所](https://github.com/lost-nd-xxx/UGMNavigator_Umechan/wiki)
