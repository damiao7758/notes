---
title: 某直播源 App 加密 JS 还原（极速播 / 电视大全）
date: 2025-06-04
tags: [逆向, Android, JS, 直播源]
category: 逆向分析
description: "直播壳子 App 的加密 JS 还原：脱壳、IDA 逆 so、复刻签名算法，最后拿到能直接播的地址。"
---

极速播这类直播壳子，频道源和播放地址都做了加密：JS 文件是密文，接口返回是密文，播放 URL 还得带签名。这篇记录完整的还原链路 —— 从 MT 管理器看文件，到脱壳、IDA 逆 so、复刻算法，最后拿到能直接播的地址。

> 本文仅作安全研究与学习交流，请勿用于商业用途或侵犯他人权益。

## 一、先看 App 里有什么

<picture><source srcset="../assets/2025-06-jsdecode-live/1748933061663-e735930b-d57f-4b32-bae1-90852a789b46.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748933061663-e735930b-d57f-4b32-bae1-90852a789b46.png" alt="用 MT 管理器查看安装包信息" loading="lazy" decoding="async"></picture>

数据目录下的 `databases` 里有 `kdshd.db`：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748933088428-bbbff2c4-be01-49b5-8d0a-8e6d40824ac3.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748933088428-bbbff2c4-be01-49b5-8d0a-8e6d40824ac3.png" alt="databases 目录" loading="lazy" decoding="async"></picture>

这是 SQLite 数据库，用 MT 管理器或 DB Browser 打开就能看到频道、源地址等数据：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748933208954-3f5c3ac5-1103-4c9c-a0d4-04d1a9b97a59.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748933208954-3f5c3ac5-1103-4c9c-a0d4-04d1a9b97a59.png" alt="kdshd.db 里的频道表" loading="lazy" decoding="async"></picture>

`http` 开头的一般能直接播；重点是以 `&pwd=jsdecode` 结尾的，都是加密过的源。

再看 `files` 目录：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748933313136-991bf25d-8944-4b74-9d04-13280624db71.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748933313136-991bf25d-8944-4b74-9d04-13280624db71.png" alt="files 目录下的 js 与 source 列表" loading="lazy" decoding="async"></picture>

`source_list*.txt` 是源列表，`js.zip` 解压后就是上面那几个 js。解压密码在反编译代码里能看到：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748997622423-1fde5253-a397-4d0c-b387-a770697dc75b.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748997622423-1fde5253-a397-4d0c-b387-a770697dc75b.png" alt="反编译看到解压密码" loading="lazy" decoding="async"></picture>

打开 `encrypt_root.js`，内容是纯数字，形如：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748933438487-853aed95-00ab-4c26-9565-6c31296541d4.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748933438487-853aed95-00ab-4c26-9565-6c31296541d4.png" alt="encrypt_root.js 的密文" loading="lazy" decoding="async"></picture>

```
917706 18637 12417 21348 19587 19824 13667 13697 16 24081 20098 ...
```

一眼能看出每个数字都在 0x3FFF 以内，是分块加密后拼接的。

## 二、脱壳与定位解密入口

用 BlackDex 脱壳，得到 `classes.dex` 和 `classes1.dex`，jadx 打开 `classes1.dex`，全局搜索 `decrypt`：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748933662328-112e9680-c726-4915-bee8-d692480b68d9.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748933662328-112e9680-c726-4915-bee8-d692480b68d9.png" alt="jadx 搜索 decrypt" loading="lazy" decoding="async"></picture>

命中的关键方法都在 `com.dsdqjx.tvhd.jsbase.JsLayer.Parser` 里，它负责加载并执行 js：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748933754062-63ec2340-1bc1-48c4-b19a-219ab2927a8b.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748933754062-63ec2340-1bc1-48c4-b19a-219ab2927a8b.png" alt="Parser.getDecryptJs" loading="lazy" decoding="async"></picture>

核心一行是：

```java
return nativeEncrypt.decrypt(assetFileToString(...));
```

再跟进 `NativeEncrypt`：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748933782768-c9195058-ea0f-44e1-9ffe-a61170b98f7a.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748933782768-c9195058-ea0f-44e1-9ffe-a61170b98f7a.png" alt="NativeEncrypt 声明的方法" loading="lazy" decoding="async"></picture>

