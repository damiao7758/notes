---
title: 自动登录 + OCR 比对订单：把人工核对报表这件事自动化
date: 2025-09-11
tags: [Python, OCR, JeecgBoot, 自动化, pytesseract]
category: 自动化
description: "运营手工核对订单号与支付截图太枯燥，用自动登录加 OCR 把一百条半小时压到几秒。"
---

需求来自一件很枯燥的活：一个报单后台，运营手动录入订单号和金额，同时要上传一张支付截图。理论上两者应该一致，但总有人录错、传错图。人工一条条比对，一百条就是半小时，还容易看漏。

所以写了个脚本：用 OCR 认验证码自动登录，拉出订单列表，再把每条订单的支付截图下载下来 OCR 一遍，比对订单号和实付金额，不一致的打出来。

技术栈没什么花样——`requests` + `pytesseract` + `jsonpath`。但真写起来坑不少，尤其是**比对逻辑本身一开始是失效的**，这个后面单独说。

> 文中地址、账号、密钥均为占位符。仅作技术记录。

## 一、整体链路

```
获取验证码图片 → OCR 识别 4 位数字 → 携带验证码登录 → 拿 token
    → 拉项目列表（筛当月） → 用户选项目 → 拉订单列表（分页）
        → 逐条下载 imgPath → OCR 提取订单号/金额 → 与服务端字段比对
```

每一层都要过 JeecgBoot 的签名校验，所以先解决签名。

## 二、JeecgBoot 的 X-Sign：MD5(参数JSON + 密钥)

JeecgBoot 的签名规则本身很简单，难的是**必须和 Java 端字节级一致**：

```python
def get_x_sign(params):
    p = {k: v for k, v in params.items() if k != "_t"}
    ordered = OrderedDict(sorted(p.items()))
    payload = json.dumps(ordered, separators=(",", ":"), ensure_ascii=False)
    return hashlib.md5((payload + SIGN_SECRET).encode("utf-8")).hexdigest().upper()
```

三个细节：

- **参数排序**：Java 用 `SortedMap`，Python 用 `sorted(params.items())` 才能对齐
- **分隔符**：`separators=(",", ":")`，默认的 `", "` 和 `": "` 会多出空格，签名直接错
- **`ensure_ascii=False`**：这个最容易漏。`json.dumps` 默认把中文转成 `\uXXXX`，而 Java 的 `JSONObject.toJSONString` **不转义非 ASCII**。参数里一旦有中文（比如项目名"11月项目（1）"），签名就对不上

实测这两者的差异：

```
ensure_ascii=True : {"name":"11\u6708\u9879\u76ee\uff081\uff09",...}  -> F468023D...
ensure_ascii=False: {"name":"11月项目（1）",...}                       -> 8CFB5E96...
```

参数全 ASCII 时两者结果相同，所以这个问题只会在特定请求上暴露，很难查。

原版代码在签名函数里直接 `del params["_t"]`，会顺手改掉调用方的 dict。这里改成过滤而非删除——签名函数不该有副作用。

## 三、验证码登录：OCR 认 4 位数字

JeecgBoot 的验证码接口返回的是 base64 data URL，得先剥掉前缀再解码：

```python
def code_ocr(src):
    if "," in src:
        src = src.split(",", 1)[1]
    image = Image.open(BytesIO(base64.b64decode(src)))
    return ocr_image(image).replace(" ", "").strip()
```

原版是先写到 `D:\v_code.jpg` 再读回来，纯属多余，PIL 可以直接从内存开。这种写法还带了个副作用：并发跑两个实例会互相覆盖临时文件。

识别结果必须正好 4 位才继续，否则换一张重试：

```python
def login_with_ocr():
    for i in range(1, MAX_RETRY + 1):
        code, check_key = fetch_verify_code()
        if len(code) != 4:
            print(f"第 {i} 次识别结果 {code!r} 不是 4 位，重试")
            continue
        if login(code, check_key):
            return True
    raise RuntimeError(f"重试 {MAX_RETRY} 次仍未登录成功")
```

原版这里是**递归调用自己**：`if len(ocr_code) != 4: get_verify_code()`。验证码连着认错几次就 `RecursionError`，而且失败路径上一直往里压栈。改成循环干净得多。

