Chinachu WUI REST API Document

<!-- 文書の保守性を高める為に、各項に最新更新日及びcommit tagを記録しています。 -->
<!-- 全体的に更新した場合はページ最下部にあるAboutの日付を変更して下さい。 -->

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
      * [/rules/:ruleNum/:action](#rules-rule-action)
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
      * [/channel/:channelId/watch](#channel-channel-watch)
      * [/config](#config)
      * [/log/:name](#log)
      * [/log/:name/stream](#log-stream)
      * [/status](#status)
      * [/storage](#storage)
  * Parameters and About
      * [Image Parameters](#image-parameter)
      * [Video Parameters](#video-parameter)
      * [About](#about)

## Requests & Responses

### <a name="base"></a> Base URL

全てのREST APIは次のbase URLから始まります:

```
https?://host:port/api/
```

通信の内容を暗号化し、保護するには [wuiTlsKeyPath, wuiTlsKeyPath](Configuration) を設定してTLSを有効化してください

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

### <a name="scheduler"></a>/scheduler
<!-- 2017/04/02 γ f1a8254 -->
スケジューラ

**URI:** `/scheduler.format`

**Formats:** json, txt

**Methods**

 * GET: Schedulerの実行結果
 * PUT: Schedulerを実行

### <a name="scheduler-force"></a> /scheduler/force
<!-- 2017/04/02 γ f1a8254 -->
強制的にスケジューラを実行(EPGデータ再取得)

**URI:** `/scheduler/force.format`

**Formats:** json

**Methods** PUT

### <a name="rules"></a> /rules
<!-- 2017/04/02 γ f1a8254 -->
予約ルール

* ルールの条件が空の場合は400エラーが返ります。 (POST)

**URI:** `/rules.format`

**Formats:** json

**Methods**

 * GET: 自動予約ルール一覧
 * POST: 新規ルール追加

### <a name="rules-rule"></a> /rules/:ruleNum
<!-- 2017/04/02 γ f1a8254 -->
自動予約ルール

* ルールが見つからなかった場合は404エラーが返ります。
* ルールの条件が空の場合は400エラーが返ります。 (PUT)

**URI:** `/rules/:ruleNum.format`

**Formats:** json

**Methods**

 * GET: ルールデータ
 * PUT: ルール編集
 * DELETE: ルール削除

### <a name="rules-rule-action"></a> /rules/:ruleNum/:action
<!-- 2017/04/02 γ f1a8254 -->
自動予約ルール設定

**URI:** `/rules/:ruleNum/:action.format`

**Formats:** json

**Methods** PUT

**Parameter**
 * enable: 有効化
 * disable: 無効化

### <a name="program"></a> /program/:programId
<!-- 2017/04/02 γ f1a8254 -->
プログラム情報

* プログラムが見つからなかった場合は404エラーが返ります。
* 既に予約されていた場合は409エラーが返ります。 (PUT)

**URI:** `/program/:programId.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ
 * PUT: 手動予約

### <a name="schedule"></a> /schedule
<!-- 2017/04/02 γ f1a8254 -->
Schedule (番組表) 取得

**URI:** `/schedule.format`

**Formats:** json

**Methods**

 * GET: 番組表 (チャンネル配列)
 * HEAD: GET時のHeaderが取得できます。Content-Lengthを取得できます。

### <a name="schedule-channel"></a> /schedule/:channelId
<!-- 2017/04/02 γ f1a8254 -->
チャンネル別番組表取得

**URI:** `/schedule/:channelId.format`

**Formats:** json

**Methods**

 * GET: 番組表 (指定チャンネル)

### <a name="schedule-programs"></a> /schedule/programs
<!-- 2017/04/02 γ f1a8254 -->
全プログラムデータ取得

**URI:** `/schedule/programs.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ配列

### <a name="schedule-broadcasting"></a> /schedule/broadcasting
<!-- 2017/04/02 γ f1a8254 -->
全放送中プログラムデータ取得

**URI:** `/schedule/broadcasting.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ配列

### <a name="schedule-channel-programs"></a> /schedule/:channelId/programs
<!-- 2017/04/02 γ f1a8254 -->
チャンネルの全プログラムデータ取得

**URI:** `/schedule/:channelId/programs.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ配列

### <a name="schedule-channel-broadcasting"></a> /schedule/:channelId/broadcasting
<!-- 2017/04/02 γ f1a8254 -->
チャンネルの全放送中プログラムデータ取得

**URI:** `/schedule/:channelId/broadcasting.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ配列

### <a name="reserves"></a> /reserves

予約済プログラムリスト取得

**URI:** `/reserves.format`

**Formats:** json

**Methods**

 * GET: 予約済リスト

### <a name="reserves-program"></a> /reserves/:programId

予約済プログラム情報

**URI:** `/reserves/:programId.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ
 * DELETE: 手動予約解除

### <a name="recording"></a> /recording
<!-- 2017/04/02 γ f1a8254 -->
録画中一覧取得

**URI:** `/recording.format`

**Formats:** json

**Methods**

 * GET: 録画中リスト

### <a name="recording-program"></a> /recording/:programId
<!-- 2017/04/02 γ f1a8254 -->
録画中プログラム情報

**URI:** `/recording/:programId.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ
 * DELETE: 録画中止

### <a name="recording-program-preview"></a> /recording/:programId/preview
<!-- 2017/04/02 γ f1a8254 -->
録画中プログラムプレビュー画像取得

* `ffmpeg`を利用します。3秒以内に画像が生成されない場合はkillされます。
* [wuiPreviewer](Configuration) が有効になっていないと403エラーが返ります。
* スクランブルがかかっている場合は409エラーが返ります。
* 録画中のファイルが消失している場合は410エラーが返ります。
* パラメータにtxtを指定するとbase64が返ります。

**URI:** `/recording/:programId/preview.format`

**Formats:** png, jpg, txt

**Methods:** GET

**Parameters**

[画像パラメータ](#image-parameter)参照

### <a name="recording-program-watch"></a> /recording/:programId/watch
<!-- 2017/04/02 γ f1a8254 -->

録画中プログラムストリーミング再生

* [wuiStreamer](Configuration) が有効になっていないと403エラーが返ります。
* スクランブルがかかっている場合は409エラーが返ります。
* 録画中のファイルが消失している場合は410エラーが返ります。

**URI:** `/recording/:programId/watch.format`

**Formats**

 * xspf: XSPFプレイリスト
 * m2ts, webm: トランスコード・ストリーミング再生

**Methods:** GET

**Parameters**

[動画パラメータ](#video-parameter)参照

### <a name="recorded"></a> /recorded
<!-- 2017/04/02 γ f1a8254 -->
録画済プログラムリスト

**URI:** `/recorded.format`

**Formats:** json

**Methods**

 * GET: 録画済リスト
 * PUT: 録画済リストクリーンアップ

### <a name="recorded-program"></a> /recorded/:programId
<!-- 2017/04/02 γ f1a8254 -->
録画済プログラム情報

**URI:** `/recorded/:programId.format`

**Formats:** json

**Methods**

 * GET: プログラムデータ
 * DELETE: プログラムデータ削除

### <a name="recorded-program-file"></a> /recorded/:programId/file
<!-- 2017/04/02 γ f1a8254 -->
録画済プログラムファイル

**URI:** `/recorded/:programId/file.format`

**Formats:** json, m2ts

**Methods**

 * GET: ファイル/ファイル情報
 * DELETE: ファイル削除

### <a name="recorded-program-preview"></a> /recorded/:programId/preview
<!-- 2017/04/02 γ f1a8254 -->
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

[画像パラメータ](#image-parameter)参照

### <a name="recorded-program-watch"></a> /recorded/:programId/watch
<!-- 2017/04/02 γ f1a8254 -->
録画済プログラムストリーミング再生

* [wuiStreamer](Configuration) が有効になっていないと403エラーが返ります。
* スクランブルがかかっている場合は409エラーが返ります。
* 録画中のファイルが消失している場合は410エラーが返ります。

注意: このAPIで手に入るmp4ファイルは長さデータが入っていない不完全なものです。

**URI:** `/recorded/:programId/watch.format`

**Formats**

 * xspf: XSPFプレイリスト
 * mp4, m2ts, webm: トランスコード・ストリーミング再生

**Methods:** GET

**Parameters:**
[動画パラメータ](#video-parameter)参照

### <a name="channel-channel-logo"></a> /channel/:programId/logo
<!-- 2017/04/02 γ f1a8254 -->
チャンネルロゴ取得

**URI:** `/channel/:programId/logo.format`

**Formats:** png

**Methods:** GET

### <a name="channel-channel-watch"></a> /channel/:programId/watch
<!-- 2017/04/02 γ f1a8254 -->
リアルタイムストリーミング再生

**URI:** `/channel/:programId/watch.format`

**Formats:** xspf, m2ts, webm

**Methods:** GET

**Parameters:**
[動画パラメータ](#video-parameter)参照

### <a name="config"></a> /config
<!-- 2017/04/02 γ f1a8254 -->
コンフィグ

**URI:** `/config.format`

**Formats:** json

**Methods:** 
 * GET: 取得
 * PUT: 保存

### <a name="log"></a> /log/:name
<!-- 2017/04/02 γ f1a8254 -->
ログ取得
nameにはファイル名が入ります（wui, operator, scheduler）

**URI:** `/log/:name.format`

**Formats:** json

**Methods:** GET

### <a name="log-stream"></a> /log/:name/stream
<!-- 2017/04/02 γ f1a8254 -->
ログストリーミング取得
nameにはファイル名が入ります（wui, operator, scheduler）

**URI:** `/log/:name/stream.format`

**Formats:** json

**Methods:** GET

### <a name="status"></a> /status
<!-- 2017/04/02 γ f1a8254 -->
サーバー情報取得

**URI:** `/status.format`

**Formats:** json

**Methods:** GET

### <a name="storage"></a> /storage
<!-- 2017/04/02 γ f1a8254 -->
ストレージ情報取得

**URI:** `/storage.format`

**Formats:** json

**Methods:** GET

## <a name="parameter"></a> Parameters & About
### <a name="image-parameter"></a> Image Parameter
<!-- 2017/04/02 γ f1a8254 -->

key   |default  |memo
------|---------|-----
pos   |7        |プレビュー位置(秒数)
width |320      |横幅をピクセル単位で指定
height|180      |縦幅
size  |320x180  |横x縦をピクセル単位で指定 (優先)

注意: recording（録画中）はposの指定が出来ません。

### <a name="video-parameter"></a> Video Parameter
<!-- 2017/04/02 γ f1a8254 -->
* xspf: XSPFプレイリスト

key     |default  |memo
--------|---------|-----
ext     |m2ts     |m2ts, f4v, flv, webm, asfから指定
prefix  |         |

これに合わせて以下のパラメーターを指定できます。

* m2ts, webm, mp4: トランスコード・ストリーミング再生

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


### <a name="about"></a>About
この文書は 2017/04/02 現在最新コミットである Chinachu γ `f1a8254` に準拠しています。