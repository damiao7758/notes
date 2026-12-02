---
title: 某场馆预约小程序接口分析：AES nonce、两类验证码与下单链路
date: 2026-05-06
tags: [Python, 逆向分析, AES, 验证码识别, ddddocr]
---

本文记录一次小程序预约接口的分析过程：从抓包看懂参数结构，到把 nonce 的加密规则推出来，再到处理两类验证码。纯技术复盘。

> 文中域名、appid、密钥、token、用户 ID、身份证号、API Key 全部替换为占位符，代码不可直接运行。请勿用于实际抢占公共资源。

## 一、接口长什么样

小程序走的是 `prod-api` 前缀（RuoYi 系框架的默认命名），关键有三个请求：

| 用途 | 路径 | 说明 |
| --- | --- | --- |
| 拿验证码 + secretKey | `/prod-api/pool/getBlock` | GET，带 nonce |
| 提交订单 | `/prod-api/config/orderRule/placeOrder` | POST |
| 时间戳 | `vv.video.qq.com/checktime` | 第三方，非本站 |

第一个请求的 query 是这样：

```
nonce=<加密串>&poolType=1&platform=2&docType=1&p=wxmini
```

`nonce` 是密文，长度固定（AES 块对齐 + base64）。后面三个参数是明文常量。

## 二、nonce 是怎么拼出来的

抓包看不出规则，只能靠试。思路是：**先猜明文由哪些字段拼成，再猜加密方式**。

猜明文的依据是"服务端要校验什么"——身份、时间、场次。逐个试下来，命中这个顺序：

```python
raw = f"{user_id}:{ts}:{date_fmt}:{hall_id}:{schedule_id}:{platform}"
```

五个字段，冒号分隔：

- `user_id` —— 用户标识
- `ts` —— **毫秒时间戳**
- `date_fmt` —— 日期，注意是 `2026/04/16` 这种**斜杠**格式，不是抓包里的 `2026-04-16`
- `hall_id` / `schedule_id` —— 场馆和场次
- `platform` —— 平台标识

时间戳这一项最容易卡。秒级还是毫秒级、要不要补零，都得试。这里用的是**13 位毫秒**。

加密方式是 AES，ECB 模式、PKCS7 填充、输出 base64：

```python
def aes_encrypt(plaintext: str, key: str) -> str:
    cipher = AES.new(key.encode(), AES.MODE_ECB)
    encrypted = cipher.encrypt(pad(plaintext.encode(), AES.block_size))
    return base64.b64encode(encrypted).decode()
```

**ECB 无 IV**，这跟之前那篇短剧 App 解密是同一套路子——移动端图省事最常选 ECB。

### 两把 key，靠 platform 区分

代码里有两个密钥常量，用哪个取决于 `platform`：

```python
platform = 12 if use_secret else 2
key = KEY_SECRET if use_secret else KEY_NORMAL
```

`platform=2` 走普通密钥，`platform=12` 走 secret 密钥。实测常规流程用 `2` 就够了。这种"一个平台一个密钥"的设计在业务系统里很常见，通常是为了区分端（小程序 / H5 / App）。

## 三、时间戳为什么借第三方

有点反常：时间戳不是本地 `time.time()`，而是去请求腾讯视频的一个接口：

```python
URL_QQ_TIMESTAMP = "https://vv.video.qq.com/checktime?otype=json"

resp = requests.get(URL_QQ_TIMESTAMP, timeout=3)
ts = resp.text[26:36] + "000"
data = json.loads(resp.text.replace("QZOutputJson=", "").rstrip(";"))
global_ip = data.get("ip", "")
```

两个原因：

1. **防本地时钟漂移**。用户机器的系统时间可能不准，服务端校验时间窗（通常几分钟）就会失败
2. **顺带拿到出口 IP**。响应里带 `ip` 字段，这个值后面要加密塞进请求头

返回内容是 JSONP 格式 `QZOutputJson={...};`，所以得剥前缀、去分号再 `json.loads`。`text[26:36]` 是硬切字符串——非常脆，接口一变就废，属于典型的"能跑但不敢动"写法。

