---
title: HB博物院预约：小程序接口 nonce 签名与验证码识别
date: 2026-05-06
tags: [Python, 逆向分析, AES, 验证码识别, ddddocr]
category: 逆向分析
description: "nonce 加密规则、动态下发的 secretKey、滑块与点选两类验证码，以及多购票人下单链路。"
---

记录一次场馆预约小程序的接口调用实现：nonce 加密规则、secretKey 动态下发、滑块与点选两类验证码的处理，以及多购票人下单链路。

> 域名与小程序 appid 已做打码处理，其余参数按原文保留。仅作技术记录，请勿用于实际抢占公共资源。

```python
import base64
import json
import re
import time
import random
from typing import List, Dict, Any, Optional, Tuple

import cv2
import httpx
import numpy as np
import requests
import urllib3
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad
from jsonpath import jsonpath
import ddddocr
import matplotlib.pyplot as plt
from openai import OpenAI

# ==============================================
# 【全局配置中心 - 所有参数只在这里改】
# ==============================================
# AES 密钥
KEY_NORMAL = "bqBxxxxxxxxxxxxx"
KEY_SECRET = "o1Mxxxxxxxxxxxxx"

# 请求 Token
BEARER_TOKEN = "Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJsb2dpbl91c2VyX25hbWxxxxxxxx"

# 核心业务参数
# 用户id
USER_ID = "xxxxxx00"
# 预约时间
CHOOSE_DATE = "2026-04-16"

# ==============================================
# 基本陈列影厅 240 免费的 目前只支持这个
# VR项目：《穿越青铜纪》（勾践剑与编钟数字体验） 463
# 湖博剧场：《遇见·勾践剑》 466
# ==============================================
# 目前只支持免费这个
HALL_ID = "240"
# ==============================================
# 基本陈列影厅 240
# 时间09:00-11:00 代码 729
# 时间11:00-13:00 代码 730
# 时间13:00-15:00 代码 731
# 时间15:00-16:00 代码 980

# VR项目：《穿越青铜纪》（勾践剑与编钟数字体验） 463
# 时间09:00-12:30 代码 1284
# 时间12:30-16:00 代码 1286

# 湖博剧场：《遇见·勾践剑》 466
# 时间09:00-12:00 代码 1285
# 时间12:00-16:00 代码 1280

# ==============================================
SCHEDULE_ID = "980"
TICKET_PRICE_ID = 66
USE_DATE = f"{CHOOSE_DATE} 00:00:00"

# 多购票人配置（独立姓名 + 身份证）
TICKET_USERS: List[Dict[str, str]] = [
    {"name": "zs", "id_card": "110222125125213251"},
    # {"name": "李四", "id_card": "1102821988xxxxxxxx"},
    # {"name": "王五", "id_card": "1102821977xxxxxxxx"},  # 加多少人都行
]

# 接口地址
API_HOST = "wapticket.********.cn"
URL_GET_BLOCK = f"https://{API_HOST}/prod-api/pool/getBlock"
URL_PLACE_ORDER = f"https://{API_HOST}/prod-api/config/orderRule/placeOrder"
URL_QQ_TIMESTAMP = "https://vv.video.qq.com/checktime?otype=json"

# 公共请求头
COMMON_HEADERS = {
    "Host": API_HOST,
    "Connection": "keep-alive",
    "Content-Type": "application/json",
    "Accept": "application/json",
    "xweb_xhr": "1",
    "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "Sec-Fetch-Site": "cross-site",
    "Sec-Fetch-Mode": "cors",
    "Sec-Fetch-Dest": "empty",
    "Referer": "https://servicewechat.com/wx3d5********6d864/16/page-frame.html",
    "Accept-Encoding": "gzip, deflate, br",
    "Accept-Language": "zh-CN,zh;q=0.9",
}

# 全局状态
global_ip = ""


# ==============================================
# 工具函数
# ==============================================
def aes_encrypt(plaintext: str, key: str) -> str:
    key_bytes = key.encode("utf-8")
    plain_bytes = plaintext.encode("utf-8")
    cipher = AES.new(key_bytes, AES.MODE_ECB)
    encrypted = cipher.encrypt(pad(plain_bytes, AES.block_size))
    return base64.b64encode(encrypted).decode("utf-8")


def get_qq_timestamp() -> str:
    global global_ip
    try:
        resp = requests.get(URL_QQ_TIMESTAMP, timeout=3)
        resp.raise_for_status()
        ts = resp.text[26:36] + "000"
        data = json.loads(resp.text.replace("QZOutputJson=", "").rstrip(";"))
        global_ip = data.get("ip", "")
        return ts
    except:
        return str(int(time.time() * 1000))


def get_json_first(data: dict, path: str) -> Optional[Any]:
    res = jsonpath(data, path)
    return res[0] if isinstance(res, list) and res else None


def save_base64_img(b64_str: str, path: str):
    b64_data = re.sub(r"^data:image/\w+;base64,", "", b64_str)
    img_bytes = base64.b64decode(b64_data)
    with open(path, "wb") as f:
        f.write(img_bytes)


def add_14_random(num: float) -> float:
    suffix = str(random.random())[2:16]
    return float(f"{num}.{suffix}")


# ==============================================
# 核心业务
# ==============================================
def generate_nonce(
        user_id: str, date: str, hall_id: str, schedule_id: str, use_secret: bool = False
) -> Tuple[Dict[str, Any], str]:
    date_fmt = date.replace("-", "/")
    ts = get_qq_timestamp()
    platform = 12 if use_secret else 2
    raw = f"{user_id}:{ts}:{date_fmt}:{hall_id}:{schedule_id}:{platform}"
    key = KEY_SECRET if use_secret else KEY_NORMAL
    nonce = aes_encrypt(raw, key)
    return {"nonce": nonce, "poolType": 1, "platform": platform}, raw


def build_ticket_list() -> List[Dict[str, Any]]:
    """自动生成多购票人列表（每个人独立姓名+身份证）"""
    tickets = []
    for user in TICKET_USERS:
        tickets.append({
            "status": 0,
            "saleMode": 1,
            "platform": 2,
            "hallId": int(HALL_ID),
            "hallScheduleId": int(SCHEDULE_ID),
            "cinemaFlag": 0,
            "ticketPriceId": TICKET_PRICE_ID,
            "certificate": "1",
            "certificateInfo": user["id_card"],
            "userName": user["name"],
            "useDate": USE_DATE,
            "isChildFreeTicket": 0,
            "realNameFlag": 1,
        })
    return tickets


# ==============================================
# 请求接口
# ==============================================
def request_get_block(nonce: str) -> requests.Response:
    params = {
        "nonce": nonce, "poolType": 1, "platform": 2,
        "docType": 1, "p": "wxmini"
    }
    headers = {**COMMON_HEADERS, "Host-Ip": "", "Authorization": BEARER_TOKEN}
    return requests.get(URL_GET_BLOCK, params=params, headers=headers, verify=False)


def place_order(host_ip: str, token: str, point_json: str, captcha_token: str):
    headers = {**COMMON_HEADERS, "Host-Ip": host_ip, "Authorization": token}
    data = {
        "useTicketType": 1,
        "poolFlag": 1,
        "realNameFlag": 1,
        "platform": 2,
        "isCandidateOrder": False,
        "ticketNum": len(TICKET_USERS),
        "date": CHOOSE_DATE,
        "childTicketNum": 0,
        "saleMode": 1,
        "pointJson": point_json,
        "captchaToken": captcha_token,
        "scanToken": None,
        "ticketInfoList": build_ticket_list(),
        "p": "wxmini"
    }
    resp = requests.post(URL_PLACE_ORDER, headers=headers, json=data, verify=False)
    print(f"[+] 下单状态码: {resp.status_code}")
    print(f"[+] 响应: {resp.text[:600]}")


# ==============================================
# 验证码识别
# ==============================================
def slide_recognize() -> float:
    slide = ddddocr.DdddOcr(det=False, ocr=False, show_ad=False)
    with open("slide_target.png", "rb") as f:
        target = f.read()
    with open("slide_background.png", "rb") as f:
        bg = f.read()
    res = slide.slide_match(target, bg)
    x, y = res["target"]
    return x - 25


def ai_pick_recognize() -> Dict[str, float]:
    client = OpenAI(base_url="https://ark.cn-beijing.volces.com/api/v3", api_key="xxxxx-4b27-xxxx-xxxx-xxxx",
                    http_client=httpx.Client(verify=False))

    def encode(p): return base64.b64encode(open(p, "rb").read()).decode()

    resp = client.responses.create(
        model="doubao-seed-2-0-pro-260215",
        input=[{
            "role": "user",
            "content": [
                {"type": "input_image", "image_url": f"data:image/jpeg;base64,{encode('pick_background.png')}"},
                {"type": "input_image", "image_url": f"data:image/jpeg;base64,{encode('pick_target.png')}"},
                {"type": "input_text", "text": """
                请仔细分析小图的特征，在大图中找到匹配的小图位置，返回小图所在大图的大概坐标（x坐标从左往右范围为0-310，y坐标为从上向下范围0-155），JSON格式为：{\"x\": int, \"y\": int}，回答简洁，不要有废话
                同时注意以下几点
                    1.目标图案可能有倾斜。
                    2.注意坐标换算，小图大小为80x32，大图大小为310x155，注意你返回的x,y坐标应该在大图范围内。你能理解小图是什么，也知道小图在大图位置，所以坐标一定要准确（x坐标从左往右范围为0-310，y坐标为从上向下范围0-155）
                    3.提醒你注意，小图只有中间一段才是具体图形，两侧会有背景（距离小图长0-80的话，30-50中间部分是具体图形）。你要做的是找小图中间的图形在大图中的位置坐标
                """}
            ]
        }]
    )
    print("[+] 点选验证码（AI分析响应）:", resp.output_text)
    pos = json.loads(resp.output_text)
    return {"x": add_14_random(pos["x"] + 10), "y": add_14_random(pos["y"] + 5)}


# ==============================================
# 主流程（逻辑完全不变）
# ==============================================
if __name__ == "__main__":
    urllib3.disable_warnings()
    plt.rcParams.update({"font.family": ["SimHei"], "axes.unicode_minus": False, "backend": "Agg"})

    nonce_data, raw_text = generate_nonce(USER_ID, CHOOSE_DATE, HALL_ID, SCHEDULE_ID)
    print("\n[原文]", raw_text)
    print("[nonce]", nonce_data["nonce"])

    resp = request_get_block(nonce_data["nonce"])
    if resp.status_code != 200:
        print("请求失败")
        exit()

    data = resp.json()
    secret_key = get_json_first(data, "$..secretKey")
    if not secret_key:
        print("无secretKey", data)
        exit()

    # 验证码信息
    original = get_json_first(data, "$..originalImageBase64")
    jigsaw = get_json_first(data, "$..jigsawImageBase64")
    capt_token = get_json_first(data, "$..token")
    tips = get_json_first(data, "$..tips")

    print("[+] 验证码获取成功:", tips)

    # 识别
    if "选" not in tips:
        print("[+] 出现滑块验证码:", tips)
        save_base64_img(original, "slide_background.png")
        save_base64_img(jigsaw, "slide_target.png")
        pos = {"x": slide_recognize(), "y": 5}
    else:
        print("[+] 出现点选验证码（AI分析稍慢）:", tips)
        save_base64_img(original, "pick_background.png")
        save_base64_img(jigsaw, "pick_target.png")
        pos = ai_pick_recognize()

    print("[+] 识别结果:", pos)

    # 加密
    encrypted_point = aes_encrypt(json.dumps(pos, separators=(",", ":")), secret_key)
    encrypted_ip = aes_encrypt(global_ip, KEY_NORMAL)
    print("[+] 加密IP:", encrypted_ip)

    # 提交订单
    print("[+] 开始下单...")
    place_order(encrypted_ip, BEARER_TOKEN, encrypted_point, capt_token)

```