三个 native 方法：`decrypt`、`encrypt`、`getSalt`，实现都在 `libencrypt.so` 里。

## 三、IDA 逆 decrypt

`alt+t` 搜 `decrypt`，找到 `Java_com_dsdqjx_tvhd_utils_NativeEncrypt_decrypt`：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748933892947-35b1e2ce-ee75-4d40-aa21-3bba48832aa7.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748933892947-35b1e2ce-ee75-4d40-aa21-3bba48832aa7.png" alt="IDA 符号列表" loading="lazy" decoding="async"></picture>

F5 出伪代码，能看出调用了 `get_pubpri_key`、`modular_exponent`、`is_prime`、`base64::decode` 等：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748934150489-da54b37d-7837-4f43-86e2-6e70cbfcc1a1.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748934150489-da54b37d-7837-4f43-86e2-6e70cbfcc1a1.png" alt="decrypt 伪代码" loading="lazy" decoding="async"></picture>

把它丢给 AI 分析，结论是「小模数 RSA + Base64」：固定模数 `n = 12382`，逐个数字做 `c^d mod n` 还原字节，再整体 Base64 解码。注意输入是**空格分隔的十进制数字串**，输出才是原始 JS 文本。

对应 Python 实现：

```python
import base64

# 固定RSA参数
n = 12382       # 模数
phi_n = 12150   # 欧拉函数值

def extended_gcd(a, b):
    """扩展欧几里得算法求模逆元"""
    if b == 0:
        return a, 1, 0
    gcd, x1, y1 = extended_gcd(b, a % b)
    x = y1
    y = x1 - (a // b) * y1
    return gcd, x, y

def mod_inverse(e, phi):
    """计算私钥指数d"""
    gcd, x, _ = extended_gcd(e, phi)
    if gcd != 1:
        return None  # 无逆元
    return x % phi

def rsa_decrypt(ciphertexts, d, n):
    """RSA解密"""
    plain_bytes = []
    for c in ciphertexts:
        # 模幂运算: m = c^d mod n
        m = pow(c, d, n)
        plain_bytes.append(m)
    return bytes(plain_bytes)

def decrypt(ciphertext_str):
    """
    完整解密流程
    输入: 空格分隔的数字字符串 (如 "18616 18998 18516 18585")
    输出: 解密后的原始字符串
    """
    # 1. 选择公钥指数e (需与phi_n互质)
    e = 7  # 示例值，实际需满足gcd(e, phi_n)=1

    # 2. 计算私钥指数d
    d = mod_inverse(e, phi_n)
    if d is None:
        raise ValueError("No modular inverse exists")

    # 3. 转换输入为整数列表
    ciphertexts = list(map(int, ciphertext_str.split()))

    # 4. RSA解密
    decrypted_bytes = rsa_decrypt(ciphertexts, d, n)

    # 5. Base64解码
    try:
        return base64.b64decode(decrypted_bytes).decode('utf-8')
    except:
        return "解密失败: Base64或UTF8解码错误"

    print(f"解密结果: {plaintext}")
```

拿这个脚本读文件跑一遍，输出开头正好是 `function ...`，说明解对了，三个 js 全部还原。

## 四、getSalt：32 字节盐

so 里还有个 `getSalt`，它不是常量，而是运行时用两个数组相减算出来的：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748934361140-e69a4dd6-f479-4bef-a563-ff7f65f1738e.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748934361140-e69a4dd6-f479-4bef-a563-ff7f65f1738e.png" alt="getSalt 伪代码" loading="lazy" decoding="async"></picture>

<picture><source srcset="../assets/2025-06-jsdecode-live/1748934574806-afb24f32-9710-4f82-8a48-c5383baee781.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748934574806-afb24f32-9710-4f82-8a48-c5383baee781.png" alt="getSalt 调用的算法列表" loading="lazy" decoding="async"></picture>