`checkKey` 有个坑：它既是验证码请求的路径参数，又是登录请求体里的字段，两者必须对应同一张图。所以 `fetch_verify_code` 返回 `(验证码, checkKey)` 一起往下传，而不是各自生成。

## 四、拉订单列表：jsonpath 挖字段

JeecgBoot 的列表返回是 `{"result": {"records": [...], "total": N}}`。用 `$..records` 递归查会拿到**嵌套一层的 list**：

```python
r = jsonpath(data, "$..records")   # -> [[{...}, {...}]]  注意是 list 套 list
```

原版没处理这层嵌套，好在后面 `for item in lists` 恰好遍历到内层 list，又 `jsonpath(item, "$..orderNo")` 再取一次，误打误撞能跑。但这种"能跑"很脆，换个 jsonpath 库版本就崩。显式拆开更稳：

```python
batch = jsonpath(js, "$..records") or []
batch = batch[0] if batch and isinstance(batch[0], list) else batch
```

另一个问题是**只取了第一页**：`"pageNo": "1", "pageSize": "100"`。订单超过 100 条就开始漏，而且是静默漏——你还以为全比完了。既然要做核对，就必须翻页拉全量。

## 五、OCR 认订单截图：正则是最脆的一环

支付截图长这样：`订单编号 202509110001 复制` / `实付款 ¥19.90`。OCR 出来的文本里，中文之间常常被插入空格，所以正则里得用 `\s*`：

```python
m_pay = re.search(r"实\s*付\s*款\s*[¥￥]\s*(\d+(?:\.\d+)?)", text)
m_no  = re.search(r"订\s*单\s*编\s*号\s*(\d+)", text)
```

原版写死的是 `r'订 单 编 号 (\d+) 复 制'`——要求 OCR 恰好输出**单个空格**并且**带上"复制"按钮文字**。少一个空格、少"复制"两个字，就认不出来，然后 `order_id = None`，接着被当成"不一致"报出去。

实测三种 OCR 结果下的命中情况：

| OCR 输出 | `订 单 编 号 (\d+) 复 制` | `订\s*单\s*编\s*号\s*(\d+)` |
|---|---|---|
| `订单编号 202509110001 复制` | ✗ | ✓ |
| `订 单 编 号 202509110001 复 制` | ✓ | ✓ |
| `订 单 编 号 202509110001` | ✗ | ✓ |

**"识别失败"和"真的不一致"必须区分开**，否则满屏误报，脚本就没用了。

## 六、最致命的 bug：字符串和数字比大小

原文的比对是一行：

```python
if orderNo != order_id or price != payment:
    print("检测到订单有疑问……")
```

看起来没问题，实际上**永远为真**，也就是每一单都会被报成异常。原因有两个：

1. `orderNo` 来自 `response.json()`，是 **int**；`order_id` 来自正则 `(\d+)`，是 **str**
2. `price` 来自 JSON，是 **float `19.9`**；`payment` 来自正则，是 **str `"19.90"`**

```python
rec = {"orderNo": 202509110001, "price": 19.9}
ocr_no, ocr_pay = "202509110001", "19.90"

rec["orderNo"] != ocr_no    # True  int vs str，永远不等
rec["price"]   != ocr_pay   # True  19.9 vs "19.90"，永远不等
```

注意第二行：就算都转成字符串，`"19.9" != "19.90"` 依然不等。金额必须**按数值比**，还得留浮点容差。

改成两个字段独立判：

```python
def mismatch(row):
    bad = []
    if row["ocrOrderNo"] is None:
        bad.append("订单号未识别")
    elif row["orderNo"] != row["ocrOrderNo"]:
        bad.append(f"订单号 {row['orderNo']} != {row['ocrOrderNo']}")

    if row["ocrPrice"] is None:
        bad.append("金额未识别")
    else:
        try:
            if abs(float(row["price"]) - float(row["ocrPrice"])) > 0.001:
                bad.append(f"金额 {row['price']} != {row['ocrPrice']}")
        except (TypeError, ValueError):
            bad.append(f"金额无法比较: {row['price']} vs {row['ocrPrice']}")
    return bad
```

