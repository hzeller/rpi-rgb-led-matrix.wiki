Welcome to the rpi-rgb-led-matrix wiki!

## Hardware table

Found a set of supported hardware, and working settings for that hardware? Please add it to this table. 


### Panels

| Description | Settings/Notes | Purchase Link | Documentation | 
|-------------|----------------|---------------|---------------| 
| LysonLed P10 Outdoor SMD RGB Led Module 32x16 | Use settings **--led-rows=16 --led-row-addr-type=2 --led-multiplexing=3** | [AliExpress](https://www.aliexpress.com/item/32382300128.html) | N/A | 
| LysonLed P4 Outdoor 64x32 1/8 Scan Kinglight LED Matrix | HUB75 with ABC row addressing, FM6124 shift registers. Use settings --led-panel-type=FM6126A --led-row-addr-type=3 --led-cols=32 --led-chain=2 --led-multiplexing=2 | [AliExpress](https://www.aliexpress.com/item/32808118928.html) 07-2020| Directly wired from RPI Zero W, no breakout or level shifter. Thanks to hzeller et al for clues and contributions and work |
| Waveshare 64x64 4096 Pixels RGB Full-Color LED Matrix Panel | `--led-rows=64 --led-cols=64 --led-brightness=50 --led-pixel-mapper="Mirror:V;Mirror:H"` | [Amazon](https://www.amazon.com/dp/B0B3F7WKJ1?ref=ppx_yo2ov_dt_b_product_details&th=1) 11-2022| Directly wired from PI3, sometimes barely noticeable flicker shows not even sure it's due to voltage |

### Hats

| Description | Notes | Purchase Link |
|---|---|---|
| ElectroDragon | Active, 3 ports based on HZeller's specification. Uses CR1220 battery. | [ElectroDragon](https://www.electrodragon.com/product/rgb-matrix-panel-drive-board-raspberry-pi/) |




## Quick tricks, tips, short scripts


**Video mirror using two progs and a pipe:**

pi@raspberrypi:~/rpi-rgb-led-matrix/examples-api-use $ raspivid -w 128 -h 64 -n -fps 60 -o /dev/null -r - -rf rgb -v -t 0 -hf | sudo ./ledcat