---
title: 某短剧 App（快手系）响应解密：密钥藏在 PNG 里
date: 2025-12-02
tags: [逆向, Android, 加密, 抓包]
category: 逆向分析
description: "接口返回一坨看着像 Base64 的二进制，一路摸到藏在 PNG 里的 AES 密钥。"
---

抓一个短剧 App 的包，接口返回的 `data` 字段是一坨 Base64 样子的乱码 —— 看着像 Base64，但解出来全是二进制。这篇记录怎么从这坨乱码一步步摸到 AES 密钥，最后把它还原成可读 JSON。

> 本文仅作安全研究与学习交流，请勿用于商业用途或侵犯他人权益。文中密钥、签名、RSA 密钥均已脱敏。

## 一、抓包：返回的是密文

Fiddler 里打开首页接口 `/rest/e/tube/app/homepage`，响应体长这样：

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764565780911-3bd16dc1-1a9d-4cdd-a455-2b7d4d407bba.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764565780911-3bd16dc1-1a9d-4cdd-a455-2b7d4d407bba.png" alt="Fiddler 抓包：响应体是一长串 Base64 字符" loading="lazy" decoding="async"></picture>

`{"llsid":498022547489,"result":1,"errorMsg":"OK","hasMore":true,"data":"aB/JG+h0Oo..."}`

外层的 `llsid`、`result` 是明文，只有 `data` 是密文。这个细节很关键：**解密不是在整个响应体外层做的，而是针对 `data` 这个字段做的**。

顺带一提，请求参数里还带着 `secretkey=` 和 `sign=`，说明请求侧也有校验。这个本文没解决（后面说）。

## 二、顺着字段名找解密入口

反编译思路：`data` 能被解成 JSON，说明代码里一定有「拿到 data 字符串 → 解密 → 塞回 JSONObject」的逻辑。所以先找业务字段。

解开 APK，把 dex 全拖进 jadx，搜响应里独有的字段 `llsid`：

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764565944008-73fdb0a1-c5ac-459d-bcb0-232271753fdc.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764565944008-73fdb0a1-c5ac-459d-bcb0-232271753fdc.png" alt="jadx 搜索 llsid" loading="lazy" decoding="async"></picture>

一堆结果，但包名一眼就能看出主战场：`com.kwai.theater.*`。

看到 JSON 就想到响应模型，接着搜 `getResponseData`：

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764566719895-cfae56fb-ab4e-4ea5-b413-02f5b48a4d1c.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764566719895-cfae56fb-ab4e-4ea5-b413-02f5b48a4d1c.png" alt="搜索 getResponseData" loading="lazy" decoding="async"></picture>

结果里有几条明确的线索：

```
com.kwai.theater.framework.core.encrypt.A.getResponseData(String)
com.kwai.theater.framework.network.core.encrypt.A.getResponseData(String)
com.kwai.theater.framework.core.response.model.BaseResultData.parseJson(JSONObject)
```

`BaseResultData` 是所有响应的基类，里面有 `parseJson`，再往上找调用它的地方，就能看到：

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764566514959-b2cf6128-1e01-46ac-b618-7eab4279c683.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764566514959-b2cf6128-1e01-46ac-b618-7eab4279c683.png" alt="调用链：baseToJson / parseJson / setLlsid" loading="lazy" decoding="async"></picture>

```java
// BaseResultData.parseJson 里对 data 字段的处理
String responseData = ((IPluginRequestService) ServiceProvider.b(I.class))
        .getResponseData(strOptString);
JSONObject jsonObject = new JSONObject(responseData);
```

链条串起来了：**网络层拿到原始响应 → 把 `data` 交给 `getResponseData` 解密 → 结果当成 JSONObject 解析**。所以只需要看 `getResponseData` 的实现。

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764566682404-bd5541ed-653b-42e3-b0ee-86f4507f9939.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764566682404-bd5541ed-653b-42e3-b0ee-86f4507f9939.png" alt="BaseResultData 类结构" loading="lazy" decoding="async"></picture>

点进 `com.kwai.theater.framework.core.encrypt.A`：

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764567351708-5f94e4d0-6a33-482c-af41-d2eea2b0dd76.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764567351708-5f94e4d0-6a33-482c-af41-d2eea2b0dd76.png" alt="encrypt.A 类" loading="lazy" decoding="async"></picture>

实现短得可怜：

```java
// com.kwai.theater.framework.core.encrypt.A
@Override // 接口 IPluginRequestService
public String getResponseData(String str) {
    return new String(EncryptUtils.c(EncryptUtils.a(), str), "UTF-8");
}
```