伪代码里的关键一行是 `byte_A6A3C[i] - dword_A6A5C[i]`。这两个数组都在 `.rodata` 里，各 32 个元素，双击跳过去就能抄：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748934688541-5f647cca-944c-46a2-84d4-d11cd49f1ad6.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748934688541-5f647cca-944c-46a2-84d4-d11cd49f1ad6.png" alt="byte_A6A3C 与 dword_A6A5C 的原始数据" loading="lazy" decoding="async"></picture>

补全后跑出来是固定值，正好 32 个字符，符合 AES-256 的 key 长度要求：

```python
# 假设从逆向工程获取的全局数组值（需根据实际二进制文件提取）
byte_A6A3C = [0x67, 0x37, 0x67, 0x37, 0x65, 0x38, 0x67, 0x37, 0x67, 0x34, 0x64, 0x34, 0x67, 0x37, 0x68, 0x61, 0x66, 0x36 ,0x36, 0x30, 0x38, 0x65, 0x36, 0x63, 0x32, 0x62, 0x34
              , 0x67, 0x38, 0x62, 0x63, 0x68]  # 32个字节值
dword_A6A5C = [1, 0xFFFFFFFF, 2, 0xFFFFFFFE, 1, 0xFFFFFFFF, 2, 0xFFFFFFFE,
               1, 0xFFFFFFFF, 2, 0xFFFFFFFE, 1, 0xFFFFFFFF, 2, 0xFFFFFFFE,
               1, 0xFFFFFFFF, 2, 0xFFFFFFFE, 1, 0xFFFFFFFF, 2, 0xFFFFFFFE,
               1, 1, 2, 2, 0xFFFFFFFF, 1, 2, 2]  # 32个4字节整数值


def get_salt():
    """模拟原生代码的盐值生成逻辑"""
    salt_chars = []

    # 模拟32次循环计算
    for i in range(32):
        # 计算：byte_A6A3C[i] - dword_A6A5C[i]
        char_val = (byte_A6A3C[i] - dword_A6A5C[i]) & 0xFF  # 确保结果为单字节
        salt_chars.append(char_val)

    # 转换为字节串
    salt_bytes = bytes(salt_chars)

    # 转换为JNI可用的字符串（模拟NewStringUTF）
    # 注意：实际JNI交互需通过pyjnius等库实现
    return salt_bytes.decode('latin1')  # 使用latin1编码保留所有字节值


# 测试输出
print(f"Generated Salt: {get_salt()}")
# Generated Salt: f8e9d9e9f5b6f8fce7427f4e1a2e9aaf
```

```
Generated Salt: f8e9d9e9f5b6f8fce7427f4e1a2e9aaf
```

## 五、接口解密 decrypt2024

启动时 App 会请求 `get_status2024.php` 拿配置。调用点就在 `StartActivity.initConfig1`，可以看到它把响应体和 `NativeEncrypt.getSalt()` 一起丢给 `AesUtil.decrypt2024`：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748934799075-ce1fe662-3257-4423-a6ba-4ab7c0310c52.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748934799075-ce1fe662-3257-4423-a6ba-4ab7c0310c52.png" alt="StartActivity.initConfig 里的调用点" loading="lazy" decoding="async"></picture>

返回的是一坨 Base64：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748936419197-d005d3d8-ce51-4c14-9e63-8e048a3822c5.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748936419197-d005d3d8-ce51-4c14-9e63-8e048a3822c5.png" alt="Fiddler 抓包（已遮挡源站 IP）" loading="lazy" decoding="async"></picture>

对应 jadx 里的 `AesUtil.decrypt2024`：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748936442294-129ec645-84e9-4f17-a384-96bfd6d148f0.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748936442294-129ec645-84e9-4f17-a384-96bfd6d148f0.png" alt="decrypt2024 实现" loading="lazy" decoding="async"></picture>

逻辑很标准：Base64 解码后，**前 16 字节当 IV，剩下的当密文**，`AES/CBC/PKCS5Padding`，key 就是上一步的盐。

