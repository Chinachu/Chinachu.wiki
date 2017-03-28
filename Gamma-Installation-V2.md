### Debian Jessie (systemd)
```sh
sudo apt-get install build-essential curl git-core vainfo

curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs

sudo npm install pm2 -g
sudo pm2 startup
```

## 1. Mirakurun の導入 / アップデート
Chinachu Gamma は Mirakurun が必須です。導入が未だの場合は下記を参考にして導入してください。

* [Mirakurun/README.md](https://github.com/Chinachu/Mirakurun/blob/master/README.md)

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

## 3. Gitリポジトリからクローン・インストール
```
git clone git://github.com/kanreisa/Chinachu.git ~/chinachu
cd ~/chinachu/
./chinachu installer
# Auto を選択
```
## 4. 設定
## 5. 動作チェック
## 6. スタートアップ登録
```sh
sudo pm2 start processes.json
sudo pm2 save
```