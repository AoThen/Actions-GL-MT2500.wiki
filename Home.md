Welcome to the Actions-GL-MT2500 wiki!

单独编译包:https://github.com/AoThen/GL-IPK-Action

# 使用方法

在glinet界面,系统-升级-本地升级,选中`openwrt-mediatek-mt7981-glinet_gl-mt2500-squashfs-sysupgrade.bin`,升级安装即可

# 旁路由设置

方法来源：https://forum.gl-inet.cn/forum.php?mod=viewthread&tid=2626

很多朋友使用openwrt的经验比较少
对于如何手动设置旁路由（旁路网关）的具体方法不是很清楚 所以开一个帖子分享一下
以下方法对于所有集成了luci的openwrt系统都有效 只是不同版本luci界面可能略有差异

旁路由（旁路网关）网络拓扑示意
![image](https://user-images.githubusercontent.com/32790381/221874714-93b1e16b-02ee-4e8e-8420-4d735d7f9b84.png)


从某种意义上说 可以将旁路由（旁路网关）当成局域网内一台普通的设备 和手机 电脑并无不同

## 具体设置

官方界面选择高级设置进入luci界面
![image](https://user-images.githubusercontent.com/32790381/221874958-6029c0a3-4038-43cf-a437-581c804ae563.png)


点击网络>接口 只保留lan接口
![image](https://user-images.githubusercontent.com/32790381/221875041-2b03d56b-0426-459e-9ecf-4b4d0afc8283.png)


编辑lan接口
常规设置
传输协议 静态地址
设备 br-lan
ipv4地址 填主路由同网段的地址，例如主路由地址为192.168.1.1，这里填192.168.1.2或其他任何不冲突的地址即可
ipv4子网掩码 255.255.255.0
ipv4网关 填写主路由地址
![image](https://user-images.githubusercontent.com/32790381/221875114-d9c4a856-94a1-4942-859e-1077d22b4439.png)



高级设置
使用自定义的dns服务器 建议填写公共dns 例如114.114.114.114,我设置的是主网关192.168.1.1
![image](https://user-images.githubusercontent.com/32790381/221875151-d1318e59-8740-46ac-8e3f-f908e324c6da.png)


防火墙设置
无需调整


dhcp服务器
勾选忽略此接口
![image](https://user-images.githubusercontent.com/32790381/221875274-c78b70bd-bf89-4b2b-ab12-ca9413549cfe.png)


ipv6设置 三项禁用
![image](https://user-images.githubusercontent.com/32790381/221875302-6b3bbab6-0c5c-4672-9cb5-7e598e1f02fb.png)


回到接口设置 选择第二个设备选项卡
![image](https://user-images.githubusercontent.com/32790381/221875383-4f24a090-9d66-4a9b-b12f-ddf027d31e87.png)


配置br-lan网桥端口 将eth0和eth1都加入网桥,也可以不加入,我是Lan口接入主路由的Lan口
![image](https://user-images.githubusercontent.com/32790381/221875347-f07d424e-4f18-4418-a857-b91f228ab1d2.png)


网络>防火墙
防火墙设置 只保留lan区域
入站 出站 转发 设为接受
取消勾选 SYN-flood防御
![image](https://user-images.githubusercontent.com/32790381/221875509-99787517-87c4-45df-8e3c-3903f1b42d7b.png)


网络>网络诊断
检查旁路由（旁路网关）网络是否连通
![image](https://user-images.githubusercontent.com/32790381/221875560-bfd3d69b-7d2d-4360-97c2-166a8f4a6085.png)


至此旁路由（旁路网关）就设置好了

如何连接旁路由（旁路网关）

旁路由（旁路网关）想要发挥作用，还需要客户端设备与之连接，主要有以下两种方式：

1.调整主路由dhcp服务器设置，将网关设置为旁路由（旁路网关）地址，这种方法也称为双网关互指，局域网内所有的设备都会通过旁路由（旁路网关）间接连接主路由，进而连接互联网，我并不推荐这种方式。

2.手动设置设备ip地址、网关地址、dns服务器地址。手机、电脑、电视盒子、游戏机都可以手动指定设备的ip地址等，这样做的好处是只有需要拓展功能的设备通过旁路由（旁路网关）连接网络，其他不需要特殊功能的设备，一切如旧，互不影响。这也是我比较推荐的使用旁路由（旁路网关）的方式。

# Docker旁路由使用

防火墙加自定义配置,方法来源:http://blog.ick.im/#/posts/7

```

# 新建 DOCKER-MAN 自定义链
iptables -N DOCKER-MAN
# 挟持 DOCKER-USER 转到 DOCKER-MAN 自定义链
iptables -I DOCKER-USER -j DOCKER-MAN

# 若流量来自 br-lan 放行，目的是 `LAN` 口可以访问容暴露的端口
iptables -A DOCKER-MAN -i br-lan -o docker0 -j RETURN
# 阻止所有新建以及无效的连接。
iptables -A DOCKER-MAN -m conntrack --ctstate NEW,INVALID -o docker0 -j DROP
# 接受容器主动访问的流量，目的是容器能够联网。
iptables -A DOCKER-MAN -m conntrack --ctstate ESTABLISHED,RELATED -o docker0 -j RETURN
iptables -A DOCKER-MAN -j RETURN

```