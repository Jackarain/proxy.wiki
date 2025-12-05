前面介绍了 [在路由器上创建全局代理模式科学上网](https://github.com/Jackarain/proxy/wiki/%E5%9C%A8%E8%B7%AF%E7%94%B1%E5%99%A8%E4%B8%8A%E5%88%9B%E5%BB%BA%E5%85%A8%E5%B1%80%E4%BB%A3%E7%90%86%E6%A8%A1%E5%BC%8F) ，本文介绍如何在 Openwrt 路由器上通过 TPROXY 使用 proxy_server 科学上网。

要使用透明代理实现全局，只需要参数路上添加

```
server_listen=0.0.0.0:1080
auth_users=
proxy_pass=https://jack:1111@example.remote.com:443
proxy_pass_ssl=true
http_doc=/tmp/
disable_udp=true
transparent=true # 启用这个参数即可
```

然后就是启用 linux 的 TPROXY 功能，默认 openwrt 的内核没有编译 TPROXY 功能，需要执行下面命令安装 TPROXY 内核模块:
```bash
opkg install kmod-nft-tproxy
```

然后使用 ip / nft 命令，配置 TPROXY 透明代理:
```bash
# 添加了一条路由规则，意思是：所有被标记（fwmark）为1的数据包，将使用路由表100进行路由。
ip rule add fwmark 1 lookup 100

# 将所有发往本地（local）的默认流量路由到环回设备（lo）。
# 这意味着，被标记为1的数据包（使用表100）将被路由到本地环回设备，从而由本地进程处理。
ip route add local default dev lo table 100

# 若 nftables 中没有 ip/mangle 表，则通过 nft 添加 mangle 表。
nft add table ip mangle

# 在 mangle 中添加 PREROUTING
nft add chain ip mangle PREROUTING { type filter hook prerouting priority mangle\; policy accept\; }

# 在 mangle 中的 PREROUTING 添加针对 xxx.xxx.xxx.0/24 这个网段的 TPROXY 规则，设置 mark 为 0x1
# 这样一来，这个网段将自动通过 TPROXY 的 1080 端口透明代理。
nft add rule ip mangle PREROUTING ip protocol tcp ip daddr xxx.xxx.xxx.0/24 meta mark set 0x1 tproxy to :1080 accept

# 可自行添加其它各种国外地址段, 可通过 https://bgp.he.net/ 查询一些企业组织的 ip 段，然后使用上述命令添加到 PREROUTING 中。
```

也可以通过创建一个 nftset 的 IP 集合，然后通过 nft 设置这个 set 的 mark 为 1 并通过 tproxy 出去，然后再通过 dnsmasq 将被阻止的域名解析的 IP 自动添加到这个 IP 集合，从而实现自动科学上网，只需要维护 dnsmasq 的域名列表即可，具体做法有空再介绍。。。



