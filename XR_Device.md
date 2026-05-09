## 1. Verified Device Information
### 1.1 Apple Vision Pro
- all is fine. Now we use vision OS `2.3.2`
### 1.2 PICO 4 Ultra
- system version: `5.14.4.u`
- browser version: `4.0.34`
### 1.3 PICO 4 Ultra Enterprise
- device1
  - system version: `5.14.4.u`
  - browser version: [`4.0.28(beta)`](https://github.com/unitreerobotics/xr_teleoperate/issues/53) or `4.0.34`
- device2
  - system version: `5.15.5.u`
  - browser version: `4.0.38`
### 1.4 [Quest 3](https://github.com/unitreerobotics/xr_teleoperate/issues/32)
- System version: `62.0.0.273.343.570372087`
- OS version: `SQ3A.220605.009.A1)`
### 1.5 Quest 3s
- system version: `v78.0 1057840091500610`
- browser version: `38.2.0.13.53.728503412`
- chromium version: `134.0.6998.196`

## 2. [ADB Reverse Port Forwarding for Quest or Pico](https://github.com/unitreerobotics/xr_teleoperate/issues/32)
These are some of my notes on ADB reverse port forwarding for Quest. I hope they can be of some help to you.

1. Download [ADB tools](https://developer.android.com/tools/releases/platform-tools) and extract them.

```bash
(base) unitree@unitree:~/Downloads/platform-tools-latest-linux/platform-tools$ ls
adb  etc1tool  fastboot  hprof-conv  lib64  make_f2fs  make_f2fs_casefold  mke2fs  mke2fs.conf  NOTICE.txt  source.properties  sqlite3
```
2. Connect the XR device to the PC via USB and execute the following command:
```bash
$ sudo ./adb devices
[sudo] password for unitree: 
* daemon not running; starting now at tcp:5037
* daemon started successfully
List of devices attached
2G0YC1ZF9J0D9D	unauthorized
```
If `unauthorized` appears, it means the XR device has not been authorized. Put on the XR device and click "Allow" in the pop-up window asking for USB debugging permission. Then execute the command again:
```bash
$ sudo ./adb devices
List of devices attached
2G0YC1ZF9J0D9D	device
```
Start ADB port reverse forwarding by executing:
```bash
$ sudo ./adb -s 2G0YC1ZF9J0D9D reverse tcp:8012 tcp:8012
8012
```
You can verify the result using:
```bash
$ sudo ./adb -s 2G0YC1ZF9J0D9D reverse --list
UsbFfs tcp:8012 tcp:8012
```
Configure local HTTPS using a self-signed certificate, this step fuction same as [2.2.3 create certificate](https://github.com/unitreerobotics/avp_teleoperate)
```bash
$ openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout key.pem -out cert.pem
```
If you want to use Wireless Network Reverse Port Forwarding:
```bash
$ sudo ./adb shell ifconfig wlan0
wlan0     Link encap:UNSPEC    Driver cnss_pci
          inet addr:your_xr_device_ip  Bcast:192.168.123.255  Mask:255.255.255.0 
          inet6 addr: ***** Scope: Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:136560 errors:0 dropped:0 overruns:0 frame:0 
          TX packets:115802 errors:0 dropped:0 overruns:0 carrier:0 
          collisions:0 txqueuelen:3000 
          RX bytes:156741122 TX bytes:77421476
$ sudo ./adb tcpip 5566
restarting in TCP mode port: 5566
$ sudo ./adb connect your_xr_device_ip:5566
connected to your_xr_device_ip:5566
$ sudo ./adb devices
List of devices attached
your_xr_device_ip:5566	device
$ sudo ./adb -s your_xr_device_ip:5566 reverse tcp:8012 tcp:8012
8012
$ sudo ./adb -s your_xr_device_ip:5566 reverse --list
host-28 tcp:8012 tcp:8012
```