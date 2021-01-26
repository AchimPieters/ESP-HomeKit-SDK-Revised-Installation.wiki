Here is build setup that I use. Note that you need Docker, python 3 and python `pip` tool installed.

1. Create an empty directory and change into it.
2. Download the file [`esp-sdk-dockerfile`](https://github.com/AchimPieters/ESP-HomeKit-SDK-Revised-Installation/releases/download/3.5.0/esp-sdk-dockerfile)

3. Download the file [`esp-rtos-dockerfile`](https://github.com/AchimPieters/ESP-HomeKit-SDK-Revised-Installation/releases/download/3.5.0/esp-rtos-dockerfile)

To find out what is the name of your USB device to put to ESPPORT environment variable, first do `ls /dev/tty.*` before you connect your ESP8266 to USB, then do same command after you have connected it to USB and notice which new device has appeared.

10. Copy wifi.h.sample -> wifi.h and edit it with correct WiFi SSID and password.
11. [Configure settings](https://github.com/AchimPieters/ESP-HomeKit-SDK-Revised-Installation/wiki/Configure-settings)
12. To build an example", first change into `esp-homekit-demo` directory (into it's root directory:
```shell
cd esp-homekit-demo
```
Then build example you want (e.g. `sonoff_basic`) by running
```shell
docker run -it --rm -v "$(pwd)":/project -w /project esp-rtos make -C examples/sonoff_basic all
```
Then flash it (and optionally immediately run monitor)
```shell
make -C examples/sonoff_basic flash monitor
```
NOTE: personally I do a lot of stuff in Docker containers, so I have following helper function in my ~/.bashrc:
```shell
docker-run() {
  docker run -it --rm -v "$(pwd)":/project -w /project "$@"
}
```
Then, to run a container I just do
```shell
docker-run esp-rtos make -C examples/sonoff_basic all
```
