---
title: Singbox-Anytls-Reality
date: 2026-12-03        # 发布日期
description: '自建协议'
tags: [anytls]     # 标签列表，自动生成分类索引
categories: [Vps]
draft: false                 # 是否为草稿（设为 true 则只在本地显示，不会发布到线上）
---

## 一、Singbox 安装
### 1.1 准备环境
在开始之前，确保你的 VPS 已经安装了 curl。如果提示命令不存在，请先安装：
```bash
apt update && apt install -y curl  # Debian/Ubuntu 无脑推荐Debian就是的了
yum install -y curl              # CentOS
```

### 1.2 下载二进制文件
这里选择1.14.6 x86_64版本：
```bash
wget https://github.com/SagerNet/sing-box/releases/download/v1.14.6/sing-box-1.14.6-linux-amd64.tar.gz && tar zxvf sing-box-1.14.6-linux-amd64.tar.gz && chmod +x ./sing-box-1.14.6-linux-amd64/sing-box
```
- 项目地址：[SagerNet/sing-box](https://github.com/SagerNet/sing-box)




## 二、 配置
### 2.1 准备公私钥、shortId、密码
在填写配置前，我们需要生成节点身份证明：

```bash
./sing-box generate reality-keypair     # 生成公私钥
./sing-box generate rand 8 --hex        # 生成shortId
./sing-box generate rand 16 --base64    # 生成密码
```
> **注意**：运行 `HomeProxy` 中 `REALITY 标识符` 就是前面的shortId

### 2.2 编写config.json
这里开启了sniff嗅探和clash UI面板，目的是为了流量统计(总会出现流量被耗尽的情况，提前预防，方便后续排查)

```json
cat << EOF > config.json
{
      "log": {
        "level": "info",
        "timestamp": true
      },
      "inbounds": [
        {
          "type": "anytls",
          "tag": "anytls-in",
          "listen": "::",
          "listen_port": 443,
          "users": [
            {
              "name": "me",
              "password": "#####密码"
            }
          ],
          "padding_scheme": [
            "stop=8",
            "0=30-30",
            "1=100-400",
            "2=400-500,c,500-1000",
            "3=900-1000",
            "4=900-1000",
            "5=800-1000",
            "6=900-1000",
            "7=900-1000"
          ],
          "tls": {
            "enabled": true,
            "server_name": "#####偷的域名",
            "reality": {
              "enabled": true,
              "handshake": {
                "server": "#####偷的域名",
                "server_port": 443
              },
              "private_key": "#####私钥",
              "short_id": [
                "#####shortId"
              ]
            }
          }
        }
      ],
      "outbounds": [
        {
          "type": "direct",
          "tag": "direct"
        }
      ],
      "route": {
        "rules": [
          {
            "action": "sniff"
          }
        ]
      },
      "experimental": {
        "clash_api": {
          "external_controller": "127.0.0.1:9090",
          "secret": "123..."
        }
      }
}
EOF
```

### 2.3 进阶：如何优雅地“偷”证书

为了提高隐蔽性，我们需要寻找优选的 `dest` 域名。相比于常用的微软或苹果，我们可以找同网段的冷门域名：

1.  打开 [bgp.tools](https://bgp.tools/)。
2.  输入你的 **VPS IP** 并回车。
3.  点击 **DNS** 选项卡，选择 **Show Forward DNS**。
4.  在列表中挑选几个同网段域名，点击进入网站。
5.  **关键步骤**：按 `F12` 打开开发者工具，检查证书是否支持 **TLS 1.3** 以及 **X25519** 算法。

> **好处**：同网段域名物理距离近（延迟常在 1ms 内），“偷”证书的速度飞快，隐蔽性极强。

### 2.4 启动与验证

```bash
# 前台运行服务
./singbox run -c config.json

# 后台运行服务
nohub ./singbox run -c config.json > singbox.log 2>&1 &
```


## 三、 流量统计面板

### 3.1 防火墙放行 443、8080 端口

确保你的系统和云服务商后台都放行了 TCP 443 端口。若使用 `firewall`：

```bash
sudo firewall-cmd --zone=public --add-port=8080/tcp --permanent
sudo firewall-cmd --zone=public --add-port=443/tcp --permanent
sudo firewall-cmd --reload
```

### 3.2 下载二进制文件
这里选择2.6.2 x86_64版本：

```bash
wget https://github.com/zhf883680/clash-traffic-monitor/releases/download/v2.6.2/traffic-monitor-linux-amd64 &&  chmod +x ./traffic-monitor-linux-amd64

# 后台运行服务
nohub ./traffic-monitor-linux-amd64 > traffic-monitor.log 2>&1 &    #观察日志出现listen :8080类似的字样即可，这里会出现某些老cpu不支持加密指令的问题，导致无法使用通用版本的二进制文件，此时可以拉取GitHub仓库自行去掉相关指令进行编译，交给AI即可
```
> **注意**：流量统计面板是直接暴露8080端口，需要进行防火墙白名单设置，或者自行修改源码让其监听127.0.0.1，做好防护

- 项目地址：[zhf883680/clash-traffic-monitor](https://github.com/zhf883680/clash-traffic-monitor)

___