真正干活的在 `EncryptUtils`。而加密侧对应的是：

```java
// EncryptUtils 里的对称加密入口
public static String c(String str) {
    return TextUtils.isEmpty(str) ? "" : new String(e().c(str.getBytes()), UTF_8);
}
```

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764567411940-ee54bcee-981d-4a75-9ea2-c61abdf25c19.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764567411940-ee54bcee-981d-4a75-9ea2-c61abdf25c19.png" alt="EncryptUtils 的 b()/c()/d() 实际代码" loading="lazy" decoding="async"></picture>

截图里还藏了一个细节：`b()` 里判断 `str.startsWith("SOAKK/DS")`，命中就先 `substring(8)` 剥掉这个 8 字符前缀再解。也就是说密文有两种形态 —— 带前缀和不带前缀，写解密脚本时两种都得兼容，不然会解出乱码。

到这一步能确认是**对称加密**，但密钥哪来的？`EncryptUtils.a()` 是个空壳调用，看不到硬编码常量。

## 三、密钥不在代码里，在 PNG 里

把整个 `EncryptUtils` 类丢给 AI 分析时，它第一句话就点出了缺口：

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764567466604-a2d67dad-6c0a-4856-b742-90a96d21e86a.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764567466604-a2d67dad-6c0a-4856-b742-90a96d21e86a.png" alt="AI 分析：缺密钥生成实现" loading="lazy" decoding="async"></picture>

`com.kwai.theater.framework.network.EncryptUtils` 里有个按 id 取密钥的方法：

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764567487782-91d078fc-56df-48ca-9abe-6a218bb6d780.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764567487782-91d078fc-56df-48ca-9abe-6a218bb6d780.png" alt="EncryptUtils 类源码" loading="lazy" decoding="async"></picture>

```java
public static final int TYPE_AES_KEY       = 0;
public static final int TYPE_RSA_PUBLIC_KEY  = 1;
public static final int TYPE_RSA_PRIVATE_KEY = 2;

public static String a(int i10) {
    Context context = ServiceProvider.e();
    String str2;
    if (i10 == 0)      str2 = "AES_KEY";
    else if (i10 == 1) str2 = "RSA_PUBLIC_KEY";
    else if (i10 == 2) str2 = "RSA_PRIVATE_KEY";
    else { ... }
    String str = getKey(context, str2);   // 从资源里读
    if (TextUtils.isEmpty(str)) {
        Log.e("EncryptUtils", "EncryptUtils.getKey get id is error");
    }
    return str;
}
```

密钥是**按名字从资源里读出来的字符串**，不是常量。顺着资源文件名找，会发现一张很可疑的图：`ksad_common_encrypt_image.png` —— 名字叫「加密图」，但内容是一张 80×80 的纯色图，看着什么都没存。

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764567575595-ca88ba5e-c83a-4d6f-843a-4df58ebb3f87.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764567575595-ca88ba5e-c83a-4d6f-843a-4df58ebb3f87.png" alt="关键细节：密钥不是硬编码，而是 PNG 隐写" loading="lazy" decoding="async"></picture>

实际上它把密钥塞进了 **PNG 的 iTXt 文本块**里。这是很常见的隐写手法：PNG 规范允许任意数量的 `tEXt`/`iTXt` 块，看图软件全部忽略，但代码能读出来。

## 四、把 iTXt 块抠出来

用 `pypng` 遍历所有 chunk，只处理 `iTXt`：

```python
import png

def extract_all_itxt_keys(png_path: str):
    with open(png_path, "rb") as f:
        reader = png.Reader(file=f)
        for chunk_type, chunk_data in reader.chunks():
            if chunk_type != b"iTXt":
                continue
            # iTXt 标准格式：
            # 关键字\0 压缩标志\0 压缩方法\0 语言标签\0 翻译关键字\0 文本
            parts = chunk_data.split(b"\x00", 5)
            if len(parts) < 6:
                continue
            keyword, comp_flag, comp_method, lang, trans, data = parts
            if comp_flag == b"\x01":          # 1 = zlib 压缩
                import zlib
                data = zlib.decompress(data)
            print(keyword.decode(), "->", data.decode("utf-8", "ignore"))

extract_all_itxt_keys("ksad_common_encrypt_image.png")
```

输出：

```
Title          -> just a text image
my key         -> my text
aes_key        -> ****************          (16 字节，本文脱敏)
rsa_public_key -> ************************ (Base64，本文脱敏)
rsa_private_key-> ************************ (Base64，本文脱敏)
```

