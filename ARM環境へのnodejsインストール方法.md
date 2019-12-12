Raspberry PiなどのARM環境へインストールする場合、`./chinachu installer` でnodejsをインストールすることができません。したがって、シンボリックリンクを貼るか、コピーして対応する必要があります。下記は、シンボリックリンクを貼る方法です。

`ln -sf /usr/bin/node .nave/node; ln -sf /usr/bin/npm .nave/npm`

/usr/bin/nodeと/usr/bin/npmのパスは、nodejsをグローバルにインストールするとき、パッケージマネージャを使った場合に有効です。nやnvmなどのバージョンマネージャーを使用することはお勧めしません。