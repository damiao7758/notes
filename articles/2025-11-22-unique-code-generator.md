---
title: 随机唯一码生成：16 位明文 + AES 加密成 26 位密文
date: 2025-11-22
tags: [Kotlin, AES, Base32, 唯一码]
category: 后端开发
description: "16 位人眼可抄的明文，经 AES 与 Base32 变成 26 位猜不出的密文。"
---

需求很具体：发一批「唯一码」出去，人要能看着抄，机器要不能猜。

UUID 太长还带连字符；自增 ID 直接暴露业务量；随机字符串又容易被撞库。最后定的方案是两层：

1. **生成 16 位明文** —— 4 组 × 4 字符，形如 `XXXX-XXXX-XXXX-XXXX`
2. **AES-128 加密后转 Base32** —— 得到 26 位纯大写的定长密文

明文给用户看和抄，密文才是真正流转的凭证。

## 一、字符池：先把易混字符剔掉

`0` / `O`、`1` / `I` / `l` 这几组在 OCR、手抄、电话口播里错得最狠，直接不要。剩下 32 个字符，刚好 2^5，一个字符 5 bit，AES 密文 16 字节转 Base32 正好 26 字符。

```kotlin
import java.util.concurrent.ThreadLocalRandom

object CollectionIdGenerator {
    private const val CHAR_POOL = "ABCDEFGHJKLMNPQRSTUVWXYZ23456789"
    private const val GROUP_COUNT = 4
    private const val CHAR_PER_GROUP = 4
    private const val SEPARATOR = "-"

    fun generate(): String {
        val random = ThreadLocalRandom.current()
        val stringBuilder = StringBuilder()

        for (i in 0 until GROUP_COUNT) {
            repeat(CHAR_PER_GROUP) {
                val randomIndex = random.nextInt(CHAR_POOL.length)
                stringBuilder.append(CHAR_POOL[randomIndex])
            }
            if (i != GROUP_COUNT - 1) {
                stringBuilder.append(SEPARATOR)
            }
        }

        return stringBuilder.toString()
    }

    // 新增 main 函数，直接调用生成方法
    @JvmStatic
    private fun main(args: Array<String>) {
        val code = generate()
        println("生成的唯一码：$code") // 运行后直接在控制台输出结果
        //J4HW-RJGG-X662-7CHL
    }
}
```

`ThreadLocalRandom` 就够了 —— 这一层只负责「不重复、不好猜顺序」，真正的防伪造在加密那层。

## 二、加密：AES-128-ECB + Base32

```kotlin
import javax.crypto.Cipher
import javax.crypto.spec.SecretKeySpec

object IdEncryptor {


    // 配置参数（生产环境需保密，密钥建议通过环境变量/加密配置文件获取）
    private const val SECRET_KEY = "45kg********skfg" // 16字节（128位），必须是16位字符串
    private const val AES_ALGORITHM = "AES"
    private const val AES_ECB_MODE = "AES/ECB/NoPadding" // 无填充（16字节明文刚好匹配分组）

    // 初始化AES密钥（16字节→SecretKeySpec）
    private val secretKeySpec by lazy {
        SecretKeySpec(SECRET_KEY.toByteArray(Charsets.UTF_8), AES_ALGORITHM)
    }


    //region AES-ECB模式（最短密文26字符，唯一）
    /**
     * 加密16位字符串（ECB模式）
     * @return 26位Base32密文（仅大写字母+数字）
     */
    fun encrypt(plaintext: String): String {
        val plaintext = plaintext.replace("-", "")
        require(plaintext.length == 16) { "明文必须是16位字符串" }
        val plainBytes = plaintext.toByteArray(Charsets.UTF_8)

        // AES-ECB加密（无填充）
        val cipher = Cipher.getInstance(AES_ECB_MODE)
        cipher.init(Cipher.ENCRYPT_MODE, secretKeySpec)
        val cipherBytes = cipher.doFinal(plainBytes)

        // Base32编码（16字节→26字符）
        return Base32Encoder.encode(cipherBytes)
    }

    /**
     * 解密26位Base32密文（ECB模式）
     * @return 16位明文
     */
    fun decrypt(ciphertext: String): String {
        require(ciphertext.length == 26) { "ECB模式密文必须是26位Base32字符串" }
        // Base32解码（26字符→16字节）
        val cipherBytes = Base32Encoder.decode(ciphertext)

        // AES-ECB解密
        val cipher = Cipher.getInstance(AES_ECB_MODE)
        cipher.init(Cipher.DECRYPT_MODE, secretKeySpec)
        val plainBytes = cipher.doFinal(cipherBytes)

        return String(plainBytes, Charsets.UTF_8).chunked(4).joinToString("-")
    }
}
```

输出类似

加密前：HBDB-2QQY-JY32-RT5R

加密后：QAVW2C4NMERM5HRDKUPBX0VIYQ

相对简洁

## 三、几个设计上的选择

**为什么是 `NoPadding`**：明文固定 16 字节，正好一个 AES 分组，不需要补位。反过来说，如果哪天明文字节数变了，`NoPadding` 会直接抛 `IllegalBlockSizeException` —— 这个报错其实是好事，比静默补位安全。

**为什么用 Base32 而不是 Base64**：Base64 会出 `+` `/` `=`，这三个字符塞进 URL query、二维码、表单里都得转义。Base32 只用 A-Z 和 2-7，放哪都干净，代价是长度从 22 涨到 26。这个 trade-off 在「要给人看」的场景里很值。

**为什么 26 位**：16 字节 × 8 = 128 bit，128 / 5 = 25.6，向上取整 26。反过来校验密文长度必须 26，长度不对就是脏数据，直接拒。

**ECB 能不能用**：ECB 的问题是相同明文块产生相同密文块，密文里能看出重复模式。但这里每次明文都是新随机串、长度只有一个块、也不加密大文件，所以够用。如果哪天要加密一整份订单数据，请老老实实换 CBC/GCM 加随机 IV。

**密钥怎么放**：代码里是常量，实际项目要么进配置中心，要么用 KMS。注释里写了「建议通过环境变量/加密配置文件获取」—— 这一条别跳过。