前面两个 `Title` / `my key` 是障眼法，`aes_key` 才是真的。16 字节 = AES-128。

用十六进制看原图更直观，`iTXt` 块一个挨一个排着：

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764568039750-ebc5db58-0846-42e0-b59e-c4dd0b9c7352.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764568039750-ebc5db58-0846-42e0-b59e-c4dd0b9c7352.png" alt="PNG 十六进制，能看到 iTXt 块里的关键字" loading="lazy" decoding="async"></picture>

> 提取脚本一开始只按 `\x00` 切 5 段，把「压缩标志」和「压缩方法」当成同一段了，导致压缩标志判断永远不成立。iTXt 是 6 段，这点跟 `tEXt` 不一样，容易踩。

顺手也拿到了 RSA 公私钥，应该是给别的参数签名用的，本篇不深入。

## 五、六种 IV 全错，因为根本不需要 IV

拿到密钥就直接解，先按最常见的 AES-CBC 试。IV 不知道，就把能想到的都试一遍：

```python
iv_candidates = [
    key_bytes[:16],                       # 密钥本身
    b"kwai_theater_iv000",                # 猜的固定 IV
    b"kwai_encrypt_iv123",                # 猜的固定 IV
    b"\x00" * 16,                         # 全 0
    hashlib.md5(key_bytes).digest(),      # MD5(密钥)
    hashlib.sha256(key_bytes).digest()[:16],
]
```

结果全灭：

```
IV方案「密钥本身」失败：Padding is incorrect.
IV方案「全0IV」失败：Padding is incorrect.
IV方案「MD5密钥IV」失败：Padding is incorrect.
IV方案「SHA256密钥IV」失败：Padding is incorrect.
```

注意后两个猜的 IV 报的是 `Incorrect IV length`（`kwai_theater_iv000` 是 18 字节），属于我自己写错，不算有效尝试。

六个 IV 都 `Padding is incorrect`，说明**模式猜错了**，不是 IV 猜错了。加一段 ECB 兜底：

```python
cipher = AES.new(key_bytes, AES.MODE_ECB)
plain = unpad(cipher.decrypt(ct), 16, style="pkcs7")
```

一下就通了：

```json
{"dynamicType":0,"revertType":0,"dynamicUrl":null,"dynamicMd5":null,"updateAppVersion":null}
```

**ECB，无 IV。** 回想一下其实有迹象：`EncryptUtils.c()` 里 `e().c(bytes)` 只传了数据、没传 IV，如果真是 CBC 必然要额外传 IV 进来。

## 六、解出来的还不是 JSON

换一条真实业务的密文再解，PKCS7 去填充成功了，但结果开头是 `1f 8b 08` —— 这不是 JSON，是 **gzip**。

所以完整链路是：`Base64 → AES-ECB 解密 → 去 PKCS7 → gzip 解压 → UTF-8 JSON`。

解压这块有个坑，很多现成代码写的是：

```python
zlib.decompress(data, wbits=15 + 32)   # 注释写「zlib」
```

`wbits=15+32=47` 是「自动识别 zlib 或 gzip 头」，对 gzip 是对的，但注释写着 zlib 会误导人 —— 下次遇到真 zlib 数据（`78 9c` 开头）反而以为 47 不对。准确的写法是按头字节判断：

```python
def safe_decompress(data: bytes) -> bytes:
    if not data:
        return b""
    try:
        return zlib.decompress(data, wbits=47)   # 自动 gzip / zlib
    except zlib.error:
        return data                              # 没压缩，原样返回
```

## 七、完整脚本

解密 + 反向加密（能加密回原文，用来验证算法理解无误）：

```python
import base64
import zlib
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad, unpad

# 真实值从 ksad_common_encrypt_image.png 的 iTXt 块里取（16 字节）
AES_KEY = "****************"


def safe_decompress(data: bytes) -> bytes:
    if not data:
        return b""
    try:
        return zlib.decompress(data, wbits=47)   # gzip / zlib 自适应
    except zlib.error:
        return data


def decrypt_data(encrypted_str: str, aes_key: str = AES_KEY) -> str:
    key_bytes = aes_key.encode("utf-8")
    if len(key_bytes) != 16:
        raise ValueError(f"AES 密钥必须 16 字节，当前 {len(key_bytes)}")

    # Base64 补 padding
    encrypted_str += "=" * (-len(encrypted_str) % 4)
    ct = base64.b64decode(encrypted_str)

    cipher = AES.new(key_bytes, AES.MODE_ECB)
    plain = unpad(cipher.decrypt(ct), AES.block_size, style="pkcs7")
    plain = safe_decompress(plain)

    try:
        return plain.decode("utf-8")
    except UnicodeDecodeError:
        return plain.decode("gbk", errors="ignore")


def encrypt_data(plain_str: str, aes_key: str = AES_KEY) -> str:
    key_bytes = aes_key.encode("utf-8")
    body = zlib.compress(plain_str.encode("utf-8"))
    cipher = AES.new(key_bytes, AES.MODE_ECB)
    ct = cipher.encrypt(pad(body, AES.block_size, style="pkcs7"))
    return base64.b64encode(ct).decode("ascii")


if __name__ == "__main__":
    print(decrypt_data("这里贴抓到的 data 字段"))
```

