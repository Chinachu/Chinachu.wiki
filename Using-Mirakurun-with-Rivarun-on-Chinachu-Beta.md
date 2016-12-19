(draft.v3) **April 4, 2016 Updated**: Scheduler is now supported Mirakurun natively.

**[Mirakurun](https://github.com/kanreisa/Mirakurun)** is Designed for Chinachu Air, **Hyper Powerful** DVR Tuner Server Service!

This is some Advantages of Mirakurun:
* chardev/DVB both devices supported
* advanced tuner process management
* priority management
* TS parser, filter
* has designed like HTTP version of Spinel
* BonDriver_HTTP supported

Now Available on Chinachu Beta with using **[Rivarun](https://github.com/kanreisa/Rivarun)**.

## Current Limitations
* Can't use **1-seg** manual recording feature.
* **[PT2ユーザーはこちらをお読みください](https://gist.github.com/akimasa/a2fc1fc098dee1e27ab88fab3ff27d23)**

## Stop Chinachu Beta Services
```
sudo service chinachu-operator stop
sudo service chinachu-wui stop
```

## Dependencies

### Install Node.js `>= 6.5.0`
* go [here](https://nodejs.org/en/download/stable/) to check tarball URL

Example (Debian/Ubuntu):
```sh
curl -sL https://deb.nodesource.com/setup_6.x | bash -
apt-get install -y nodejs
```
```
node -v
# -> v6.2.2
```

* Ofcourse you can use `nave usemain latest`.

### Install PM2 `>= 2.0.0`
```
sudo npm install pm2 -g
```

### Other things (for test)
```sh
sudo npm install arib-b25-stream-test -g --unsafe
```

## Mirakurun

### Install
```sh
sudo npm install mirakurun -g --unsafe --production
```
How to register as service? No! It will start automatically by 1 command!

### Configuration
```sh
sudo mirakurun config tuners
sudo mirakurun config channels
```

### Restart
```sh
sudo mirakurun restart
```
* To check configuration error, use `sudo mirakurun log server` command.

## Rivarun

### Install
```sh
sudo npm install rivarun -g
```

### Test
```sh
rivarun --b25 --ch BS/BS09_0 --sid 211 15 test.ts
rivarun --b25 --sid 400211 15 test.ts # same
```

## Chinachu Beta

### Configuration
Example of `config.json`:
```
  "schedulerMirakurunPath": "http://unix:/var/run/mirakurun.sock:/",
  "schedulerEpgRecordTime": 5,
  "operSchedulerProcessTime" : 5000,
  "operSchedulerIntervalTime": 600000,
  "operRecOffsetStart": 3000,
  "operRecOffsetEnd": -2000,
...
  "tuners": [
    {
      "name"        : "Mirakurun-S1",
      "isScrambling": false,
      "types"       : [ "BS", "CS" ],
      "command"     : "rivarun --b25 --priority 1 --sid <sid> --ch <type>/<channel> - -"
    },
    {
      "name"        : "Mirakurun-S2",
      "isScrambling": false,
      "types"       : [ "BS", "CS" ],
      "command"     : "rivarun --b25 --priority 1 --sid <sid> --ch <type>/<channel> - -"
    },
    {
      "name"        : "Mirakurun-T1",
      "isScrambling": false,
      "types"       : [ "GR" ],
      "command"     : "rivarun --b25 --priority 1 --sid <sid> --ch GR/<channel> - -"
    },
    {
      "name"        : "Mirakurun-T2",
      "isScrambling": false,
      "types"       : [ "GR" ],
      "command"     : "rivarun --b25 --priority 1 --sid <sid> --ch GR/<channel> - -"
    },
    {
      "name"        : "Mirakurun-EX",
      "isScrambling": false,
      "types"       : [ "EX" ],
      "command"     : "rivarun --b25 --priority 1 --sid <sid> --ch SKY/<channel> - -"
    }
  ],
...
    { "type": "GR", "channel": "16" },
    { "type": "GR", "channel": "21" },
...
    { "type": "BS", "channel": "BS09_0", "sid": "211" },
    { "type": "BS", "channel": "BS23_2", "sid": "258" },
...
    { "type": "EX", "channel": "ATXHD", "sid": "33435" },
    { "type": "EX", "channel": "CH585", "sid": "33353" }
```

## Start Chinachu Beta Services
```
sudo service chinachu-operator start
sudo service chinachu-wui start
```