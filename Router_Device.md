## 1. Verified Device Information

The following are based on the settings of this topology diagram.

<div align="center">
<a href="https://oss-global-cdn.unitree.com/static/0ab3a06368464245b30f7f25161f44b8_2965x1395.png" target="_blank">
  <img src="https://oss-global-cdn.unitree.com/static/0ab3a06368464245b30f7f25161f44b8_2965x1395.png" alt="" width="60%">
</a>
</div>

### 1.1 Not Recommended Devices
- Mi Router 4A
- MERCURY D121
- Any device below WiFi 6 standard (excluding WiFi 6)

### 1.2 H3C Magic NX30 Pro

<div align="center">
<a href="https://github.com/user-attachments/assets/e25cac87-dcd3-486b-aac5-d4372144311a" target="_blank">
  <img src="https://github.com/user-attachments/assets/e25cac87-dcd3-486b-aac5-d4372144311a" alt="Unitree LOGO" width="80%">
</a>
<a href="https://github.com/user-attachments/assets/36e032ed-8704-406f-a411-73e3bd71154a" target="_blank">
  <img src="https://github.com/user-attachments/assets/36e032ed-8704-406f-a411-73e3bd71154a" alt="Unitree LOGO" width="80%">
</a>
<a href="https://github.com/user-attachments/assets/64a8272d-cc6d-4976-8d13-37809b077911" target="_blank">
  <img src="https://github.com/user-attachments/assets/64a8272d-cc6d-4976-8d13-37809b077911" alt="Unitree LOGO" width="80%">
</a>
</div>

### 1.3 Nighthawk RAX54v2

<div align="center">
<a href="https://github.com/user-attachments/assets/36d6d8a8-a098-4130-b9c3-df2e66c0d08f" target="_blank">
  <img src="https://github.com/user-attachments/assets/36d6d8a8-a098-4130-b9c3-df2e66c0d08f" alt="Unitree LOGO" width="80%">
</a>
<a href="https://github.com/user-attachments/assets/1eb345f9-3f86-4a6a-9425-50ed71405cf4" target="_blank">
  <img src="https://github.com/user-attachments/assets/1eb345f9-3f86-4a6a-9425-50ed71405cf4" alt="Unitree LOGO" width="80%">
</a>
</div>

### 1.4 ZTE BE5100 Pro+

<div align="center">
<a href="https://github.com/user-attachments/assets/b4fd6ee0-146c-4720-bc31-c74b57a7675d" target="_blank">
  <img src="https://github.com/user-attachments/assets/b4fd6ee0-146c-4720-bc31-c74b57a7675d" alt="Unitree LOGO" width="80%">
</a>
<a href="https://github.com/user-attachments/assets/afc216fb-2828-4df7-8ace-9ab77162b916" target="_blank">
  <img src="https://github.com/user-attachments/assets/afc216fb-2828-4df7-8ace-9ab77162b916" alt="Unitree LOGO" width="80%">
</a>
<a href="https://github.com/user-attachments/assets/04eb6533-7d16-4137-a497-02d7b88c7ade" target="_blank">
  <img src="https://github.com/user-attachments/assets/04eb6533-7d16-4137-a497-02d7b88c7ade" alt="Unitree LOGO" width="80%">
</a>
<a href="https://github.com/user-attachments/assets/72787d85-ed86-43af-8dd0-168b265e3a3e" target="_blank">
  <img src="https://github.com/user-attachments/assets/72787d85-ed86-43af-8dd0-168b265e3a3e" alt="Unitree LOGO" width="80%">
</a>
</div>

And, please replace the content of `unitree_sdk2_python/unitree_sdk2py/core/channel_config.py` with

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

### 1.5 TP-LINK XVR30001

<div align="center">
<a href="https://github.com/user-attachments/assets/b32b988f-4c67-4734-8a9b-fa43b953e47e" target="_blank">
  <img src="https://github.com/user-attachments/assets/b32b988f-4c67-4734-8a9b-fa43b953e47e" alt="Unitree LOGO" width="80%">
</a>
<a href="https://github.com/user-attachments/assets/e32679ca-0418-40f1-b3dc-fad9ceb9e8e9" target="_blank">
  <img src="https://github.com/user-attachments/assets/e32679ca-0418-40f1-b3dc-fad9ceb9e8e9" alt="Unitree LOGO" width="80%">
</a>
<a href="https://github.com/user-attachments/assets/77109347-e067-48eb-a678-34afeec44dce" target="_blank">
  <img src="https://github.com/user-attachments/assets/77109347-e067-48eb-a678-34afeec44dce" alt="Unitree LOGO" width="80%">
</a>
</div>

## 2. Router Network Setup Guide
