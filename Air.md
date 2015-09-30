Chinachu “Air” Release Information
--------------------------------------

Air is **4th release** of Chinachu. Maybe This will releasing **late 2015**. it was called “Usushio”. Completely New.

### Topics

* providing **pre-built binaries** on [npm](https://www.npmjs.com/package/chinachu).
* **[Chinachu Cloud](https://cc.chinachu.moe/)** (CC) integration.

![](https://yabumi.cc/14971e96771cbbbb08a85070.png)
![](https://yabumi.cc/15007b8ff6b872a2faaed8e8.png)
![](https://yabumi.cc/150172da2a1b8d8a21dc99f4.png)

### What's New?
* **Mirakurun** Service (It has split from Chinachu)
  * tuner pooler / manager / server
  * tuner failover
  * tuner grouping
  * channel scanner
  * TCP / UNIX domain socket supported
* Operator Service
  * continuous EPG updater
  * recording transcoder
  * network tuner access
  * multi storage
  * queue system
    * encoding
    * cutting
* Server Service
  * REST API v2
  * DLNA (UPnP AV) *(TBD)*
  * plugin system *(TBD)*
  * CC connection
    * rule share / syncing
  * internet access protection
* Web UI Client
  * TV view
  * frame cutter
  * multi-lingual support

### Deprecated / Removed

#### WUI (Server)
* Removed all authentication feature.
* Removed TLS server feature.
* Removed IPv6 support.

#### Scheduler
* Removed.

### How to Update

#### Uninstall the Chinachu Beta
```sh
sudo -i
/etc/init.d/chinachu-wui stop # or service chinachu-wui stop
/etc/init.d/chinachu-operator stop # or service chinachu-operator stop
insserv -r chinachu-wui
insserv -r chinachu-operator
rm -v /etc/init.d/chinachu-wui /etc/init.d/chinachu-operator
exit
```

#### Install the Chinachu Air

Read a README.