`global_ip` 用 `global` 声明在函数里改，模块级变量。能用，但更干净的做法是返回元组。

## 四、secretKey 是服务端下发的

`getBlock` 的响应里有个 `secretKey` 字段。这个 key **不是硬编码的**，每次请求都可能变，专门用来加密验证码坐标：

```python
secret_key = get_json_first(data, "$..secretKey")
encrypted_point = aes_encrypt(json.dumps(pos, separators=(",", ":")), secret_key)
```

所以是**两级密钥**：固定 key 加密 nonce（证明"我是合法客户端"），动态 key 加密业务数据（证明"这次请求没被篡改"）。

`json.dumps` 这里必须加 `separators=(",", ":")`，去掉默认的空格。服务端验签按紧凑格式算，多一个空格就 mismatch——这跟之前 jeecg 那篇 `ensure_ascii=False` 是同一类坑：**序列化格式必须跟服务端逐字节一致**。

响应里同时还有验证码图片（base64）和一个 `token`：

```python
original = get_json_first(data, "$..originalImageBase64")   # 背景图
jigsaw  = get_json_first(data, "$..jigsawImageBase64")      # 滑块/小图
capt_token = get_json_first(data, "$..token")               # 验证码会话 token
tips = get_json_first(data, "$..tips")                      # 提示文案，决定验证码类型
```

`tips` 是关键——它决定这次是滑块还是点选。

## 五、两类验证码

### 滑块：ddddocr 的 slide_match

```python
def slide_recognize(target_bytes, bg_bytes) -> int:
    slide = ddddocr.DdddOcr(det=False, ocr=False, show_ad=False)
    res = slide.slide_match(target_bytes, bg_bytes)
    x, y = res["target"]
    return max(x - SLIDER_WIDTH, 0)
```

`slide_match` 直接在背景图里找小图的匹配位置，返回小图左上角坐标。

**`- 25` 是补偏移**：服务端要的是滑块移动距离，不是缺口位置。滑块初始位置在左侧，拖动距离 = 缺口 x − 滑块宽度。这里硬编码 `25` 当滑块宽度。

这个常量很脆——换个分辨率、换个主题就错。更稳的做法是从 CSS 或者元素尺寸里读，或者用"缺口左侧边缘"来算。

### 点选：交给多模态模型

点选验证码（"请依次点击图中的文字"）用 ddddocr 效果一般，这里换了个思路：把背景图和小图一起丢给视觉模型，让它返回坐标。

```python
resp = client.responses.create(
    model="doubao-seed-2-0-pro-260215",
    input=[{
        "role": "user",
        "content": [
            {"type": "input_image", "image_url": f"data:image/jpeg;base64,{bg_b64}"},
            {"type": "input_image", "image_url": f"data:image/jpeg;base64,{target_b64}"},
            {"type": "input_text", "text": "找出小图在大图中的位置，返回 {\"x\": int, \"y\": int}..."}
        ]
    }]
)
pos = json.loads(resp.output_text)
```

prompt 里写清了三件事，都是踩坑后加上的：

1. **坐标范围**（x 0-310，y 0-155）—— 不说的话模型按原图尺寸算，坐标溢出
2. **小图只有中间一段是图形** —— 两侧是背景，不说明的话模型会对着边缘找
3. **目标可能倾斜**

输出要 `json.loads` 解析成 dict，再交给 `add_14_random` 加随机小数。

## 六、Host-Ip 这个请求头

下单时有个非标准头 `Host-Ip`，值是把 IP 加密后塞进去的：

```python
encrypted_ip = aes_encrypt(global_ip, KEY_NORMAL)
headers = {**COMMON_HEADERS, "Host-Ip": encrypted_ip, "Authorization": token}
```

拿 `getBlock` 时的出口 IP 加密，下单时带回去。用途大概是**风控一致性校验**——确认"拿验证码的"和"提交订单的"是同一个来源。IP 变了就被识别为异常。

也就是说前面借第三方接口取 IP 不是顺手，是这条链路必需的。

## 七、代码里的几个真 bug

