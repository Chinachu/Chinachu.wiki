Chinachu WUI REST API Document

#### Document Contents:

  * **Requests & Responses**
      * [Base URL](#base)
      * [Request and Response Formats](#formats)
      * [Authentication](#authentication)
      * [Response Status Codes & Errors](#errors)
  * **Resources**
      * [/scheduler](#scheduler)
      * [/scheduler/force](#scheduler-force)
      * [/rules](#rules)
      * [/rules/:ruleNum](#rules-rule)
      * [/rules/:ruleNum/enable](#rules-rule-enable)
      * [/rules/:ruleNum/disable](#rules-rule-disable)
      * [/program/:programId](#program)
      * [/schedule](#schedule)
      * [/schedule/programs](#schedule-programs)
      * [/schedule/broadcasting](#schedule-broadcasting)
      * [/schedule/:channelId](#schedule-channel)
      * [/schedule/:channelId/programs](#schedule-channel-programs)
      * [/schedule/:channelId/broadcasting](#schedule-channel-broadcasting)
      * [/reserves](#reserves)
      * [/reserves/:programId](#reserves-program)
      * [/recording](#recording)
      * [/recording/:programId](#recording-program)
      * [/recording/:programId/preview](#recording-program-preview)
      * [/recording/:programId/watch](#recording-program-watch)
      * [/recorded](#recorded)
      * [/recorded/:programId](#recorded-program)
      * [/recorded/:programId/file](#recorded-program-file)
      * [/recorded/:programId/preview](#recorded-program-preview)
      * [/recorded/:programId/watch](#recorded-program-watch)
      * [/channel/:channelId/logo](#channel-channel-logo)

## Requests & Responses

### <a name="base"></a> Base URL

全てのREST APIは次のbase URLから始まります:

```
https?://host:port/api/
```

通信の内容を暗号化し、保護するには [wuiTlsKeyPath, wuiTlsKeyPathを設定](Configuration) してTLSを有効化してください

### <a name="formats"></a> Request and Response Formats

基本的にリクエストにはQueryStringを、レスポンスはJSONを使用します。

```
/api/resource.json?query=string
```

このようになります。レスポンスフォーマットを指定するために、拡張子は必須です。

### <a name="authentication"></a> Authentication

[wuiUsers](Configuration) が設定されている場合、[何の変哲もないBASIC認証](http://tools.ietf.org/html/rfc2617)が有効になります。

### <a name="errors"></a> Response Status Codes & Errors

Chinachu REST API では以下のようなステータスコードを返すようになっています:

 * **200 OK**: リクエストは成功し、正常に処理された。
 * **202 ACCEPTED**: リクエストは受理された。処理は続行される。
 * **400 BAD REQUEST**: 不正なリクエスト。
 * **401 UNAUTHORIZED**: 認証が必要です。
 * **403 FORBIDDEN**: リクエストの実行が拒否された。
 * **404 NOT FOUND**: リクエストされたAPIまたはリソースは見つからなかった。
 * **405 METHOD NOT ALLOWED**: 許可されていないメソッドでリクエストした。
 * **409 CONFLICT**: リクエストに関して何らかの衝突が発生した。
 * **410 GONE**: あるはずのリソースが、行方不明になった。録画実行中に出力ファイルが消失した場合などに発生。
 * **415 UNSUPPORTED MEDIA TYPE**: 指定されたレスポンスフォーマットが有効でない場合に発生。
 * **500 INTERNAL SERVER ERROR**: 内部エラーが発生した。バグと思われる場合は報告してください。
 * **501 NOT IMPLEMENTED**: 実装または有効になっていないリソースまたは機能をリクエストした。
 * **503 SERVICE UNAVAILABLE**: 過負荷状態またはメンテナンス状態であるためリクエストが続行できなかった。

## Resources

### <a name="scheduler"></a> <font color="#c24186">/scheduler</font>

スケジューラ

**URI:** `/scheduler.format`

**Formats:** json, txt

**Methods**

 * GET: Schedulerの実行結果
 * PUT: Schedulerを実行

### <a name="scheduler-force"></a> <font color="#c24186">/scheduler/force</font>

強制的にスケジューラを実行

**URI:** `/scheduler/force.format`

**Formats:** json

**Methods**

 * PUT: Schedulerを実行 (EPGデータ再取得)

### <a name="rules"></a> <font color="#c24186">/rules</font>

予約ルール

* ルールの条件が空の場合は400エラーが返ります。 (POST)

**URI:** `/rules.format`

**Formats:** json

**Methods**

 * GET: 自動予約ルール一覧
 * POST: 新規ルール追加

### <a name="rules-rule"></a> <font color="#c24186">/rules/:ruleNum</font>

自動予約ルール

* ルールが見つからなかった場合は404エラーが返ります。
* ルールの条件が空の場合は400エラーが返ります。 (PUT)

**URI:** `/rules/:ruleNum.format`

**Formats:** json

**Methods**

 * GET: ルールデータ
 * PUT: ルール編集
 * DELETE: ルール削除

### <a name="rules-rule-enable"></a> <font color="#c24186">/rules/:ruleNum/enable</font>

自動予約ルール有効化

**URI:** `/rules/:ruleNum/enable.format`

**Formats:** json

**Methods**

 * PUT: ルールの有効化

### <a name="rules-rule-disable"></a> <font color="#c24186">/rules/:ruleNum/disable</font>

自動予約ルール無効化

**URI:** `/rules/:ruleNum/disable.format`

**Formats:** json

**Methods**

 * PUT: ルールの無効化

### <a name="program"></a> <font color="#c24186">/program/:programId</font>

プログラム情報

* プログラムが見つからなかった場合は404エラーが返ります。
* 既に予約されていた場合は409エラーが返ります。 (PUT)

**URI:** `/program/:programId.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ
 * PUT: 手動予約

### <a name="schedule"></a> <font color="#c24186">/schedule</font>

Schedule (番組表) 取得

**URI:** `/schedule.format`

**Formats:** json

**Methods**

 * GET: 番組表 (チャンネル配列)

### <a name="schedule-programs"></a> <font color="#c24186">/schedule/programs</font>

全プログラムデータ取得

**URI:** `/schedule/programs.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ配列

### <a name="schedule-broadcasting"></a> <font color="#c24186">/schedule/broadcasting</font>

全放送中プログラムデータ取得

**URI:** `/schedule/broadcasting.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ配列

### <a name="schedule-channel"></a> <font color="#c24186">/schedule/:channelId</font>

チャンネル別番組表取得

**URI:** `/schedule/:channelId.format`

**Formats:** json

**Methods**

 * GET: 番組表 (指定チャンネル)

### <a name="schedule-channel-programs"></a> <font color="#c24186">/schedule/:channelId/programs</font>

チャンネルの全プログラムデータ取得

**URI:** `/schedule/:channelId/programs.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ配列

### <a name="schedule-channel-broadcasting"></a> <font color="#c24186">/schedule/:channelId/broadcasting</font>

チャンネルの全放送中プログラムデータ取得

**URI:** `/schedule/:channelId/broadcasting.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ配列

### <a name="reserves"></a> <font color="#c24186">/reserves</font>

予約済プログラムリスト取得

**URI:** `/reserves.format`

**Formats:** json

**Methods**

 * GET: 予約済リスト

### <a name="reserves-program"></a> <font color="#c24186">/reserves/:programId</font>

予約済プログラム情報

**URI:** `/reserves/:programId.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ
 * DELETE: 手動予約解除

### <a name="recording"></a> <font color="#c24186">/recording</font>

録画中一覧取得

**URI:** `/recording.format`

**Formats:** json

**Methods**

 * GET: 録画中リスト

### <a name="recording-program"></a> <font color="#c24186">/recording/:programId</font>

録画中プログラム情報

**URI:** `/recording/:programId.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ
 * DELETE: 録画中止

### <a name="recording-program-preview"></a> <font color="#c24186">/recording/:programId/preview</font>
<!-- 17/4/2 γ -->
録画中プログラムプレビュー画像取得

* `ffmpeg`を利用します。3秒以内に画像が生成されない場合はkillされます。
* [wuiPreviewer](Configuration) が有効になっていないと403エラーが返ります。
* スクランブルがかかっている場合は409エラーが返ります。
* 録画中のファイルが消失している場合は410エラーが返ります。

**URI:** `/recording/:programId/preview.format`

**Formats:** png, jpg

**Methods:** GET

**Parameters**

key   |default  |memo
------|---------|-----
width |320      |横幅をピクセル単位で指定
height|180      |縦幅
size  |320x180  |横x縦をピクセル単位で指定 (優先)

### <a name="recording-program-watch"></a> <font color="#c24186">/recording/:programId/watch</font>
<!-- 17/4/2 γ -->

録画中プログラムストリーミング再生

* [wuiStreamer](Configuration) が有効になっていないと403エラーが返ります。
* スクランブルがかかっている場合は409エラーが返ります。
* 録画中のファイルが消失している場合は410エラーが返ります。

**URI:** `/recording/:programId/watch.format`

**Formats**

 * m3u8: HLSプレイリスト (Experimental)
 * xspf: XSPFプレイリスト
 * m2ts, f4v, flv, webm: トランスコード・ストリーミング再生

**Methods:** GET

**Parameters**

* m3u8: HLSプレイリスト (Experimental)

key     |default   |memo
--------|----------|-----
t       |10        |セグメントの長さ(秒)
c:v     |libx264   |ffmpegの引数
c:a     |libfdk_aac|〃
b:v     |1M        |動画ビットレート
b:a     |96k       |音声ビットレート
s       |1024x576  |映像サイズ
prefix  |          |

* xspf: XSPFプレイリスト

key     |default  |memo
--------|---------|-----
ext     |m2ts     |m2ts, f4v, flv, webm, asfから指定
prefix  |         |

これに合わせて以下のパラメーターを指定できます。

* m2ts, f4v, flv, webm, asf: トランスコード・ストリーミング再生

key     |default  |memo
--------|---------|-----
ss      |(無指定) |開始位置を秒数で指定。指定しないとライブ再生。
t       |(無指定) |秒数を指定するとその長さだけ変換。
f       |(自動)   |コンテナフォーマット。 mpegts, flv, asf, webm
c:v     |(自動)   |動画コーデック。 copy, libvpx, flv, libx264, wmv2
c:a     |(自動)   |音声コーデック。 copy, libvorbis, libfdk_aac, wmav2
b:v     |(無指定) |動画ビットレート
b:a     |(無指定) |音声ビットレート
s       |(無指定) |映像サイズ(例:1280x720)
r       |(無指定) |映像フレームレート(例:24)

注意: ffmpegが対応しているコーデックとフォーマットのみ利用できます

ヒント: **m2ts**ではデフォルト(パラメーター無指定)でリクエストした場合
ffmpegを使用しないパススルー再生が可能です

### <a name="recorded"></a> <font color="#c24186">/recorded</font>
<!-- 17/4/2 γ -->
録画済プログラムリスト

**URI:** `/recorded.format`

**Formats:** json

**Methods**

 * GET: 録画済リスト
 * PUT: 録画済リストクリーンアップ

### <a name="recorded-program"></a> <font color="#c24186">/recorded/:programId</font>
<!-- 17/4/2 γ -->
録画済プログラム情報

**URI:** `/recorded/:programId.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ
 * DELETE: プログラムデータ削除

### <a name="recorded-program-file"></a> <font color="#c24186">/recorded/:programId/file</font>
<!-- 17/4/2 γ -->
録画済プログラムファイル

**URI:** `/recorded/:programId/file.format`

**Formats:** json, m2ts

**Methods**

 * GET: ファイル/ファイル情報
 * DELETE: ファイル削除

### <a name="recorded-program-preview"></a> <font color="#c24186">/recorded/:programId/preview</font>
<!-- 17/4/2 γ -->
録画済プログラムプレビュー画像取得

* `ffmpeg`を利用します。3秒以内に画像が生成されない場合はkillされます。
* [wuiPreviewer](Configuration) が有効になっていないと403エラーが返ります。
* スクランブルがかかっている場合は409エラーが返ります。
* 録画中のファイルが消失している場合は410エラーが返ります。
* パラメータにtxtを指定するとbase64が返ります。

**URI:** `/recorded/:programId/preview.format`

**Formats:** png, jpg, txt

**Methods:** GET

**Parameters**

key   |default  |memo
------|---------|-----
pos   |7        |プレビュー位置(秒数)
width |320      |横幅をピクセル単位で指定
height|180      |縦幅
size  |320x180  |横x縦をピクセル単位で指定 (優先)

### <a name="recorded-program-watch"></a> <font color="#c24186">/recorded/:programId/watch</font>
<!-- 17/4/2 γ -->
録画済プログラムストリーミング再生

* [wuiStreamer](Configuration) が有効になっていないと403エラーが返ります。
* スクランブルがかかっている場合は409エラーが返ります。
* 録画中のファイルが消失している場合は410エラーが返ります。

**URI:** `/recorded/:programId/watch.format`

**Formats**

<!-- * m3u8: HLSプレイリスト (Experimental) -->
 * xspf: XSPFプレイリスト
 * mp4, m2ts, webm: トランスコード・ストリーミング再生

**Methods:** GET

**Parameters**

[/recording/:programId/watch](#recording-program-watch) 参照

### <a name="channel-channel-logo"></a> <font color="#c24186">/channel/:programId/logo</font>
<!-- 17/4/2 γ -->
チャンネルロゴ取得

**URI:** `/channel/:programId/logo.format`

**Formats:** png

**Methods:** GET

<!--  -->