解出来的内容（节选）：

```json
{
  "blocks": [
    {
      "name": "今日必读",
      "type": 1,
      "books": [
        {
          "bookId": 109306667418815,
          "bookName": "离婚后她惊艳了世界",
          "authorName": "明婳",
          "categoryName": "现代言情",
          "subCategoryName": "豪门总裁",
          "totalWords": 3414967,
          "totalChapterNum": 1350,
          "detailUrl": "knovel://novelDetail?id=109306667418815",
          "feedLogCtx": {
            "stidContainer": "****************************************",
            "llsid": 0
          }
        }
      ]
    },
    {
      "name": "热门标签",
      "type": 6,
      "tagBlocks": [ { "name": "穿越", "id": 3, "color": "#EFFAF2" }, ... ]
    },
    {
      "name": "排行榜",
      "type": 3,
      "boards": [
        { "boardName": "推荐榜", "type": 0, "hasMore": true },
        { "boardName": "完结榜", "type": 1, "hasMore": true },
        { "boardName": "新书榜", "type": 2, "hasMore": true }
      ]
    },
    {
      "name": "猜你喜欢",
      "type": 5,
      "desc": "以下内容根据你的阅读偏好生成"
    }
  ],
  "nextCursor": 0
}
```

一眼能看出这是首页的模块化数据：`今日必读`、`热门标签`、`排行榜`（推荐/完结/新书三个 board）、`猜你喜欢`，正好对应 App 首页从上往下的几个区块。`feedLogCtx` 里那串 `stidContainer` 是埋点链路，跟内容无关。

## 八、没搞定的部分：请求签名

响应能解了，但请求发不出去 —— 请求参数里带 `secretkey` 和 `sign`：

```
/f/a/p?secretkey=************************&sign=************************...
```

`secretkey` 看起来是 32 位 MD5 值，`sign` 是另外算的，跟 `EncryptUtils.signRequest()` 相关。这块要逆的东西比响应解密多不少（签名原文拼装顺序、时间戳、设备号参与方式），暂时没时间搞。

<picture><source srcset="../assets/2025-12-kwai-theater-decrypt/1764567376066-3a6934b9-ccc9-40e0-a299-888f0bcfc91f.webp" type="image/webp"><img src="../assets/2025-12-kwai-theater-decrypt/1764567376066-3a6934b9-ccc9-40e0-a299-888f0bcfc91f.png" alt="这个类同时管解密和签名：上面是 getResponseData，最下面是空的 signRequest" loading="lazy" decoding="async"></picture>

所以结论是：**能看，不能请求**。要真正复刻客户端得把签名也拿下。

## 小结

这个 App 的混淆做得不算厚，但密钥藏法还算有点心思：

1. 密钥不硬编码，走 `getKey(context, "AES_KEY")` 从资源读 —— 拦住「搜常量」这条路；
2. 真密钥塞进 PNG 的 `iTXt` 文本块，还用 `Title` / `my key` 两个假条目打掩护；
3. RSA 公私钥也一起藏里面，说明不止一处用到。

但加密模式选得很随意：AES-128-ECB，无 IV，没有 AAD，压缩后再加密 —— 完全是「防君子不防小人」。真要提升强度，至少该换 CBC/GCM 加随机 IV，密钥走服务端下发而不是打包进 APK。

**踩坑清单**：

- `iTXt` 是 6 段不是 5 段，压缩标志单独一段；
- 六个 IV 都失败先别继续猜 IV，想想是不是模式错了；
- `wbits=47` 覆盖 gzip + zlib，别被注释里的「zlib」带偏；
- 响应只加密了 `data` 字段，外层元信息是明文，找入口时从明文字段反查更快。

---

本站内容仅为个人学习记录，涉及第三方资源的部分均已在文中注明，如有侵权请联系删除。