原文能跑通，但有几处经不起推敲，记录一下。

### bug 1：`add_14_random` 遇到小数就炸

```python
def add_14_random(num: float) -> float:
    suffix = str(random.random())[2:16]
    return float(f"{num}.{suffix}")
```

思路是"给整数补 14 位随机小数"，防同一坐标重复提交被风控。但拼接用的是字符串模板：

- `num = 100` → `"100.4025123456..."` → `100.4025...` ✅
- `num = 100.5` → `"100.5.4025123456..."` → `float()` 抛 `ValueError` ❌

模型返回的坐标如果是浮点（多模态模型很常见），这里直接崩。正确写法是做加法：

```python
def add_random_fraction(num: float) -> float:
    return num + random.randint(1, 9999) / 10000
```

顺带说，负坐标也会出问题——`f"{-5}.{suffix}"` 得到 `"-5.4025..."`，虽然 `float()` 能解析，但语义上已经乱了。

### bug 2：`x - 25` 可能是负数

滑块靠左时，`slide_match` 给出的 `x` 可能小于 25，减完变负数。服务端收到负的拖动距离必然拒绝。

```python
def slider_distance(gap_x: int, slider_width: int = 25) -> int:
    """服务端要的是拖动距离 = 缺口位置 - 滑块自身宽度"""
    return max(gap_x - slider_width, 0)
```

### bug 3：裸 `except` 吞掉一切

```python
def get_timestamp() -> str:
    try:
        resp = requests.get(URL_TIMESTAMP, timeout=3)
        resp.raise_for_status()
        return parse_ts(resp.text)
    except Exception:          # 别用裸 except，会吞掉 Ctrl-C
        return str(int(time.time() * 1000))
```

`KeyboardInterrupt`、`SystemExit` 都会被吃掉，调试时按 Ctrl-C 都停不下来。至少写成 `except Exception`。

### bug 4：`verify=False` 全局关闭 TLS 校验

```python
requests.get(..., verify=False)
requests.post(..., verify=False)
```

大概是为了绕过某些代理的证书问题。但这等于放弃中间人防护，在公共网络上跑，账号凭证等同于明文传输。

### bug 5：`platform` 传了两份，值还不一样

`generate_nonce` 里 `platform` 是 12 或 2，但 `request_get_block` 里参数硬编码 `platform: 2`：

```python
params = {"nonce": nonce, "poolType": 1, "platform": platform,
          "docType": 1, "p": "wxmini"}
```

如果哪天用 `use_secret=True` 生成 nonce，query 里还是 `platform=2`，两边对不上。应该把 `platform` 提到返回值里一起用。

## 八、完整流程（脱敏版）

