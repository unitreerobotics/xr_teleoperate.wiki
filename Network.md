## Simple Summary of Network Communication
## 网络通信简略总结

| Device Perspective | 设备视角 | Description | 描述 |
| :--- | :--- | :--- | :--- |
| **End-User Device Receiving Data** | **用户电脑接收数据** | 1. I need to know my own MAC and IP addresses to determine if the data is intended for me.<br>2. If the destination MAC is for me (or is a broadcast MAC), process it further; otherwise, discard the frame.<br>3. If the destination IP is for me, process it further; otherwise, discard the packet.<br>4. Deliver the data to the correct application based on the protocol and port number. | 1. 我要知道自己的 MAC 地址和 IP 地址，以便判断数据是否是发给我的。<br>2. 如果目标 MAC 是发给我的（或者是广播 MAC），继续处理，否则丢弃该帧。<br>3. 如果目标 IP 是发给我的，继续处理，否则丢弃该数据包。<br>4. 根据协议和端口号将数据交给正确的应用程序处理。 |
| **End-User Device Sending Data** | **用户电脑发送数据** | 1. I need to know my own IP address and the destination IP address.<br>2. If the routing table determines the target IP is on the same subnet as a network interface, obtain the target's MAC address directly via ARP and send the packet out through that interface.<br>3. If the routing table determines the target IP is not on the same subnet, obtain the gateway's MAC address via ARP and send the packet to the default gateway (for forwarding).<br>4. If no matching route is found in the routing table, discard the packet or return an error. | 1. 我要知道自己的 IP 地址和对方的 IP 地址。<br>2. 如果通过路由表判断目标 IP 和某个网卡在同一子网，那么直接通过 ARP 获取对方的 MAC 地址，从该网卡发出去。<br>3. 如果通过路由表判断目标 IP 不在同一子网，那么通过 ARP 获取网关的 MAC 地址，并将数据包发给默认网关（由它进行转发）。<br>4. 如果路由表中找不到匹配的路由，丢弃数据包或返回错误。 |
| **Router (Network Layer)** | **（网络层）路由器** | 1. The packets I receive must have an IP header (IP address).<br>2. Look up the mapping relationship in the routing table.<br>3. If a route is found, forward the packet out the specified interface according to the routing decision.<br>4. If no route is found, return an "Destination Unreachable" packet. | 1. 我收到的数据包必须有 IP 头（IP 地址）。<br>2. 通过路由表查找映射关系。<br>3. 查到了就按照路由查询结果从指定的端口发出去。<br>4. 查不到就返回 "目的地不可达" 数据包。 |
| **Switch (Data Link Layer)** | **（数据链路层）交换机** | 1. The frames I receive must have a destination MAC address.<br>2. Look up the mapping relationship in the MAC address table.<br>3. If the MAC address is found in the table, forward the frame out the associated port.<br>4. If the MAC address is not found (unknown), flood the frame out of all ports (except the receiving port). | 1. 我收到的数据帧必须有目标 MAC 地址。<br>2. 通过 MAC 地址表查询映射关系。<br>3. 查到了就按照映射关系从指定的端口发出去。<br>4. 查不到（未知单播）就从除接收端口外的所有端口广播出去。 |

## xr_teleoperate related information
## 与 xr_teleoperate 相关的总结

1. 要想用户电脑和机器人内置开发电脑（PC1、PC2等）进行通信，那么它们需要处于同一局域网。宇树机器人内置的运算单元 IP 地址均在 `192.168.123.*` 网段。
因此，用户电脑需要同样需要位于该局域子网才能进行通信。这其中的方式可以有：

    1.1 用户电脑直接通过网线连接到宇树机器人RJ45网口（内置开发电脑通过交换机与该网口相连）。并将用户电脑（网线连接的）有线网卡的IP地址设置到 `192.168.123.*/24` 网段下。这样，就可以满足：通过路由表判断目标 IP 和该有线网卡在同一子网，那么直接通过 ARP 获取对方的 MAC 地址，从该网卡发出去。这也是[宇树官方文档](https://support.unitree.com/home/zh/G1_developer/quick_development)的推荐做法：将电脑 USB Ethernet 地址设置为与机器人同一网段，如在 Address 中输入 `192.168.123.222`，子网掩码输入`255.255.255.0`。

    > 1.1配图 ![_home_unitree_Pictures_g1wifi2](https://github.com/user-attachments/assets/0d236ebe-d37b-4241-8b9b-42368b10d1bb)


    1.2 用户电脑网线连接到路由器某LAN口，机器人RJ45网口有线连接到路由器另一LAN口。在不更改宇树机器人IP的情况下，将路由器局域网设置到`192.168.123.*/24`网段（用户电脑的IP地址由路由器的DHCP服务器提供）。这是本仓库 WiKi [Router](https://github.com/unitreerobotics/xr_teleoperate/wiki/Router_Device)文章中的路由器配置做法。配置完成后，路由器所有LAN口可视为与宇树机器人相同局域网接口。这同样可以满足：用户电脑通过路由表判断目标 IP 和该有线网卡在同一子网，那么直接通过 ARP 获取对方的 MAC 地址，从该网卡发出去。

    1.3 用户电脑无线 WiFi 连接到路由器WLAN，机器人RJ45网口有线连接到路由器另一LAN口。一般路由器的WLAN和有线LAN口本质上提供的是同一种服务——接入同一个局域网（访客网络除外）。因此，此情况与1.2类似。这就满足了：用户电脑通过路由表判断目标 IP 和无线网卡在同一子网，那么直接通过 ARP 获取对方的 MAC 地址，从该网卡发出去。将配置到 `192.168.123.*/24` 网段的路由器（用户电脑的IP地址由路由器的DHCP服务器提供）固定到宇树机器人上，便可以快速实现一个无线接入。

    > 1.2与1.3配图 
![_home_unitree_Pictures_g1wifi3](https://github.com/user-attachments/assets/a111af87-2424-45b4-982c-e3e409b18cd5)


    1.4 宇树机器人在用户开发单元（如PC2）上具备一个[无线网卡（一般来说它是默认关闭的）](https://support.unitree.com/home/zh/G1_developer/FAQ)。该网卡开启后有两种用法。本条介绍第一种，AP模式。AP模式就是将电脑的无线网卡变身为一个无线热点，自身发出Wi-Fi信号供其他设备连接，从而共享网络或创建局域网。一般来说，不建议将无线网卡的IP网段设置为同样的`192.168.123.*/24`下。原因是一旦这样做了，用户开发单元在发送数据包时，路由表容易发生混乱：通过路由表判断目标 IP 和两个网卡均在同一子网。一旦选择了错误的网卡设备（比如Metric更低的有线网卡），那么另一个无线网卡所在的网络将无法正常收到数据包。解决方法：将无线网卡AP桥接至有线网卡。桥接就是将两个网卡（如有线和无线）在系统内部虚拟成一个“交换机”，让它们处于同一局域网，从而解决路由冲突问题。您可以查阅该文档[Bridged_Wireless_Access_Point](https://github.com/morrownr/USB-WiFi/blob/main/home/AP_Mode/Bridged_Wireless_Access_Point.md)获得更多该方面的信息。遗憾的是，由于 CycloneDDS 的一些特性，我在此失败了。欢迎您能给出更好的解法。

    > 1.4配图 ![_home_unitree_Pictures_g1wifi4](https://github.com/user-attachments/assets/6f31a18b-7a28-42bc-80ab-be7b85f32926)


    1.5 未完待续.