```python
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad
import base64


def decrypt2024(encrypted_str: str, key_str: str) -> str:
    """
    AES-256/CBC/PKCS5Padding解密实现（与Java代码同逻辑）

    参数:
        encrypted_str: Base64编码的密文字符串
        key_str: 32字符长度的密钥字符串

    返回:
        UTF-8解码的明文字符串
    """
    # 验证密钥长度（字符长度32 = 字节长度32）
    if len(key_str) != 32:
        raise ValueError("Key length must be 32 characters for AES-256")

    # Base64解码密文
    decoded_bytes = base64.b64decode(encrypted_str)

    # 分离IV和实际密文（前16字节为IV）
    iv_bytes = decoded_bytes[:16]
    cipher_bytes = decoded_bytes[16:]

    # 准备密钥和IV（UTF-8编码）
    key_bytes = key_str.encode('utf-8')

    # 创建AES解密器
    cipher = AES.new(key_bytes, AES.MODE_CBC, iv_bytes)

    # 执行解密并去除PKCS#7填充
    decrypted_bytes = unpad(cipher.decrypt(cipher_bytes), AES.block_size)

    # 返回UTF-8解码的字符串
    return decrypted_bytes.decode('utf-8')

if __name__ == '__main__':
    try:
        ciphertext = "<fiddler 抓到的 Base64 密文>"
        key = "f8e9d9e9f5b6f8fce7427f4e1a2e9aaf"
        plaintext = decrypt2024(ciphertext, key)
        print("解密结果:", plaintext)
    except Exception as e:
        print("解密失败:", str(e))
```

跑通后能看到明文配置：`sourceData`（jsUrl / commonUrl / sourceVersion）、`banChannels`、广告位、`servTime` 等。

<picture><source srcset="../assets/2025-06-jsdecode-live/1748936531246-47e97671-211f-4d23-9b8d-6d6aa8fcd917.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748936531246-47e97671-211f-4d23-9b8d-6d6aa8fcd917.png" alt="解密后的接口 JSON" loading="lazy" decoding="async"></picture>

## 六、播放地址签名

js 里有 `native_layer.js`，负责给客户端补默认值（默认包名、版本号、IMEI 之类），所以纯本地跑也能凑齐参数：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748941847260-b450ace4-a8e5-4981-b617-eaa9813800fd.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748941847260-b450ace4-a8e5-4981-b617-eaa9813800fd.png" alt="native_layer.js 的默认值" loading="lazy" decoding="async"></picture>

签名规则：`md5(id + app + salt + utk + tmk + version + mac + nwtime + ev)`，然后拼到原 URL 后面，同时把域名换成 `vds` 分发域名。

