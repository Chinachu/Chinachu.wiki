Raspberry PiなどのARM環境へインストールする場合、`./chinachu installer`でnodejsをインストールできません。したがって、シンボリックリンクを貼るか、コピーして対応する必要があります。下記はシンボリックリンクを貼る方法です。

`ln -s /usr/bin/node /usr/bin/npm .nave/`

/usr/bin/nodeと/usr/bin/npmのパスは、システムへnodejsをインストールするとき、パッケージマネージャーを使った場合に有効です。nodejsをシステムにインストールするときは、パッケージマネージャーを使用することを強くお勧めします。