## 設定ファイル
* config.json
* rules.json

上記ファイルが存在しない場合は、_hoge_.sample.jsonから**コピー**してください。

## 注意
* **Operatorを起動する前に**、**必ず**`config.json`の`tuners`の設定を確認してください。
* `rules.json`のサンプルルールを残したままOperatorを起動すると、アニメジャンルの録画が大量に開始されます。`[]`と設定するとルールを空にできます。ルールはWUIかCLIから追加できます。
* **ケツカンマはエラーになります**。設定ファイルは**正しいJSONフォーマット**にしてください。
* JSONフォーマットのチェックはこちら http://jsonlint.com/
* **PT2などの頻繁な制御に耐えられないデバイスはデフォルト設定のままでは正常に録画できません。** `operRecCmdSpan` プロパティ等を調節してください。
* **おそらくPT2はデフォルト設定のままでは正常に録画できません。** `operRecCmdSpan` プロパティ等で `1000` 以上で調節してください。大事なことなので二度書きました。
* 不要なBS/CSチャンネル等は追加しないでください。メモリーやCPU時間を無駄に浪費し動作を不安定にします。

### config.json
プロパティ      |種類       |デフォルト値|必須  |説明
---------------|-----------|------------|------|-----
recordedDir    |string     |            |**yes**|録画保存先の相対またはフルパス
temporaryDir   |string     |            |**yes**|一時保存先の相対またはフルパス
wuiPort        |number     |10772       |**yes**|WUI/APIを動作させるポート番号
recordedFormat |string     |            |**yes**|[[Configuration/recordedFormat]]
recordedCommand|string     |            |no     |[[Configuration/recordedCommand]]
tuners         |array      |            |**yes**|[[Configuration/tuners]]
channels       |array      |            |**yes**|[[Configuration/channels]]
wuiUsers       |array      |            |no    |WUI/APIにBASIC認証を有効にする場合に設定 [[Configuration/wuiUsers]]
wuiAllowCountries|array    |[]          |no    |["JP"]等と設定することで接続元IPの国を制限する
wuiHost        |string,null|"::"        |no    |WUI/APIを動作させるホスト名
wuiTlsKeyPath  |string,null|(null)      |no    |WUI/APIに設定するTLS秘密鍵への相対またはフルパス
wuiTlsCertPath |string,null|(null)      |no    |WUI/APIに設定するTLS証明書への相対またはフルパス
wuiOpenServer  |boolean    |(false)     |no    |LAN用の無認証サーバーを使う
wuiOpenPort    |number     |20772       |no    |無認証サーバーのポート
wuiXFF         |boolean    |(false)     |no    |信頼できるリバースプロクシ下でXFFヘッダ利用を有効にする
wuiPreviewer   |boolean    |(false)     |no    |WUI/APIでのプレビュー機能を許可する
wuiStreamer    |boolean    |(false)     |no    |WUI/APIでのストリーミング機能を許可する
wuiFiler       |boolean    |(false)     |no    |WUI/APIでのファイル操作を許可する
wuiConfigurator|boolean    |(false)     |no    |WUI/APIでの設定変更を許可する
operTweeter    |boolean    |(false)     |no    |[[Configuration/operTweeter]]
operTweeterAuth|object     |            |no    |[[Configuration/operTweeter]]
operTweeterFormat|object   |            |no    |[[Configuration/operTweeter]]
operSchedulerProcessTime|number|1200000(20分)|no|Scheduler(EPG再取得)にかかる見込み時間(ミリ秒)
operSchedulerIntervalTime|number|3600000(1時間)|no|Scheduler(EPG再取得)を実行する間隔(ミリ秒)
operSchedulerSleepStartHour|number|1(1時から)|no|Scheduler(EPG再取得)休止開始時間(時)
operSchedulerSleepEndHour|number|5(5時まで) |no|Scheduler(EPG再取得)休止終了時間(時)
schedulerEpgRecordTime|number|60(60秒間)|no    |EPG取得時間(秒)
operRecPrepTime|number     |60000(1分)  |no    |録画開始の待機時間(ミリ秒)
operRecOffsetStart|number  |5000(5秒)   |no    |録画開始の余裕時間(ミリ秒)
operRecOffsetEnd|number    |-8000(-8秒) |no    |録画終了の余裕時間(ミリ秒)
operRecCmdSpan|number      |0           |no    |チューナーへの録画コマンドを実行する間隔をあける(ミリ秒)

### rules.json
配列として次のプロパティのあるオブジェクトを無制限に指定することができます

プロパティ           |種類       |例                     |説明
--------------------|-----------|-----------------------|-----
types               |array      |["GR", "BS"]           |放送波のタイプ。"GR", "BS", "CS", "EX"の中から指定する
categories          |array      |["anime"]              |カテゴリー(=ジャンル)。[[Misc/List_of_Categories]]
channels            |array      |["20", "BS_211"]       |チャンネル。チャンネルキーまたはチャンネルIDで指定する
ignore_channels     |array      |["26", "BS_101"]       |無視するチャンネル。
reserve_flags       |array      |["新"]                 |フラグ。新、終、再など。一部の放送波では非対応
ignore_flags        |array      |["再"]                 |無視するフラグ。
hour                |object     |{"start":22,"end":4}   |時間帯指定。
duration            |object     |{"min":600,"max":10801}|長さ指定。(秒数)
reserve_titles      |array      |["アクセル", "俺の妹"] |タイトル。(部分一致)
ignore_titles       |array      |["ＡＫＢ"]             |無視するタイトル。
reserve_descriptions|array      |["視聴年齢制限"]       |説明文。(部分一致)
ignore_descriptions |array      |["岩尾"]               |無視する説明文。