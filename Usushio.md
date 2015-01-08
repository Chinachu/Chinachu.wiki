Chinachu “Usushio” Release Information
--------------------------------------

Usushio is **4th release** of Chinachu. This will releasing **early 2015 - mid 2015**.

### Topics

* providing **pre-built binaries** with **[cvm](https://cvm.chinachu.moe/)** (Chinachu Version Manager)
* connects to **[cc](https://cc.chinachu.moe/)** (Chinachu Cloud)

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
* removed commands: `installer`, `updater`, `unlock`, `ircbot`, `test`

#### Scheduler
* removed.
