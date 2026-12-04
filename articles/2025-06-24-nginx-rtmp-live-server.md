---
title: 用 Nginx + nginx-http-flv-module 搭一台自己的直播服务器
date: 2025-06-24
tags: [Nginx, RTMP, HLS, 直播, 运维]
category: 运维
description: "不用 SRS 也不用 Node-Media-Server，一份 Nginx 配置搞定推流、HLS 和网页托管。"
---

想给自己的场景搭个直播，不求复杂，能推能拉就行。试了一圈方案，最后落在 **Nginx + RTMP 模块**这条路上——不用装 SRS、不用装 Node-Media-Server，一个 Nginx 全包了，还能顺带用同一份配置托管网页。

记录一下从零到能看的完整过程，顺便把当时踩的两个坑写清楚。

> 文中服务器 IP、域名、推流码均为占位符。仅作技术记录。

## 一、方案选型

Nginx 本身不支持 RTMP，得加模块。社区有两个：

- `nginx-rtmp-module` —— 老牌，只做 RTMP
- `nginx-http-flv-module` —— 基于前者开发，**多支持 HTTP-FLV**

选后者。它是前者的超集，前者有的功能它都有，还多给一个 HTTP-FLV 输出。HTTP-FLV 相比 HLS 延迟低得多（HLS 至少一个分片时长），浏览器端用 flv.js 就能播，不用等 m3u8 刷新。

代价是得**重新编译 Nginx**——模块不是动态加载的，必须编进去。

## 二、准备环境

以 Ubuntu 24.04 为例，2 核 2G 3M 的小机器足够：

```bash
sudo apt-get update
sudo apt-get upgrade -y

sudo apt-get install -y libpcre3 libpcre3-dev libssl-dev zlib1g-dev \
    gcc wget unzip vim make curl
```

那几个 `-dev` 包是编译 Nginx 需要的：`libpcre3-dev` 给 rewrite 的正则，`libssl-dev` 给 HTTPS，`zlib1g-dev` 给 gzip。

**云服务器记得在安全组放行 `80` 和 `1935`**。1935 是 RTMP 默认端口，不放行的话 OBS 连不上，而且报错信息很不明确，容易误以为是配置写错了。

## 三、拿两个源码包

```bash
# RTMP 模块
wget https://github.com/winshining/nginx-http-flv-module/archive/master.zip
unzip master.zip

# Nginx 本体
wget http://nginx.org/download/nginx-1.17.6.tar.gz
tar -zxvf nginx-1.17.6.tar.gz
```

两个解压到同一级目录即可，编译时用相对路径引模块。

这里用的是 Nginx `1.17.6`。版本不算新，但配这个模块比较稳，没必要追最新。

## 四、编译安装

```bash
cd nginx-1.17.6
./configure --add-module=../nginx-http-flv-module-master
```

`./configure` 走完之后先别急着 `make`，**有个坑必须处理**：

```bash
# 把 objs/Makefile 里的 -Werror 删掉
vim objs/Makefile
```

`-Werror` 会把所有警告当错误。新版 GCC 对老版本 Nginx 的代码会报一堆 warning（比如 `-Wstringop-truncation`、隐式 fallthrough），只要开了 `-Werror` 就直接编译失败。删掉之后正常编：

```bash
make
sudo make install
```

默认装到 `/usr/local/nginx`。

## 五、配置 RTMP

先建好 HLS 切片目录。**这一步和后面的配置必须对上**，不然推流看起来成功了，但拉不到流：

```bash
# 配置里 hls_path 写的是 html/hls，这里就要建 html/hls
mkdir -p /usr/local/nginx/html/hls
mkdir -p /usr/local/nginx/html/hls1
```

然后编辑 `/usr/local/nginx/conf/nginx.conf`，在 `http { ... }` **外面**（和 `http` 同级）加 `rtmp` 块：

```nginx
rtmp {
    server {
        listen 1935;
        chunk_size 4000;

        application live {
            live on;
            allow play all;
            hls on;
            hls_path /usr/local/nginx/html/hls;
            hls_fragment 15s;
            hls_playlist_length 60s;
            hls_cleanup on;
        }

        application hls {
            live on;
            hls on;
            hls_path /usr/local/nginx/html/hls1;
            hls_fragment 15s;
            hls_playlist_length 60s;
        }

        application vod {
            play /opt/video/vod;
        }
    }
}
```

三个 application 的分工：

- **live** —— 纯推流 + 顺带切 HLS
- **hls** —— 专门切 HLS，切片落在 `hls1`
- **vod** —— 点播，直接播 `/opt/video/vod` 下的文件

两个关键参数：

- `hls_fragment 15s` —— 每个 TS 切片 15 秒。**太小会卡**，5 秒的话客户端频繁请求切片，网络稍差就花屏；太大延迟高。15 秒是个折中
- `hls_playlist_length 60s` —— m3u8 里保留 60 秒，也就是 4 个切片。观众能回看最近 1 分钟

`hls_cleanup on` 让 Nginx 自动清理过期切片，不然磁盘会被 TS 文件填满。

## 六、给 HLS 开 HTTP 访问

`rtmp` 块只负责生成切片，浏览器要读到 `m3u8` 还得靠 `http` 块。在 `http { server { ... } }` 里加：

