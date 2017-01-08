## [config.json](Gamma-Configuration) / recordedFormat
録画ファイル名のフォーマット。`/`でディレクトリを掘ることができます。

### マクロ一覧

マクロ           | 説明
----------------|-----
`<date:>`       | [dateFormat()](https://github.com/felixge/node-dateformat#mask-options)。 例: `<date:yymmdd-HHMM>`
`<id>`          | 番組ID
`<type>`        | 放送波
`<channel>`     | 物理チャンネル
`<channel-id>`  | チャンネルID
`<channel-sid>` | サービスID
`<channel-name>`| サービス名
`<title>`       | 番組タイトル
`<fulltitle>`   | 完全なタイトル
`<subtitle>`    | サブタイトル
`<episode>`     | 話数
`<episode:>`    | 話数 (先頭0埋め) 例: `<episode:2>`
`<category>`    | ジャンル
