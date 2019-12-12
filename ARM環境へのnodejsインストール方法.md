Raspberry PiなどのARM環境へインストールする場合、`./chinachu installer`でnodejsをインストールできません。したがって、シンボリックリンクを貼るか、コピーして対応する必要があります。下記はシンボリックリンクを貼る方法です。

`ln -sf /usr/bin/node .nave/node; ln -sf /usr/bin/npm .nave/npm`

/usr/bin/nodeと/usr/bin/npmのパスは、システムへnodejsをインストールするとき、パッケージマネージャーを使った場合に有効です。nodejsをシステムにインストールするときは、パッケージマネージャーを使用することを強くお勧めします。