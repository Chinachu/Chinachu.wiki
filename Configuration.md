## 設定ファイル
* config.json
* rules.json

上記ファイルが存在しない場合は、_hoge_.sample.jsonから**コピー**してください。

### config.json
キー           |種類       |デフォルト値|必須  |説明
---------------|-----------|------------|------|-----
recordedDir    |string     |            |yes   |録画保存先の相対またはフルパス
temporaryDir   |string     |            |yes   |一時保存先の相対またはフルパス
wuiUsers       |array      |            |no    |WUI/APIにBASIC認証を有効にする場合に設定 [[Configuration/wuiUsers]]
wuiPort        |number     |            |yes   |WUI/APIを動作させるポート番号
wuiHost        |string,null|"::"        |no    |WUI/APIを動作させるホスト名
wuiTlsKeyPath  |string,null|(null)      |no    |WUI/APIに設定するTLS秘密鍵への相対またはフルパス
wuiTlsCertPath |string,null|(null)      |no    |WUI/APIに設定するTLS証明書への相対またはフルパス
wuiPreviewer   |boolean    |(false)     |no    |WUI/APIでのプレビュー機能を許可する
wuiStreamer    |boolean    |(false)     |no    |WUI/APIでのストリーミング機能を許可する
wuiFiler       |boolean    |(false)     |no    |WUI/APIでのファイル操作を許可する
wuiConfigurator|boolean    |(false)     |no    |WUI/APIでの設定変更を許可する
nodejsPath     |string     |            |yes   |通常は**./.nave/node**で固定
epgdumpPath    |string     |            |yes   |通常は**./.epgdump/epgdump**で固定
recordedFormat |string     |            |yes   |[[Configuration/recordedFormat]]
tuners         |array      |            |yes   |[[Configuration/tuners]]
channels       |array      |            |yes   |[[Configuration/channels]]
operTweeter    |boolean    |(false)     |no    |[[Configuration/operTweeter]]
operTweeterAuth|object     |            |no    |[[Configuration/operTweeter]]
operTweeterFormat|object   |            |no    |[[Configuration/operTweeter]]

### rules.json
配列として次のプロパティのあるオブジェクトを無制限に指定することができます

キー           |種類       |例              |説明
---------------|-----------|----------------|-----
types          |array      |["GR", "BS"]    |放送波のタイプ。"GR", "BS", "CS", "EX"の中から指定する
categories     |array      |["anime"]       |カテゴリー(=ジャンル)。[[Misc/List_of_Categories]]
channels       |array      |["20", "BS_211"]|チャンネル。チャンネルキーまたはチャンネルIDで指定する
ignore_channels|array      |["26", "BS_101"]|無視するチャンネル。