拆开的好处是报告能说清**到底哪项不对**——原版只会笼统说"有疑问"，运营还得自己再去看一遍。

顺带一个同类问题：`parse_project` 里写的是 `json.loads(json_data)`，但传进来的 `response.json()` 已经是 dict 了，直接 `TypeError: the JSON object must be str, bytes or bytearray, not dict`。

```python
try:
    json.loads({"success": True})
except TypeError as e:
    print(type(e).__name__, e)
# TypeError: the JSON object must be str, bytes or bytearray, not dict
```

这段代码在原文里没被调用（`getAllProject()` 是注释掉的），所以一直没炸出来。

## 七、还有几处小坑

- **`if 'result' in response.text`** 用字符串包含判断响应是否成功，`"result"` 出现在错误信息里也会误判。应该查 `response.json().get("success")`
- **硬编码凭据**：原文明文写着数据库/登录密码、手机号、`D:\Tesseract-OCR\` 路径。这些全部挪到环境变量
- **`field` 参数里的 `xxx...`** 是占位没填完，会影响返回字段。得显式列出需要的字段
- **没有 `timeout`**：`requests` 默认无限等待，网络一卡整个脚本挂死
- **`getAllProject()` 的返回值没人用**：算出来 `project` 就扔了，属于半成品

## 八、完整脚本

```python
import base64
import hashlib
import json
import os
import re
import time
from collections import OrderedDict
from datetime import datetime
from io import BytesIO

import pytesseract
import requests
from PIL import Image, ImageFilter
from jsonpath import jsonpath

BASE_URL = os.getenv("JEECG_BASE_URL", "https://your-host.example.com").rstrip("/")
USERNAME = os.getenv("JEECG_USER", "")
PASSWORD = os.getenv("JEECG_PASS", "")
SIGN_SECRET = os.getenv("JEECG_SIGN_SECRET", "")
TESSERACT_CMD = os.getenv("TESSERACT_CMD", "/usr/bin/tesseract")
MAX_RETRY = 5
PAGE_SIZE = 100

pytesseract.pytesseract.tesseract_cmd = TESSERACT_CMD
access_token = ""


def now_ts():
    sec = time.time()
    return int(sec * 1000), int(sec), datetime.now().strftime("%Y%m%d%H%M%S")


def get_x_sign(params):
    """不修改传入的 dict —— 原版在这里 del params["_t"]，会污染调用方"""
    p = {k: v for k, v in params.items() if k != "_t"}
    ordered = OrderedDict(sorted(p.items()))
    payload = json.dumps(ordered, separators=(",", ":"), ensure_ascii=False)
    return hashlib.md5((payload + SIGN_SECRET).encode("utf-8")).hexdigest().upper()


def build_headers(params, with_token=True, json_body=False, check_key=None):
    headers = {
        "X-TIMESTAMP": datetime.now().strftime("%Y%m%d%H%M%S"),
        "X-Sign": get_x_sign(params),
        "tenant-id": "0",
        "Accept": "application/json, text/plain, */*",
        "User-Agent": (
            "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 "
            "(KHTML, like Gecko) Chrome/133.0.0.0 Safari/537.36"
        ),
        "Referer": f"{BASE_URL}/",
        "Accept-Language": "zh-CN,zh;q=0.9",
    }
    if json_body:
        headers["Content-Type"] = "application/json;charset=UTF-8"
        headers["Origin"] = BASE_URL
    if with_token and access_token:
        headers["X-Access-Token"] = access_token
    return headers


def first(data):
    return data[0] if isinstance(data, list) and data else None


def ocr_image(image):
    image = image.filter(ImageFilter.MedianFilter())
    return pytesseract.image_to_string(image, lang="chi_sim+eng").strip()


def code_ocr(src):
    if "," in src:
        src = src.split(",", 1)[1]
    image = Image.open(BytesIO(base64.b64decode(src)))
    return ocr_image(image).replace(" ", "").strip()


def fetch_verify_code():
    """返回 (验证码, checkKey)。checkKey 必须和登录时传的一致"""
    ms, sec, _ = now_ts()
    params = {"id": str(ms), "_t": str(sec)}
    url = f"{BASE_URL}/jeecg-boot/sys/randomImage/{ms}"
    resp = requests.get(url, headers=build_headers(params, check_key=ms), params=params, timeout=15)
    resp.raise_for_status()
    return code_ocr(resp.json()["result"]), ms


