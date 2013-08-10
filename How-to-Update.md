### Quick Update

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
※インストールの途中で失敗する場合、ライブラリ等が不足していることも考えられます。[[Installation]]ページで必要なライブラリをチェックしてください。

LSB Init Scriptの再設定は大抵の場合不要です。サービスの起動・再起動・停止に問題がある場合は
以下のコマンドで再構成してください。
```
./chinachu service operator initscript > /tmp/chinachu-operator
./chinachu service wui initscript > /tmp/chinachu-wui
sudo chown root:root /tmp/chinachu-operator /tmp/chinachu-wui
sudo chmod +x /tmp/chinachu-operator /tmp/chinachu-wui
sudo mv /tmp/chinachu-operator /tmp/chinachu-wui /etc/init.d/
```

必ず最後に、サービスを再起動して正常に動作するか確認してください。
```
sudo service chinachu-operator restart
sudo service chinachu-wui restart
```