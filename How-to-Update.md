### Quick Update

- Chinachu γ 最終アップデートで Node.js v14 に対応しました。
- 上手くいかない場合は下記マニュアルアップデートをお試しください。

```
./chinachu updater
```

### Manual Update

gitから更新するか、手動で上書きしてください。
```
git pull
```

Chinachuのアップデート内容にはNodeや関連モジュールのバージョン更新も含まれています。
以下のコマンドで再インストールを行うことを推奨します。(設定やログ等には影響しません)
```
./chinachu installer
```
※インストールの途中で失敗する場合、ライブラリ等が不足していることも考えられます。[[Gamma-Installation]]ページで必要なライブラリをチェックしてください。

### Raspberry Pi 等で installer を使わず Node.js を使用している場合

- Chinachu γ 最終アップデートで Node.js v14 に対応しました。
- Node.js v14 のインストールをお願いします。 (注意: v16 では動きません)