def login(code, check_key):
    global access_token
    body = {
        "username": USERNAME,
        "password": PASSWORD,
        "captcha": code,
        "checkKey": check_key,
        "remember_me": True,
    }
    url = f"{BASE_URL}/jeecg-boot/sys/login"
    resp = requests.post(
        url, headers=build_headers({}, with_token=False, json_body=True), json=body, timeout=15
    )
    resp.raise_for_status()
    js = resp.json()
    if not js.get("success"):
        print(f"登录失败: {js.get('message')}")
        return False
    access_token = js["result"]["token"]
    print("登录成功，token 已获取")
    return True


def login_with_ocr():
    for i in range(1, MAX_RETRY + 1):
        code, check_key = fetch_verify_code()
        if len(code) != 4:
            print(f"第 {i} 次识别结果 {code!r} 不是 4 位，重试")
            continue
        print(f"第 {i} 次识别到验证码: {code}")
        if login(code, check_key):
            return True
    raise RuntimeError(f"重试 {MAX_RETRY} 次仍未登录成功")


def list_projects():
    params = {"input": "", "remote": "false"}
    url = f"{BASE_URL}/jeecg-boot/sys/dict/getDictItems/all_project"
    resp = requests.get(url, headers=build_headers(params), params=params, timeout=15)
    resp.raise_for_status()
    month = datetime.now().month
    items = jsonpath(resp.json(), "$.result[*]") or []
    return [it for it in items if it.get("text") and f"{month}月" in it["text"]]


def pick_project():
    projects = list_projects()
    if not projects:
        raise RuntimeError("没有找到当前月份的项目")
    print("当前月项目：")
    for idx, it in enumerate(projects, 1):
        print(f"  {idx}. {it['text']} (value={it['value']})")
    idx = int(input("请选择项目序号：").strip()) - 1
    if not 0 <= idx < len(projects):
        raise ValueError("序号超出范围")
    return projects[idx]["value"]


def parse_order(item):
    order_no = first(jsonpath(item, "$..orderNo"))
    gmt_create = first(jsonpath(item, "$..gmtCreate"))
    price = first(jsonpath(item, "$..price"))
    img_path = first(jsonpath(item, "$..imgPath"))
    wx_name = first(jsonpath(item, "$..registerWechatName"))
    wx_nick = first(jsonpath(item, "$..registerWechatNickName"))

    if not img_path:
        print(f"[跳过] {order_no} 没有上传图片")
        return None

    resp = requests.get(img_path, timeout=20)
    resp.raise_for_status()
    text = ocr_image(Image.open(BytesIO(resp.content)))

    m_pay = re.search(r"实\s*付\s*款\s*[¥￥]\s*(\d+(?:\.\d+)?)", text)
    m_no = re.search(r"订\s*单\s*编\s*号\s*(\d+)", text)
    return {
        "gmtCreate": gmt_create,
        "orderNo": None if order_no is None else str(order_no),
        "price": None if price is None else str(price),
        "ocrOrderNo": m_no.group(1) if m_no else None,
        "ocrPrice": m_pay.group(1) if m_pay else None,
        "wxNick": wx_nick,
        "wxName": wx_name,
    }


def mismatch(row):
    bad = []
    if row["ocrOrderNo"] is None:
        bad.append("订单号未识别")
    elif row["orderNo"] != row["ocrOrderNo"]:
        bad.append(f"订单号 {row['orderNo']} != {row['ocrOrderNo']}")

    if row["ocrPrice"] is None:
        bad.append("金额未识别")
    else:
        try:
            if abs(float(row["price"]) - float(row["ocrPrice"])) > 0.001:
                bad.append(f"金额 {row['price']} != {row['ocrPrice']}")
        except (TypeError, ValueError):
            bad.append(f"金额无法比较: {row['price']} vs {row['ocrPrice']}")
    return bad