```nginx
location /hls {
    types {
        application/vnd.apple.mpegurl m3u8;
        video/mp2t ts;
    }
    root /usr/local/nginx/html;
    add_header Cache-Control no-cache;
}
```

两个细节：

- **`types` 必须写**。Nginx 默认的 MIME 表里没有 `m3u8` 和 `ts`，不声明的话返回 `application/octet-stream`，部分播放器会拒绝播放
- **`Cache-Control no-cache` 必须加**。m3u8 是实时更新的列表，被浏览器缓存住就一直是旧列表，画面卡在开头不动

`root` 指向 `html`，配合 `location /hls`，实际访问的物理路径就是 `/usr/local/nginx/html/hls`，和 `hls_path` 一致。

## 七、验证配置

```bash
sudo /usr/local/nginx/sbin/nginx -t
# 看到 syntax is ok / test is successful 才算过

sudo /usr/local/nginx/sbin/nginx -s reload
```

浏览器打开 `http://服务器ip`，能看到 Nginx 欢迎页，说明 HTTP 这半通了。

RTMP 那半用 `ss -lntp | grep 1935` 确认端口在监听。

## 八、OBS 推流

OBS 下载：<https://github.com/obsproject/obs-studio/releases>

设置 → 推流 → 自定义：

- **服务器**：`rtmp://服务器ip:1935/live/`
- **推流码**：`stream`

推流码随便起名，Nginx 会按这个名字生成 `stream.m3u8` / `stream-0.ts` 这些文件。所以**推流码和后面播放地址里的文件名必须一致**。

点开始直播，然后在 VLC 里打开：

```
rtmp://服务器ip/live/stream
```

这里有个容易困惑的点：`application` 选了 `live`，但 `live` 里也开了 `hls on`，所以 **`live` 和 `hls` 两个 application 都会切 HLS**，只是切片落在不同目录（`hls` / `hls1`）。想用哪个就在 OBS 里把服务器地址改成对应的：

```
rtmp://服务器ip:1935/live/     → 切片在 html/hls
rtmp://服务器ip:1935/hls/      → 切片在 html/hls1
```

如果两个都开着却只改了一半（比如推 `hls` 但 HTML 里播 `hls/stream.m3u8`），就会出现"推流正常但网页黑屏"——因为 `hls1` 里的切片根本没被 `location /hls` 指到。

## 九、浏览器观看

在 `/usr/local/nginx/html` 下建 `live.html`：

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>直播观看 - Video.js</title>
    <link href="https://vjs.zencdn.net/7.21.0/video-js.css" rel="stylesheet">
    <script src="https://vjs.zencdn.net/7.21.0/video.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/videojs-contrib-hls/6.13.0/videojs-contrib-hls.js"></script>
    <style>.video-js { width: 100%; max-width: 800px; margin: 0 auto; }</style>
</head>
<body>
    <div align="center">
        <video id="live-player" class="video-js vjs-big-play-centered" controls>
            <source src="http://服务器ip/hls/stream.m3u8" type="application/x-mpegURL">
        </video>
    </div>
    <script>var player = videojs('live-player'); player.play();</script>
</body>
</html>
```

访问 `http://服务器ip/live.html` 就能看了。

`source` 的路径要和 `hls_path` 对应上，文件名要和推流码一致。推流码不叫 `stream` 的话，这里也得跟着改。

## 十、踩坑记录

**坑一：`mkdir` 的路径和 `hls_path` 不一致**

网上很多教程写的是 `mkdir -p /tmp/hls`，但配置里 `hls_path` 是 `/usr/local/nginx/html/hls`。目录建错了地方，Nginx 找不到路径就不会写切片——**而且不报错**，`nginx -t` 也是 ok，推流也显示成功，就是拉不到流。这类"静默失败"最难查，建议先把 `error_log` 调成 `info` 看一眼。

**坑二：注释里的时长和实际值不符**

原始笔记里 `hls_fragment 15s` 后面注释写"（5秒）"、`hls_playlist_length 60s` 注释写"（30秒）"——都是改过参数忘了改注释。照注释理解会跑偏，看变量值才准。

**坑三：`-Werror` 编译不过**

不删 `objs/Makefile` 里的 `-Werror`，老版本 Nginx 配新 GCC 基本必挂。

## 十一、还能往上加什么

现在这套是**全裸的**：任何人知道地址就能推流、能拉流。生产环境至少要加三样：

1. **推流鉴权**：在 `application` 里用 `on_publish` 回调校验 token，防止别人往你的服务器推垃圾流
2. **播放鉴权**：`secure_link` 模块给 m3u8 加签名和过期时间
3. **HTTPS**：`location /hls` 走 TLS，不然浏览器混用内容（HTTPS 页面加载 HTTP 流）会被拦

想省事也可以直接上 SRS，它的鉴权和集群方案是现成的。但如果你只是要在自己机器上跑个低延迟直播，这套 Nginx 方案够用，而且顺手就把静态页面托管了。

---

参考：
- <https://github.com/winshining/nginx-http-flv-module>
- <https://blog.csdn.net/qq_16992475/article/details/144150193>
- <https://blog.csdn.net/qq_41839588/article/details/135243881>
