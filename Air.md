Chinachu “Air” Release Information
--------------------------------------

Air is **4th release** of Chinachu. This will releasing **early 2015 - mid 2015**. it was called “Usushio”.

### Topics

* providing **pre-built binaries**
* **[cc](https://cc.chinachu.moe/)** (Chinachu Cloud) integration.

![](https://yabumi.cc/14971e96771cbbbb08a85070.png)

### Pre-built Binaries

The following computer architectures are supported in this release:

* amd64
* <del>i386</del>

### What's New?
* **Mirakurun** Service
  * tuner pooler / manager / server
  * tuner failover
  * tuner grouping
  * TCP / UNIX domain socket MPEG-2 TS packet streaming
* Operator Service
  * continuous EPG updater
  * transcoder
  * network tuner access
  * internet radio recorder *(TBD)*
* Server Service
  * REST API v2
    * System API *(TBD)*
  * DLNA (UPnP AV)
  * plugin system *(TBD)*
  * access control *(TBD)*
* WUI Client
  * TV view
  * frame cutter
  * channel scan
* Extra
  * Munin plugins

### Deprecated / Removed

#### CLI
* removed commands: `installer`, `updater`, `unlock`, `ircbot`

#### Scheduler
* removed.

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

##### A) using npm

##### B) using Git for Advanced / Developers

#### Migration to Usushio from Beta

#### Install the Chinachu Usushio Services
