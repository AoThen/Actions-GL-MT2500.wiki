Welcome to the Actions-GL-MT2500 wiki!

单独编译包:https://github.com/AoThen/GL-IPK-Action


# 旁路由设置

方法来源：https://forum.gl-inet.cn/forum.php?mod=viewthread&tid=2626

Lan链接电脑,设置好管理员密码,再去Luci界面,接口里,删除其他接口,保留br-lan的Lan接口,防火墙打开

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