def fetch_all_orders(project_id, status="1"):
    """翻页拉全量 —— 原版只取第一页 100 条"""
    url = f"{BASE_URL}/jeecg-boot/uporder/upoOrder/list"
    field = "id,gmtCreate,payTime,receiptTime,orderNo,price,imgPath,registerWechatName,registerWechatNickName"
    rows, page = [], 1
    while True:
        params = {
            "projectIds": str(project_id),
            "orderStatuses": status,
            "column": "gmtCreate",
            "order": "desc",
            "field": field,
            "pageNo": str(page),
            "pageSize": str(PAGE_SIZE),
        }
        resp = requests.post(
            url, headers=build_headers(params, json_body=True), json=params, timeout=20
        )
        resp.raise_for_status()
        js = resp.json()
        batch = jsonpath(js, "$..records") or []
        batch = batch[0] if batch and isinstance(batch[0], list) else batch
        total = first(jsonpath(js, "$..total")) or 0
        rows.extend(batch)
        if page == 1:
            print(f"共 {total} 条【已报单】数据，开始比对")
        if len(rows) >= total or not batch:
            break
        page += 1
    return rows


def main():
    login_with_ocr()
    project_id = pick_project()
    rows = fetch_all_orders(project_id)
    problems = 0
    for item in rows:
        row = parse_order(item)
        if row is None:
            continue
        bad = mismatch(row)
        if bad:
            problems += 1
            print(f"[异常] {row['gmtCreate']} 订单 {row['orderNo']} —— {'；'.join(bad)}")
            print(f"        微信 {row['wxNick']} / {row['wxName']}")
    print(f"比对完成，{len(rows)} 条中 {problems} 条有问题")


if __name__ == "__main__":
    main()
```

跑之前装三样东西：

```bash
pip install pytesseract pillow requests jsonpath
# 系统还要装 tesseract 本体 + 中文包
apt install tesseract-ocr tesseract-ocr-chi-sim
```

然后：

```bash
export JEECG_BASE_URL=https://your-host.example.com
export JEECG_USER=your_account
export JEECG_PASS=your_password
export JEECG_SIGN_SECRET=your_sign_secret
python audit.py
```

## 九、还能往上做

用假数据把整条链路跑通过一遍（桩掉 `requests` 和 `pytesseract`），确认：正确的单不会误报、不一致的能抓出来、没传图的自动跳过。

```
第 1 次识别到验证码: 8f3k
登录成功，token 已获取
共 3 条【已报单】数据，开始比对
[异常] 09-11 11:00 订单 999999999 —— 订单号 999999999 != 202509110001；金额 8.0 != 19.90
        微信 李四 / wx_b
[跳过] 202509110003 没有上传图片
比对完成，3 条中 1 条有问题
```

但这版只是"能跑"。真要日常用，还差几件事：

1. **OCR 准确率是天花板**。`pytesseract` 在支付截图上还行，遇到花哨模板就崩。换成 PaddleOCR 或者直接调视觉大模型，识别率和鲁棒性都不是一个量级
2. **并发**。现在是一张一张串行下载图片、串行 OCR。100 条订单要好几分钟，`ThreadPoolExecutor` 开 8 个线程能压到几十秒
3. **结果落库/落表**。现在只 `print`，跑完就没了。应该输出 CSV，带截图链接，运营能点进去人工复核
4. **图下载失败不等于没传图**。现在 `raise_for_status()` 一抛，整轮比对就中断了。得 `try/except` 包住单条，标记成"待人工确认"继续跑
5. **验证码别硬刚 OCR**。真跑量的话，让运营在浏览器里登录一次，把 token 复制出来填进去，比 OCR 靠谱得多——OCR 这条路只适合"无人值守且登录不频繁"的场景

## 小结

这篇最值得记的不是 OCR 怎么写，而是那个**类型比较的坑**：

```python
if orderNo != order_id or price != payment:
```

在一份看起来完全正常的代码里，这一行让整个功能失效了，而且失效方式是"每一单都报警"——如果没真跑过，很容易以为它"跑通了"。

类似的陷阱还有 `json.loads(dict)` 和单空格正则。**自动化脚本的价值全在"结果可信"上**，宁可多写几行把"识别失败"和"真的不一致"分开，也别让误报把有用信号淹掉。