```python
import base64
import json
import random
import re
import time

import requests
import urllib3
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from jsonpath import jsonpath

urllib3.disable_warnings()

# ===== 占位符配置，需自行替换 =====
KEY_NORMAL = "<你的-nonce-密钥>"
KEY_SECRET = "<你的-secret-密钥>"
BEARER_TOKEN = "Bearer <你的-token>"
USER_ID = "<你的用户id>"
CHOOSE_DATE = "2026-04-16"
HALL_ID = "240"
SCHEDULE_ID = "980"
TICKET_PRICE_ID = 66
USE_DATE = f"{CHOOSE_DATE} 00:00:00"

TICKET_USERS = [
    {"name": "张三", "id_card": "110101199001011234"},
]

API_HOST = "wapticket.example.org"
URL_GET_BLOCK = f"https://{API_HOST}/prod-api/pool/getBlock"
URL_PLACE_ORDER = f"https://{API_HOST}/prod-api/config/orderRule/placeOrder"

COMMON_HEADERS = {
    "Host": API_HOST,
    "Content-Type": "application/json",
    "Accept": "application/json",
    "xweb_xhr": "1",
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "Referer": "https://servicewechat.com/<appid>/16/page-frame.html",
}

global_ip = ""


def aes_encrypt(plaintext: str, key: str) -> str:
    cipher = AES.new(key.encode(), AES.MODE_ECB)
    return base64.b64encode(cipher.encrypt(pad(plaintext.encode(), AES.block_size))).decode()


def add_random_fraction(num: float) -> float:
    """给坐标补随机小数，避免重复提交被风控；用加法，别用字符串拼"""
    return num + random.randint(1, 9999) / 10000


def get_json_first(data: dict, path: str):
    res = jsonpath(data, path)
    return res[0] if isinstance(res, list) and res else None


def generate_nonce(user_id: str, date: str, hall_id: str,
                   schedule_id: str, use_secret: bool = False):
    ts = str(int(time.time() * 1000))
    platform = 12 if use_secret else 2
    raw = f"{user_id}:{ts}:{date.replace('-', '/')}:{hall_id}:{schedule_id}:{platform}"
    key = KEY_SECRET if use_secret else KEY_NORMAL
    return {"nonce": aes_encrypt(raw, key), "poolType": 1, "platform": platform}, raw


def build_ticket_list():
    return [{
        "status": 0,
        "saleMode": 1,
        "platform": 2,
        "hallId": int(HALL_ID),
        "hallScheduleId": int(SCHEDULE_ID),
        "cinemaFlag": 0,
        "ticketPriceId": TICKET_PRICE_ID,
        "certificate": "1",
        "certificateInfo": u["id_card"],
        "userName": u["name"],
        "useDate": USE_DATE,
        "isChildFreeTicket": 0,
        "realNameFlag": 1,
    } for u in TICKET_USERS]


def request_get_block(nonce: str, platform: int = 2):
    params = {"nonce": nonce, "poolType": 1, "platform": platform,
              "docType": 1, "p": "wxmini"}
    headers = {**COMMON_HEADERS, "Host-Ip": "", "Authorization": BEARER_TOKEN}
    return requests.get(URL_GET_BLOCK, params=params, headers=headers, timeout=10)


def aes_encrypt_point(pos: dict, secret_key: str) -> str:
    # separators 必须去掉空格，否则和服务端算的签名对不上
    return aes_encrypt(json.dumps(pos, separators=(",", ":")), secret_key)


def main():
    global global_ip
    nonce_data, raw = generate_nonce(USER_ID, CHOOSE_DATE, HALL_ID, SCHEDULE_ID)
    print("[原文]", raw)

    resp = request_get_block(nonce_data["nonce"], nonce_data["platform"])
    if resp.status_code != 200:
        print("请求失败:", resp.status_code)
        return

    data = resp.json()
    secret_key = get_json_first(data, "$..secretKey")
    if not secret_key:
        print("无 secretKey:", data)
        return

    tips = get_json_first(data, "$..tips") or ""
    print("[+] 验证码类型:", tips)

    # 这一步识别结果由你自己实现（滑块 / 点选）
    pos = {"x": add_random_fraction(120), "y": add_random_fraction(5)}

    encrypted_point = aes_encrypt_point(pos, secret_key)
    print("[+] 加密坐标长度:", len(encrypted_point))
    print("[+] 解密链路验证完成，未提交订单")


if __name__ == "__main__":
    main()
```

## 九、几点反思

技术上这套东西不复杂：ECB 加密、时间戳、两级密钥、验证码识别，都是老套路。真正值得记的是三个工程细节：

**一是"格式一致"比"算法正确"更容易翻车。** AES 算对了、密钥对了，但 `json.dumps` 多个空格，签名照样不过。这类问题不会报错，只会返回"参数错误"，查起来最费劲。

**二是硬编码的魔法数字迟早出事。** `25` 是滑块宽度、`26:36` 是时间戳切片位置、`0.6` 是人脸阈值——写的时候都有理由，但环境一变就全废。能配置就别硬编码。

**三是坐标类接口要防整数/小数。** `add_14_random` 那个 bug 就是这么来的：看着是"加随机数"，实际是"拼字符串"，类型一变就炸。

最后一句：这类脚本针对的是公共场馆的免费预约名额，本质上是把别人排队的机会挪给自己。写在这里只是技术记录，**不建议真去跑**——一是可能违反平台规则，二是实名信息一旦泄露，麻烦是自己的。