```python
import hashlib
import urllib.parse
import time
import uuid
import random

def add_sign(origin_url, get_host, get_pkg_name, get_app_version, get_nwtime, get_user_token, get_tm_key):
    """
    生成带签名的播放URL（Python实现）

    参数说明：
    origin_url: 原始URL字符串
    get_host: 获取主机地址的函数（需自定义）
    get_pkg_name: 获取应用包名的函数（需自定义）
    get_app_version: 获取应用版本的函数（需自定义）
    get_nwtime: 获取网络时间戳的函数（需自定义）
    get_user_token: 获取用户令牌的函数（需自定义）
    get_tm_key: 获取时间密钥的函数（需自定义）
    """
    # 1. 提取视频ID
    if "&id=" in origin_url:
        id_start = origin_url.index("&id=") + 4
        id_end = origin_url.index("&", id_start) if "&" in origin_url[id_start:] else len(origin_url)
        video_id = origin_url[id_start:id_end]
    else:
        id_start = origin_url.index("?id=") + 4
        id_end = origin_url.index("&", id_start) if "&" in origin_url[id_start:] else len(origin_url)
        video_id = origin_url[id_start:id_end]

    # 2. 处理原始URL
    lurl = origin_url.replace('&pwd=jsdecode', '')
    host = get_host()  # 自定义获取主机地址

    # 域名路径替换
    lurl = lurl.replace("v.example.com/b7", f"{host}/live1")
    lurl = lurl.replace("v.example.com/c7", f"{host}/live2")

    # 3. 收集签名参数
    app = get_pkg_name()  # 自定义获取应用包名
    version = get_app_version()  # 自定义获取应用版本
    mac = "fu:ck:92:92:ff"  # 固定MAC地址
    nwtime = get_nwtime()  # 自定义获取网络时间戳
    ev = "20250113"  # 固定有效期
    utk = get_user_token()  # 自定义获取用户令牌
    tmk = get_tm_key()  # 自定义获取时间密钥

    # 4. 生成MD5签名
    salt = "shfkaj;al;fajlafjklafhafh;WHLFHWlFHFKhfhihf%338U&873"
    src_key = f"{video_id}{app}{salt}{utk}{tmk}{version}{mac}{nwtime}{ev}"

    # 计算MD5哈希值（小写）
    sign = hashlib.md5(src_key.encode('utf-8')).hexdigest()

    # 5. 编码时间密钥
    en_tmk = urllib.parse.quote(tmk)

    # 6. 拼接最终URL
    play_url = (f"{lurl}&app={app}&version={version}&mac={mac}"
                f"&nwtime={nwtime}&sign={sign}&utk={utk}"
                f"&tmk={en_tmk}&ev={ev}")

    return play_url


# ================== 示例自定义函数实现 ==================
# 注意：以下函数需要根据实际运行环境实现

def get_host():
    """示例：获取主机地址"""
    return "vds.example.cn"


def get_pkg_name():
    """示例：获取应用包名"""
    return "com.example.tvhd"


def get_app_version():
    """示例：获取应用版本"""
    return "1.0.0"


# 实际貌似是服务器快几个小时
def get_nwtime():
    """示例：获取网络时间戳"""
    # 获取当前时间戳（毫秒级），除以1000转换为秒级，并添加偏移量
    current_seconds = int(time.time()) + random.randint(500, 1000)
    return str(current_seconds)


def get_user_token():
    """示例：获取用户令牌"""
    return ""


# GET /live1/xxx.m3u8?id=xxx&app=<包名>&version=<版本>&mac=xx:xx:xx:xx:xx:xx&nwtime=<时间戳>&sign=<32位md5>&utk=&tmk=&ev=20250113
# GET /api/get_status2024.php?listtype=bq&jiagu=baidu&apkinstall=no&app=<包名>&...
# netType=wifi&channel=baidu&ipv6Support=yes&version=<版本>&deviceId=<设备ID>&mac=xx:xx:xx:xx:xx:xx&...
# &key=<32位hex>&desc=<urlencode地区>
def get_tm_key():
    """示例：获取时间密钥"""
    return ""


# ================== 使用示例 ==================
if __name__ == "__main__":
    # 示例原始URL
    # kdsvod://http://v.example.com/b7/zjtv.m3u8?id=zjtv6&pwd=jsdecode
    origin_url = ("http://v.example.com/b7/zjtv.m3u8?id=zjtv3&pwd=jsdecode")

    # 生成带签名的URL
    signed_url = add_sign(
        origin_url,
        get_host,
        get_pkg_name,
        get_app_version,
        get_nwtime,
        get_user_token,
        get_tm_key
    )

    print("生成的签名URL:")
    # signed_url += "@@User-Agent=AppleCoreMedia/1.0.0.16F79 (iPhone; U; CPU OS 11_5 like Mac OS X; zh_cn)@@"+"#91专线"
    print(signed_url)
```

替换 `host`、包名、版本号后访问，播放器直接出画面：

<picture><source srcset="../assets/2025-06-jsdecode-live/1748942026806-68ffb2ca-f33c-4ea7-9f3c-3ea8ddcb8b2f.webp" type="image/webp"><img src="../assets/2025-06-jsdecode-live/1748942026806-68ffb2ca-f33c-4ea7-9f3c-3ea8ddcb8b2f.png" alt="签名后的 m3u8 正常播放" loading="lazy" decoding="async"></picture>

## 小结

整条链路是四层：

1. **壳**：BlackDex 脱壳 + jadx 找 native 入口
2. **so**：小模数 RSA 还原 js 明文，`.rodata` 相减生成 32 字节盐
3. **接口**：AES-256-CBC，IV 藏在密文头部
4. **播放**：MD5 加盐签名，参数取自 js 默认值

挖完之后发现这类「直播大全 / 电视大全」壳子基本同源（同一套 so、同样的 `&pwd=jsdecode` 后缀），换包名换皮而已，所以这套脚本稍改就能通用。
