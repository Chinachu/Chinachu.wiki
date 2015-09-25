## config.json / tuners[]
チューナー設定 (Array)

### Usage
```json
[
  {
      "name"        : "TUNER-NAME",
      "isScrambling": false,
      "types"       : [ "GR" ],
      "command"     : "command <sid> <channel>"
  }
]
```
`command` は標準出力で時間に限りなく MPEG-2 TS データを提供する必要があります。

#### PATH
* chinachu のPATHより継承

### Advanced

#### トランスコーダーを実装する

```json
"command": "/home/chinachu/bin/rec --device /dev/pt3video2 --sid <sid> <channel>"
```
として、

```sh
#!/bin/sh

recpt1 --b25 --strip $@ - - | ffmpeg -v 0 -re -y -i pipe:0 -b:v 2M -c:a copy -f mpegts pipe:1
```
とすると、トランスコーダーとなります。