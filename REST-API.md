Chinachu WUI REST API Document

#### Document Contents:

  * **Requests & Responses**
      * [Base URL](#base)
      * [Request and Response Formats](#formats)
      * [Authentication](#authentication)
      * [Response Status Codes & Errors](#errors)
  * **Resources**
      * [Records](#records)
      * [Surveys](#surveys)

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

[wuiUsers](Configuration) が設定されている場合、何の変哲もないBASIC認証が有効になります。