## 1. Verified Device Information

The following are based on the settings of this topology diagram.
本节的路由器设置基于该网络拓扑。

<div align="center">
<a href="https://oss-global-cdn.unitree.com/static/0ab3a06368464245b30f7f25161f44b8_2965x1395.png" target="_blank">
  <img src="https://oss-global-cdn.unitree.com/static/0ab3a06368464245b30f7f25161f44b8_2965x1395.png" alt="" width="60%">
</a>
</div>

### 1.1 Not Recommended Devices
- Mi Router 4A
- MERCURY D121
- Any device below Wi-Fi 6 standard (excluding Wi-Fi 6)

### 1.2 H3C Magic NX30 Pro

<div align="center">
<a href="https://github.com/user-attachments/assets/e25cac87-dcd3-486b-aac5-d4372144311a" target="_blank">
  <img src="https://github.com/user-attachments/assets/e25cac87-dcd3-486b-aac5-d4372144311a" alt="Unitree LOGO" width="32%">
</a>
<a href="https://github.com/user-attachments/assets/36e032ed-8704-406f-a411-73e3bd71154a" target="_blank">
  <img src="https://github.com/user-attachments/assets/36e032ed-8704-406f-a411-73e3bd71154a" alt="Unitree LOGO" width="32%">
</a>
<a href="https://github.com/user-attachments/assets/64a8272d-cc6d-4976-8d13-37809b077911" target="_blank">
  <img src="https://github.com/user-attachments/assets/64a8272d-cc6d-4976-8d13-37809b077911" alt="Unitree LOGO" width="32%">
</a>
</div>

### 1.3 Nighthawk RAX54v2

<div align="center">
<a href="https://github.com/user-attachments/assets/36d6d8a8-a098-4130-b9c3-df2e66c0d08f" target="_blank">
  <img src="https://github.com/user-attachments/assets/36d6d8a8-a098-4130-b9c3-df2e66c0d08f" alt="Unitree LOGO" width="49%">
</a>
<a href="https://github.com/user-attachments/assets/1eb345f9-3f86-4a6a-9425-50ed71405cf4" target="_blank">
  <img src="https://github.com/user-attachments/assets/1eb345f9-3f86-4a6a-9425-50ed71405cf4" alt="Unitree LOGO" width="49%">
</a>
</div>

### 1.4 ZTE BE5100 Pro+

<div align="center">
<a href="https://github.com/user-attachments/assets/b4fd6ee0-146c-4720-bc31-c74b57a7675d" target="_blank">
  <img src="https://github.com/user-attachments/assets/b4fd6ee0-146c-4720-bc31-c74b57a7675d" alt="Unitree LOGO" width="24%">
</a>
<a href="https://github.com/user-attachments/assets/afc216fb-2828-4df7-8ace-9ab77162b916" target="_blank">
  <img src="https://github.com/user-attachments/assets/afc216fb-2828-4df7-8ace-9ab77162b916" alt="Unitree LOGO" width="24%">
</a>
<a href="https://github.com/user-attachments/assets/04eb6533-7d16-4137-a497-02d7b88c7ade" target="_blank">
  <img src="https://github.com/user-attachments/assets/04eb6533-7d16-4137-a497-02d7b88c7ade" alt="Unitree LOGO" width="24%">
</a>
<a href="https://github.com/user-attachments/assets/72787d85-ed86-43af-8dd0-168b265e3a3e" target="_blank">
  <img src="https://github.com/user-attachments/assets/72787d85-ed86-43af-8dd0-168b265e3a3e" alt="Unitree LOGO" width="24%">
</a>
</div>

And, please replace the content of `unitree_sdk2_python/unitree_sdk2py/core/channel_config.py` with

请将该`unitree_sdk2_python/unitree_sdk2py/core/channel_config.py`文件的内容替换为：

