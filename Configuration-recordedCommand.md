## [config.json](Gamma-Configuration) / recordedCommand
録画後に任意のコマンドを実行する

### Usage
```json
{
  "recordedCommand": "/path/to/recorded-command"
}
```
`recorded-command` は実行権限が付与されている必要があります

#### PATH
* chinachu-operator のPATHより継承

#### $1
* recorded data path

#### $2
* program data (JSON)

### Example

#### 録画終了後にエンコードする
```sh
#!/bin/sh

# Chinachu が持っている ffmpeg を使うことができます。
# サポートされている動画形式を調べるには:
# ./chinachu test ffmpeg -formats
# ./chinachu test ffmpeg -encoders
ffmpeg -y -i "$1" \
       -preset:v ultrafast -b:v 2M \
       -profile:a aac_he -b:a 96k -afterburner 1 \
       "$1.mp4" > "$1.txt" 2>&1

exit
```