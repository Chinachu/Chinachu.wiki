Chinachu CLI Document

## インストーラー

### <a name="installer"></a> <font color="#c24186">installer</font>

* このコマンドによりNode.js等の実行環境を自動構築することができます。
* 全てChinachuが置いてあるディレクトリの下にインストールされます。
* システムをアップデートした際は再実行することをお勧めします。(設定ファイル等に影響はありません)
* ARMの場合、nodejsのインストールはできません。wikiを参考に設定してください。

```bash
$ ./chinachu installer
Chinachu Installer Menu:
[!] These are installed under all /home/user/chinachu/...
[!] Recommend the Auto installation.
1) Auto                 3) Node.js Environment
2) epgdump              4) Node.js Modules
what do you install? > 1
```

## ユーティリティ

### <a name="service"></a> <font color="#c24186">service</font> <font color="#aaa">name action</font>

* name
 * operator
 * wui

* action
 * initscript
 * execute

とりあえず実行する例:
```bash
./chinachu service operator execute
./chinachu service wui execute
```

LSB init script を生成してサービス登録する例: (Debianの場合)
```bash
./chinachu service operator initscript > /tmp/chinachu-operator
./chinachu service wui initscript > /tmp/chinachu-wui
sudo chown root:root /tmp/chinachu-operator /tmp/chinachu-wui
sudo chmod +x /tmp/chinachu-operator /tmp/chinachu-wui
sudo mv /tmp/chinachu-operator /tmp/chinachu-wui /etc/init.d/

sudo insserv chinachu-operator
sudo insserv chinachu-wui
```

ちなみにCLIのみ利用したい場合はwuiは必要ありません。また、サービスはPM2で管理することを推奨します。

### <a name="update"></a> <font color="#c24186">update</font> <font color="#aaa">[options]</font>

* options
 * -s, --simulation: シミュレーションモード
 * -f, --force: EPGデータ破棄＆再取得 (現在は廃止)

### <a name="cleanup"></a> <font color="#c24186">cleanup</font>

録画済みファイルは移動や削除すると、Chinachuはファイルを見失いますが、録画履歴として残ります。<br>
それらの履歴をお掃除する場合はこのコマンドを実行します。

### <a name="unlock"></a> <font color="#c24186">unlock</font>

EPGデータ取得中や録画実行中にサービスが異常終了したり、ハードウェアの電源が落ちた場合、<br>
チューナーがlockされたまま再利用できなくなってしまう場合があります。その場合はこのコマンドで解決します。

## プログラム

### <a name="search"></a> <font color="#c24186">search</font> <font color="#aaa">[options]</font>

### <a name="reserves"></a> <font color="#c24186">reserves</font> <font color="#aaa">[options]</font>

### <a name="recording"></a> <font color="#c24186">recording</font> <font color="#aaa">[options]</font>

### <a name="recorded"></a> <font color="#c24186">recorded</font> <font color="#aaa">[options]</font>

## 手動予約

### <a name="reserve"></a> <font color="#c24186">reserve</font> <font color="#aaa">programId</font>

### <a name="unreserve"></a> <font color="#c24186">unreserve</font> <font color="#aaa">programId</font>

## ルール

### <a name="rules"></a> <font color="#c24186">rules</font> <font color="#aaa">[options]</font>

### <a name="rule"></a> <font color="#c24186">rule</font> <font color="#aaa">[options]</font>

### <a name="enrule"></a> <font color="#c24186">enrule</font> <font color="#aaa">ruleNumber</font>

### <a name="disrule"></a> <font color="#c24186">disrule</font> <font color="#aaa">ruleNumber</font>

### <a name="rmrule"></a> <font color="#c24186">rmrule</font> <font color="#aaa">ruleNumber</font>

## その他

### <a name="ircbot"></a> <font color="#c24186">ircbot</font> <font color="#aaa">[options]</font>

IRCBot。
```bash
./chinachu ircbot -host hostname -ch "#rec"
```