```python
ChannelConfigHasInterface = '''<?xml version="1.0" encoding="UTF-8" ?>
    <CycloneDDS>
        <Domain Id="any">
            <General>
                <Interfaces>
                    <NetworkInterface name="$__IF_NAME__$" priority="default" multicast="default"/>
                </Interfaces>
            </General>
            <Tracing>
                <Verbosity>config</Verbosity>
            <OutputFile>/tmp/cdds.LOG</OutputFile>
        </Tracing>
        </Domain>
    </CycloneDDS>'''

"""
ChannelConfigAutoDetermine = '''<?xml version="1.0" encoding="UTF-8" ?>
    <CycloneDDS>
        <Domain Id="any">
            <General>
                <Interfaces>
                    <NetworkInterface autodetermine=\"true\" priority=\"default\" multicast=\"default\" />
                </Interfaces>
            </General>
        </Domain>
    </CycloneDDS>'''
"""


ChannelConfigAutoDetermine = '''<?xml version="1.0"?>
<CycloneDDS>
  <Domain Id="any">
    <General>
      <Interfaces>
        <NetworkInterface autodetermine="true"/>
      </Interfaces>
      <AllowMulticast>spdp</AllowMulticast>
      <DontRoute>true</DontRoute>
    </General>
    <Discovery>
      <Peers>
        <Peer Address="192.168.123.161"/>
        <Peer Address="192.168.123.164"/>
      </Peers>
    </Discovery>
  </Domain>
</CycloneDDS>'''
```

注意，如果出现问题，那么请将 IGMP 侦听选项打开再进行尝试。
Note: If you encounter any issues, please enable IGMP snooping and try again.


### 1.5 TP-LINK XVR30001

<div align="center">
<a href="https://github.com/user-attachments/assets/b32b988f-4c67-4734-8a9b-fa43b953e47e" target="_blank">
  <img src="https://github.com/user-attachments/assets/b32b988f-4c67-4734-8a9b-fa43b953e47e" alt="Unitree LOGO" width="32%">
</a>
<a href="https://github.com/user-attachments/assets/e32679ca-0418-40f1-b3dc-fad9ceb9e8e9" target="_blank">
  <img src="https://github.com/user-attachments/assets/e32679ca-0418-40f1-b3dc-fad9ceb9e8e9" alt="Unitree LOGO" width="32%">
</a>
<a href="https://github.com/user-attachments/assets/77109347-e067-48eb-a678-34afeec44dce" target="_blank">
  <img src="https://github.com/user-attachments/assets/77109347-e067-48eb-a678-34afeec44dce" alt="Unitree LOGO" width="32%">
</a>
</div>

## 2. Router Network Setup Guide

### 2.0 速率理论分析

本工程至少需要多大的传输速率呢？我们根据带宽需求最高的图片数据传输来计算一下大致的网络传输速率要求。


### 2.1 Wi-Fi评估

如何评估一个Wi-Fi网络的好坏？简单来说，有以下几个指标。
1. 技术标准

  > Wi-Fi 4、5、6、7等，是国际组织对Wi-Fi标准的世代命名，数字越大，代表技术越新，在速度、延迟、多设备连接能力和能效上通常也越强。

  > 此处我们推荐支持 Wi-Fi 6及以上标准的设备。

2. 频段

  > 2.4 GHz：优点：穿墙能力强，覆盖范围广；缺点：信道拥挤（与蓝牙、微波炉等设备冲突），速度较慢，延迟高。

  > 5 GHz：优点：速度快，延迟低，干扰少；缺点：穿墙能力弱。

  > 6 GHz：Wi-Fi 6E引入的新频段，目前干扰少，信道宽，能提供高速度和低延迟，但设备支持和穿墙能力更弱。

  > 为平衡兼容性和速度，我们推荐使用仅 5GHz 频段。

