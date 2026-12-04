---
title: 百度超级链（XuperChain）上链与查询实践
date: 2026-03-16
tags: [区块链, Kotlin, Spring Boot, XuperChain]
category: 区块链
description: "积分流水写入百度超级链再查回来：一个精简 C++ 合约，加 Spring Boot 侧调用封装。"
---

记录一次把「积分流水」写入百度超级链并查询回来的实践：一个精简的 C++ 合约 + Spring Boot 侧的调用封装。代码经过裁剪脱敏，只保留和上链、查询直接相关的部分。

## 参考文档

- [https://github.com/xuperchain/xuper-java-sdk](https://github.com/xuperchain/xuper-java-sdk)
- [https://xuper.baidu.com/n/xuperdoc/xuperos/xuperos_java.html](https://xuper.baidu.com/n/xuperdoc/xuperos/xuperos_java.html)

## 一、智能合约（C++ / xchain）

```cpp
#include "xchain/xchain.h"
#include <string>
#include <vector>

// 极简Key定义：仅保留必要的查询维度
const std::string ID_KEY_PREFIX = "UPL_ID_";      // 主键Key：UPL_ID_{id}
const std::string USER_KEY_PREFIX = "UPL_USER_";  // 用户Key：UPL_USER_{user_id}_{id}
const char FIELD_SEP = '|';                       // 单字符分隔符，最小化内存占用

// 仅处理5个核心字段的合约（兼容所有超级链版本）
struct UserPointsLogsContract : public xchain::Contract {
public:
    // 初始化方法（极简）
    void initialize() {
        xchain::Context* ctx = this->context();
        ctx->ok("init success");
    }

    /**
     * 存储核心字段：仅处理id/user_id/points/remark/created_at
     * 入参：id, user_id, points, remark, created_at（均为必填）
     */
    void storeUserPointsLog() {
        xchain::Context* ctx = this->context();

        // 1. 提取并校验必填参数（仅你传入的5个字段）
        std::string id = ctx->arg("id");
        std::string user_id = ctx->arg("user_id");
        std::string points = ctx->arg("points");
        std::string remark = ctx->arg("remark");
        std::string created_at = ctx->arg("created_at");

        if (id.empty() || user_id.empty() || points.empty() || remark.empty() || created_at.empty()) {
            ctx->error("required fields: id/user_id/points/remark/created_at cannot be empty");
            return;
        }

        // 2. 校验主键唯一性（避免重复上链）
        std::string id_key = ID_KEY_PREFIX + id;
        std::string temp_val;
        if (ctx->get_object(id_key, &temp_val)) {
            ctx->error("id " + id + " already exists on chain");
            return;
        }

        // 3. 序列化：仅拼接5个核心字段（顺序与你传入的一致）
        std::string value = id + FIELD_SEP +
                            user_id + FIELD_SEP +
                            points + FIELD_SEP +
                            remark + FIELD_SEP +
                            created_at;

        // 4. 存储：仅保留主键和用户维度的Key（足够满足查询需求）
        // 4.1 存储主键Key（核心）
        if (!ctx->put_object(id_key, value)) {
            ctx->error("store id key failed");
            return;
        }
        // 4.2 存储用户维度Key（便于按用户查询）
        std::string user_key = USER_KEY_PREFIX + user_id + "_" + id;
        if (!ctx->put_object(user_key, value)) {
            ctx->error("store user key failed");
            return;
        }

        // 修复：移除txid()调用，仅返回存储成功（txId由业务侧从交易结果获取）
        ctx->ok("store success, id=" + id);
    }

    /**
     * 按主键ID查询：仅返回5个核心字段
     * 入参：id
     */
    void queryLogById() {
        xchain::Context* ctx = this->context();
        std::string id = ctx->arg("id");
        if (id.empty()) {
            ctx->error("id cannot be empty");
            return;
        }

        std::string id_key = ID_KEY_PREFIX + id;
        std::string value;
        if (ctx->get_object(id_key, &value)) {
            ctx->ok(value); // 直接返回序列化字符串：id|user_id|points|remark|created_at
        } else {
            ctx->error("id " + id + " not found on chain");
        }
    }

    /**
     * 按用户ID查询所有记录
     * 入参：user_id
     */
    void queryLogsByUserId() {
        xchain::Context* ctx = this->context();
        std::string user_id = ctx->arg("user_id");
        if (user_id.empty()) {
            ctx->error("user_id cannot be empty");
            return;
        }

        std::string user_prefix = USER_KEY_PREFIX + user_id + "_";
        std::unique_ptr<xchain::Iterator> iter = ctx->new_iterator(user_prefix, user_prefix + "～");

        std::string result;
        while (iter->next()) {
            std::pair<std::string, std::string> res;
            iter->get(&res);
            result += res.second + "\n"; // 每条记录格式：id|user_id|points|remark|created_at
        }

        if (!result.empty()) {
            ctx->ok(result);
        } else {
            ctx->error("user_id " + user_id + " has no logs on chain");
        }
    }

private:
    // 极简拆分方法（仅用于内部处理，若需可开放）
    std::vector<std::string> split(const std::string& s, char sep) {
        std::vector<std::string> res;
        std::string temp;
        for (char c : s) {
            if (c == sep) {
                res.push_back(temp);
                temp.clear();
            } else {
                temp += c;
            }
        }
        res.push_back(temp);
        return res;
    }
};

// 注册仅需的3个方法
DEFINE_METHOD(UserPointsLogsContract, initialize) { self.initialize(); }
DEFINE_METHOD(UserPointsLogsContract, storeUserPointsLog) { self.storeUserPointsLog(); }
DEFINE_METHOD(UserPointsLogsContract, queryLogById) { self.queryLogById(); }
DEFINE_METHOD(UserPointsLogsContract, queryLogsByUserId) { self.queryLogsByUserId(); }
```

## 二、Controller 层（Kotlin / Spring Boot）

对外暴露测试用的存证、查询接口，保存成功后把 txId 回填到数据库。

```kotlin
package com.example.server.v2.baidu

import com.example.server.v2.baidu.chain.SuperChainUtil
import com.example.server.v2.controller.APIController
import com.example.server.v2.point.entity.UserPointLog
import com.example.server.v2.point.entity.UserPointLogType
import com.example.server.v2.wd.util.CommonUtil
import com.example.common.response.GenericResponse
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.RequestParam
import org.springframework.web.bind.annotation.RestController
import java.sql.Timestamp
import javax.servlet.http.HttpServletResponse

@RestController
class SuperChainController: APIController() {

    @Autowired
    lateinit var superChainUtil: SuperChainUtil

    @GetMapping("/getFileInfo")
    fun getFileInfo(): GenericResponse<Any> {

        val queryUserArgs = HashMap<String, ByteArray>().apply {
            put("user_id", "user001".toByteArray())
        }
        val client = superChainUtil.getClient()
        val account = superChainUtil.getAccount()
        try {
            val queryUserTx = client.invokeContract(
                account,
                "wasm",
                "log_op",
                "queryFileInfoByUser",
                queryUserArgs
            )
            println("按用户查询结果：${queryUserTx.contractResponse.bodyStr}")
            return GenericResponse(HttpServletResponse.SC_OK,"","查询成功",queryUserTx.contractResponse.bodyStr)
        } catch (e: Exception) {
            println("❌ 查询失败：${e.message}")
            return GenericResponse(HttpServletResponse.SC_OK,"","查询失败",e.message)
        }

    }
    @GetMapping("/testSaveLog")
    fun testSaveLog(): GenericResponse<Any> {

        val log = UserPointLog().apply {
            userId = 1
            points = 100
            type = UserPointLogType.AUTO_PAY
            remark = "测试自动扣除100积分"
            createdAt = Timestamp(System.currentTimeMillis())
        }
        CommonUtil.userPointLogService!!.save(log)
        val txId = superChainUtil.pointsLogChain(log)
        if(txId.isNotEmpty()&&txId!="上链失败"){
            log.txId = txId
            CommonUtil.userPointLogService!!.updateById(log)
            println("日志ID:${log.id}，上链成功，回填txId")
        }
        return GenericResponse(HttpServletResponse.SC_OK,"","日志ID:${log.id}，上链成功",txId)

    }

    @GetMapping("/getLogById")
    fun getLogById(@RequestParam logId:String): GenericResponse<Any> {
        return superChainUtil.pointsLogChainGet(logId)
    }
}
```

## 三、链交互封装 SuperChainUtil

负责加载 `xchain.yml`、读取账户文件，并封装「写入流水」和「按 ID 查询」两个方法。

```kotlin
package com.example.server.v2.baidu.chain

import com.example.server.v2.point.entity.UserPointLog
import com.example.server.v2.point.entity.UserPointLogType
import com.example.server.v2.wd.util.CommonUtil
import cn.hutool.core.io.resource.Resource
import com.baidu.xuper.api.Account
import com.baidu.xuper.api.XuperClient
import com.baidu.xuper.config.Config
import com.example.common.response.GenericResponse
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.beans.factory.annotation.Value
import org.springframework.context.annotation.AnnotationConfigApplicationContext
import org.springframework.core.io.ResourceLoader
import org.springframework.stereotype.Service
import javax.servlet.http.HttpServletResponse

@Service
class SuperChainUtil{

    @Autowired
    private lateinit var resourceLoader: ResourceLoader

    @Value("\${app.baidu.chain.account}")
    private val chainAccount: String? = null
    @Value("\${app.baidu.chain.password}")
    private val chainPassword: String? = null
    @Value("\${app.baidu.chain.endpoint}")
    private val chainEndPoints: String? = null

    fun getClient(): XuperClient {
        val filePath = resourceLoader.getResource("classpath:chain/xchain.yml").file.absolutePath
        Config.setConfigPath(filePath)
        return XuperClient("127.0.0.1:37100")
    }
    fun getAccount(): Account {
        val filePath2 = resourceLoader.getResource("classpath:chain/").file.absolutePath
        return Account.getAccountFromFile(filePath2, "xxxxxxx")
    }

    fun stringToByteArray(str: String): ByteArray {
        return str.toByteArray(Charsets.UTF_8)
    }

    fun pointsLogChain(userPointLog: UserPointLog):String {
        try {
            println("正在发起合约调用...")
            val storeArgs = HashMap<String, ByteArray>().apply {
                put("id", stringToByteArray(userPointLog.id.toString()))
                put("user_id", stringToByteArray(userPointLog.userId.toString()))
                put("points", stringToByteArray(userPointLog.points.toString()))
                put("remark", stringToByteArray(userPointLog.remark.toString()))
                put("created_at", stringToByteArray(userPointLog.createdAt.toString()))
            }
            val client = getClient()
            val account = getAccount()
            val storeTx = client.invokeContract(
                account,
                "wasm", // 运行时（固定为 wasm）
                "log_4", // 你的合约名
                "storeUserPointsLog",
                storeArgs
            )
            println("✅ 存储成功!")
            println("存储结果：${storeTx.contractResponse.bodyStr}")
            println("交易 ID: ${storeTx.txid}")
            println("消耗 Gas: ${storeTx.gasUsed}")
            return storeTx.txid
        } catch (e: Exception) {
            println("❌ 存储失败：${e.message}")
            println("错误类型：${e.javaClass.simpleName}")
            e.printStackTrace()
            return "上链失败"
        }
    }

    fun pointsLogChainGet(id:String): GenericResponse<Any> {
        try {
            println("正在发起合约调用...")
            val storeArgs = HashMap<String, ByteArray>().apply {
                put("id", stringToByteArray(id))
            }
            val client = getClient()
            val account = getAccount()
            val storeTx = client.invokeContract(
                account,
                "wasm", // 运行时（固定为 wasm）
                "log_4", // 你的合约名
                "queryLogById",
                storeArgs
            )
            println("响应体：${storeTx.contractResponse.bodyStr}")
            println("信息: ${storeTx.contractResponse.message}")
            println("status: ${storeTx.contractResponse.status}")

            return GenericResponse(HttpServletResponse.SC_OK,"",storeTx.contractResponse.message,storeTx.contractResponse.bodyStr)
        } catch (e: Exception) {
            println("❌ 存储失败：${e.message}")
            println("错误类型：${e.javaClass.simpleName}")
            e.printStackTrace()
            return GenericResponse(HttpServletResponse.SC_INTERNAL_SERVER_ERROR,"",e.message.toString(),false)
        }
    }

//    fun getTest() {
//        val storeArgs = HashMap<String, ByteArray>().apply {
//            put("user_id", "user001".toByteArray())
//            put("hash_id", "abc123def456".toByteArray())
//            put("file_name", "合同文件.pdf".toByteArray())
//        }
//
//        println("=== 开始调用合约 ===")
//        println("合约名：log_op")
//        println("方法名：storeFileInfo")
//        println("参数：${storeArgs.mapValues { it.value.decodeToString() }}")
//        println()

//        try {
//            println("正在发起合约调用...")
//            println("使用的 authRequireId: ${account.authRequireId}")
//            println()
//
//            val storeTx = client.invokeContract(
//                account,
//                "wasm", // 运行时（固定为 wasm）
//                "log_op", // 你的合约名
//                "storeFileInfo",
//                storeArgs
//            )
//            println("✅ 存储成功!")
//            println("存储结果：${storeTx.contractResponse.bodyStr}")
//            println("交易 ID: ${storeTx.txid}")
//            println("消耗 Gas: ${storeTx.gasUsed}")
//        } catch (e: Exception) {
//            println("❌ 存储失败：${e.message}")
//            println("错误类型：${e.javaClass.simpleName}")
//            if (e.message?.contains("ACL not enough") == true) {
//                println()
//                println("⚠️ 权限不足错误！可能原因:")
//                println("1. 当前账户 ${account.akAddress} 没有调用 log_op 合约的权限")
//                println("2. 需要使用合约部署者账户或管理员账户")
//                println("3. 请联系链管理员将当前账户加入 ACL 白名单")
//            } else if (e is NullPointerException) {
//                println()
//                println("⚠️ 空指针错误！可能原因:")
//                println("1. account.authRequireId 未正确设置")
//                println("2. 当前 authRequireId: ${account.authRequireId}")
//                println("3. 请确认 xchain.yml 配置文件存在且正确")
//            }
//            e.printStackTrace()
//        }
//        println()

//        // 3. 调用 queryFileInfoByHash 查询 (不需要写权限，通常可以成功)
//        val queryHashArgs = HashMap<String, ByteArray>().apply {
//            put("hash_id", "abc123def456".toByteArray())
//        }
//        try {
//            val queryHashTx = client.invokeContract(
//                account,
//                "wasm",
//                "log_op",
//                "queryFileInfoByHash",
//                queryHashArgs
//            )
//            println("按 Hash 查询结果：${queryHashTx.contractResponse.bodyStr}")
//        } catch (e: Exception) {
//            println("❌ 查询失败：${e.message}")
//        }
//        println()
//
//        // 4. 调用 queryFileInfoByUser 查询
//        val queryUserArgs = HashMap<String, ByteArray>().apply {
//            put("user_id", "user001".toByteArray())
//        }
//        try {
//            val queryUserTx = client.invokeContract(
//                account,
//                "wasm",
//                "log_op",
//                "queryFileInfoByUser",
//                queryUserArgs
//            )
//            println("按用户查询结果：${queryUserTx.contractResponse.bodyStr}")
//        } catch (e: Exception) {
//            println("❌ 查询失败：${e.message}")
//        }
//        println()
//
//        // 5. 关闭客户端
//        client.close()
//    }

}
//
//fun main() {
//    // 1. 创建 Spring 容器并扫描指定包下的 Bean（替换为你的实际包名）
//    val context = AnnotationConfigApplicationContext("com.example.server.v2.baidu.chain")
//
//    // 2. 从容器中获取 SuperChainUtil 实例（Spring 会自动注入 resourceLoader）
//    val superChainUtil = context.getBean(SuperChainUtil::class.java)
//
//    // 3. 调用方法（此时 resourceLoader 已初始化）
//    superChainUtil.getTest()
//
//    // 4. 关闭容器（可选）
//    context.close()
//}
```
