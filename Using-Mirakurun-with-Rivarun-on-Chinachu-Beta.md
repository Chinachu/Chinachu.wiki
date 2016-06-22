(draft.v2) **April 4, 2016 Updated**: Scheduler is now supported Mirakurun natively.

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
* Maybe **BS and CS** service id will conflicted. (You can try but some services will conflicted)
* Can't use **1-seg** manual recording feature.
* Hasn't tested for PT2. (feedback please)

## Stop Chinachu Beta Services
```
sudo service chinachu-operator stop
sudo service chinachu-wui stop
```

## Dependencies

### Install Node.js `>= 6.2.0`
* go [here](https://nodejs.org/en/download/stable/) to check tarball URL

Example:
```sh
cd /tmp/
wget https://nodejs.org/dist/v6.2.2/node-v6.2.2-linux-x64.tar.xz
tar Jxf node-v6.2.2-linux-x64.tar.xz
cd node-v6.2.2-linux-x64/
sudo cp -uv bin/* /usr/local/bin/
sudo cp -ruv include/* /usr/local/include/
sudo cp -ruv lib/* /usr/local/lib/
sudo cp -ruv share/* /usr/local/share/
```
```
node -v
# -> v6.2.2
```

* Ofcourse you can use `nave usemain latest`.

### Install PM2 `>= 1.0.0`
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
rivarun --b25 --sid 211 15 test.ts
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
    {
      "name"        : "PT3-S1",
      "isScrambling": false,
      "types"       : [ "BS" ],
      "command"     : "rivarun --b25 --priority 1 --sid <sid> --ch BS/<channel> - -"
    },
    {
      "name"        : "PT3-S2",
      "isScrambling": false,
      "types"       : [ "BS" ],
      "command"     : "rivarun --b25 --priority 1 --sid <sid> --ch BS/<channel> - -"
    },
    {
      "name"        : "PT3-T1",
      "isScrambling": false,
      "types"       : [ "GR" ],
      "command"     : "rivarun --b25 --priority 1 --sid <sid> --ch GR/<channel> - -"
    },
    {
      "name"        : "PT3-T2",
      "isScrambling": false,
      "types"       : [ "GR" ],
      "command"     : "rivarun --b25 --priority 1 --sid <sid> --ch GR/<channel> - -"
    }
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