3. 信道与频宽

  > 信道：就像公路上的车道。

  > 信道频宽：相当于车道的宽度。标准允许将多个信道绑定在一起形成更宽的信道，以实现更快的吞吐量。比如 20 MHz：单车道，稳定，抗干扰强；40/80/160 MHz：宽车道，可以同时通过更多数据（速度更快），但更容易受到干扰，且可能干扰他人。

  > 权衡：离路由器近、干扰少时，使用更宽的频宽以获得最高速度；距离远或干扰大时，使用较窄的频宽（如40MHz）可能更稳定。

  > 每个国家和地区所支持的信道列表是不同的，请您查阅该 [WiKi: List_of_WLAN_channels](https://en.wikipedia.org/wiki/List_of_WLAN_channels#5_GHz_(802.11a/h/n/ac/ax/be))以满足自身的配置。
  > 我们推荐 80MHz或160MHz 以上频宽以达到系统所需的数据传输速率。

4. 信号强度
  信号强度是衡量设备接收到的无线信号强弱的直接指标，通常以分贝毫瓦（dBm）为单位，它是一个负值，越接近`0`表示信号越好。`-50 dBm`以上为佳，`-65 dBm`是稳定门槛，低于`-75 dBm`则连接堪忧。

### 2.2 实际设置

当我们拿到路由器之后。首先进行以下配置：
1. 进入路由器管理页面，关闭双频合一选项，将 5GHz Wi-Fi开关单独开启。
2. 无线模式中的信道可以设置为自动。频宽尽可能设置为包含`80mhz`及以上的选项。
  如果您周围的无线网络环境复杂（例如含有大量路由器等无线设备），或者您不相信路由器的自动配置算法，可以手动选择信道与频宽。此处您可以选择一些 Android APP 扫描周围的网络环境。例如，我用过的 APP 有 `Cellular-Z`、`WiFiAnalyzer` 以及 `WiFiman` 等。以下为实际测试结果图， WiFiman （前三张）、WiFiAnalyzer（第四张）：

<div align="center">
<a href="https://github.com/user-attachments/assets/4ba69725-39c4-48a1-9bbb-2de54c3cc1df" target="_blank">
  <img src="https://github.com/user-attachments/assets/4ba69725-39c4-48a1-9bbb-2de54c3cc1df" alt="Unitree" width="24%">
</a>
<a href="https://github.com/user-attachments/assets/929dfd40-cff3-431f-bf28-dde7cc905201" target="_blank">
  <img src="https://github.com/user-attachments/assets/929dfd40-cff3-431f-bf28-dde7cc905201" alt="Unitree" width="24%">
</a>
<a href="https://github.com/user-attachments/assets/e3c3d33d-bb61-4c4e-aa9d-cabb60162d41" target="_blank">
  <img src="https://github.com/user-attachments/assets/e3c3d33d-bb61-4c4e-aa9d-cabb60162d41" alt="Unitree" width="24%">
</a>
<a href="https://github.com/user-attachments/assets/069c387a-e408-49c0-bd4d-5dcdee262a9a" target="_blank">
  <img src="https://github.com/user-attachments/assets/069c387a-e408-49c0-bd4d-5dcdee262a9a" alt="Unitree" width="24%">
</a>
</div>

3. 测试结果分析及解决办法

  > 从左侧第一张图片可以看出当前无线处于 5GHz、160MHz频宽、-37dBm信号强度、物理速率2401Mbps。这个频宽、信号强度以及物理速率相当优异。

  > 第二张图片显示的频谱扫描结果是非常优秀的，周围高信号强度的信号只有我们自身所选用的`AVP5G`Wi-Fi。

  > 而第三张图片显示的频谱扫描结果不算理想：尽管`AVP5G`信号强度不错，但是同信道频谱上有一个重合的更强黄色信号源。同样的，从另外一个 APP `WiFiAnalyzer`的第四张扫描结果图，我们也能看出，更强的黄色信号源是`H3C5G`。

  > 假设此时频谱扫描结果是第三张、第四张截图所示的情况。那么就需要手动在路由器管理页面中，切换至其他信道，避免与其他强信号源争抢信道。例如，可以将信道手动切换至`149-165`信道（这取决于你的地区法规）。当然，最佳的解决办法是立即拔掉`H3C5G`路由器设备的电源🤣。

4. 在配置好路由器后，多个设备已经接入该路由器热点。那么现在通过`iPerf3`工具来测试一下实际速率。以下是测试步骤：

  > 在机器人开发计算单元PC2与用户电脑User PC两端（假设均为Ubuntu系统）安装`iPerf3` 。并在设备PC2上开启服务
   ```bash
     sudo apt update && sudo apt install iperf3
     iperf3 -s
   ```
  > 在用户电脑User PC上开启订阅
   ```bash
     iperf3 -c 192.168.123.164 \
        -t 30 \           # 测试30秒
        -P 4 \            # 4个并行TCP流
        -l 1448 \         # MTU级别包大小
        -O 5 \            # 忽略前5秒的TCP慢启动阶段
        -R \              # 反向测试，让服务端作为发送方
        --get-server-output  # 获取服务端的详细统计
   ```


未完待续。
