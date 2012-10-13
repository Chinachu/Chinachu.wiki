Chinachu WUI REST API Document

#### Document Contents:

  * **Requests & Responses**
      * [Base URL](#base)
      * [Request and Response Formats](#formats)
      * [Authentication](#authentication)
      * [Response Status Codes & Errors](#errors)
  * **Resources**
      * [/scheduler](#scheduler)
      * [/recording](#recording)
      * [/recorded](#recorded)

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

### <a name="scheduler"></a> /scheduler

**Methods**

 * GET: スケジューラーの実行結果を取得
 * PUT: スケジューラーを実行

**Formats:** json

**URI:** `/scheduler.format`

**Parameters**

None

