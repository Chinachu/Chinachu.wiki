※ **systemd/vaapi 対応版は[こちら](Gamma-Installation-V2)**

### Debian Squeeze, Debian Wheezy (sysvinit)

#### 必要なパッケージ
```
sudo apt-get install build-essential curl git-core libssl-dev yasm libtool autoconf python
```

### CentOS 7

#### 必要なパッケージ
```
sudo yum install wget curl yasm
```

## 1. Mirakurun の導入 / アップデート
Chinachu Gamma は Mirakurun が必須です。導入が未だの場合は下記を参考にして導入してください。

* [Mirakurun/README.md](https://github.com/Chinachu/Mirakurun/blob/master/README.md)

※ Node.js の導入については [Node.js 公式サイトのダウンロードページ](https://nodejs.org/en/download/) から Linux Binaries を取得して展開するか、[パッケージマネージャーを使用する方法](https://nodejs.org/en/download/package-manager/) があります。

**必ず Mirakurun を最新版にアップデートしてください。以前のバージョンでは動きません。インストールしただけでは γ で使えません。設定まで済ませてください。Mirakurun設定機能は Air で実装予定です。**

### チャンネルスキャン (mirakurun@2.1.0～)

地上波に限り、チャンネルスキャンできるようになりました。チャンネル設定ミス等を防ぐことができます。
平日の日中等、放送休止がない時間帯のスキャンをお勧めします。

![](https://yabumi.cc/159f3cddffd314b82e6eac2d.gif)

下記のように Channel Scan API を叩くことで自動的にスキャンした後設定保存されます。
```sh
curl -X PUT "http://localhost:40772/api/config/channels/scan"
```

### 参考: Mirakurun の API ドキュメント (mirakurun@2.2.0～)

* http://Mirakurunのホスト:40772/api/debug

## 2. 実行ユーザーを作る (任意)
* いつも使っているユーザーがあれば、そちらでかまいません。rootでは動作させないでください。
```
sudo adduser chinachu
sudo -i -u chinachu
```

## 3. Gitリポジトリからクローン・インストール
```
git clone git://github.com/kanreisa/Chinachu.git ~/chinachu
cd ~/chinachu/
./chinachu installer
# Auto を選択
```

## 4. 設定

```
cp config.sample.json config.json
vim config.json
```
* `"mirakurunPath"` または `"schedulerMirakurunPath"` で Mirakurun の接続先を指定できます。デフォルトは `/var/run/mirakurun.sock` です。
* `"storageLowSpaceThresholdMB"` は MB 単位でストレージの限界閾値を設定できます。これは次の設定に影響します。
* `"storageLowSpaceAction"` は限界閾値を超えたときの挙動です。
  * `"none"`: 何もしません
  * `"stop"`: 録画を停止します
  * `"remove"`: 一番古い録画を削除していきます (推奨)
* `"storageLowSpaceNotifyTo"` で限界閾値を超えたときのメールアラート通知先を設定できます。文字列です。
* `"storageLowSpaceCommand"` で限界閾値を超えたときに実行するコマンドを設定できます。
詳しくは [[Gamma-Configuration]] を参照

### 空のルール設定ファイルを作成
```
echo [] > rules.json
```

## 5. 動作チェック
```
./chinachu service wui execute
# 問題なく起動できたらCtrl+\で終了

./chinachu update
# EPG取得テスト（エラーが出た場合は恐らく Mirakurun に接続できていません）
```

## 6. システムへのLSB Init Script設定
```
./chinachu service operator initscript > /tmp/chinachu-operator
./chinachu service wui initscript > /tmp/chinachu-wui
sudo chown root:root /tmp/chinachu-operator /tmp/chinachu-wui
sudo chmod +x /tmp/chinachu-operator /tmp/chinachu-wui
sudo mv /tmp/chinachu-operator /tmp/chinachu-wui /etc/init.d/
```

```
sudo insserv chinachu-operator
sudo insserv chinachu-wui
```

## 7. サービスを開始
```
sudo service chinachu-operator start
sudo service chinachu-wui start
```

## ヒント
`cd ~/chinachu/` が面倒な場合は、chinachuをエイリアスにすることが出来ます。この場合でもCLIは正しいパスを解決し、問題なく動作します。`$HOME/bin/chinachu`にシンボリックリンクを張る方法も有効です。

***
ブラウザーからWUIにアクセスし、設定を変更できます。
デフォルトは 20772 番ポートです。