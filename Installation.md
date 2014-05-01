### Quick Installation (Debian Squeeze)

必要なパッケージ等
```
sudo apt-get install build-essential curl git-core libssl-dev yasm libtool autoconf libboost-all-dev
```

実行ユーザーを作る (任意)
```
sudo adduser chinachu
sudo -i -u chinachu
```

gitからクローン・インストール
```
git clone git://github.com/kanreisa/Chinachu.git ~/chinachu
cd ~/chinachu/
./chinachu installer
```

システムへのLSB Init Script設定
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

サービスを開始
```
sudo service chinachu-operator start
sudo service chinachu-wui start
```
注意: chinachu-operatorは[[Configuration]]を完了させてから起動してください

***
[[Configuration]] へ進む