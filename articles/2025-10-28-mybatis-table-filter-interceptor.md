---
title: 自定义 MyBatis 拦截器：自动给指定表拼过滤条件
date: 2025-10-28
tags: [Kotlin, MyBatis, 拦截器, SQL]
category: 后端开发
description: "几十个 Mapper 加动态 SQL 改不完，用一个 MyBatis 拦截器统一拼数据归属条件。"
---

场景：库里有几张表要看「数据归属」，只允许查 `is_collection = 1` 的行。但老代码里查询散落在几十个 Mapper、还有动态拼的 SQL，一个个改既改不完也改不干净。

思路是做成 MyBatis 拦截器，在 `StatementHandler.prepare` 阶段统一改写 SQL —— 业务代码一行不动，条件自动贴上。

真正难的不是拦截，而是三件事：

1. **和 MyBatis-Plus 分页拦截器共存**，别互相踩
2. **代理对象是套娃的**，`invocation.target` 往往是 JDK 动态代理再套 CGLIB，得层层剥到 `RoutingStatementHandler`
3. **去重** —— 一层拦不住就加两次 `AND`，SQL 直接语法错

## 一、注册：两个 Bean 都要写

```kotlin
import com.baomidou.mybatisplus.annotation.DbType
import com.baomidou.mybatisplus.autoconfigure.ConfigurationCustomizer
import com.baomidou.mybatisplus.extension.plugins.MybatisPlusInterceptor
import com.baomidou.mybatisplus.extension.plugins.inner.PaginationInnerInterceptor
import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration


@Configuration
class MybatisPlusConfig {
    /**
     * 配置 mybatis plus 分页，解决和 pageHelper 共存时，total总为0的错误
     */
    @Bean
    fun mybatisPlusInterceptor(): MybatisPlusInterceptor {
        val interceptor = MybatisPlusInterceptor()
        interceptor.addInnerInterceptor(paginationInnerInterceptor())
        return interceptor
    }

    @Bean
    fun paginationInnerInterceptor(): PaginationInnerInterceptor {
        val pageInterceptor = PaginationInnerInterceptor(DbType.POSTGRE_SQL)
        pageInterceptor.maxLimit = 9999
        return pageInterceptor
    }

    /**
     * 注册自定义 SQL 拦截器（关键：确保拦截器被 MyBatis 加载）
     */
    @Bean
    fun configurationCustomizer(): ConfigurationCustomizer {
        return ConfigurationCustomizer { configuration ->
            // 实例化自定义拦截器（传入目标表名和过滤字段）
            val tableFilterInterceptor = TableFilterInterceptor(
                targetTableName = "mydb.t_ad_goods",
                targetColumn = "is_collection"
            )
            configuration.addInterceptor(tableFilterInterceptor)
            val tableFilterInterceptor2 = TableFilterInterceptor(
                targetTableName = "mydb.t_ad_shops",
                targetColumn = "is_collection"
            )
            configuration.addInterceptor(tableFilterInterceptor2)
        }
    }
}
```

`PaginationInnerInterceptor` 必须先加，否则分页和过滤的 `LIMIT` 位置会打架。

## 二、拦截器本体

```kotlin
import org.apache.ibatis.executor.statement.StatementHandler
import org.apache.ibatis.executor.statement.RoutingStatementHandler
import org.apache.ibatis.mapping.BoundSql
import org.apache.ibatis.mapping.MappedStatement
import org.apache.ibatis.plugin.*
import org.apache.ibatis.reflection.SystemMetaObject
import org.springframework.cglib.proxy.Factory
import java.lang.reflect.InvocationHandler
import java.lang.reflect.Proxy
import java.sql.Connection
import java.util.*
import java.util.regex.Pattern

/**
 * MyBatis拦截器：自动为指定表的SELECT查询拼接过滤条件（支持多拦截器共存，避免SQL重复修改）
 * 核心修复：1. 穿透JDK/CGLIB多层代理 2. 表专属标记去重 3. 容错日志
 */
@Intercepts(
    Signature(
        type = StatementHandler::class,
        method = "prepare",
        args = [Connection::class, Integer::class]
    )
)
class TableFilterInterceptor(
    // 目标表名（格式：库名.表名，如 mydb.t_ad_goods）
    private val targetTableName: String,
    // 过滤字段（如 is_collection）
    private val targetColumn: String
) : Interceptor {

    // 表专属标记：用于判断SQL是否已处理（避免重复添加条件）
    // 格式：/*filtered_by_库名_表名*/（替换"."为"_"，兼容SQL注释语法）
    private val tableUniqueMarker = "/*filtered_by_${targetTableName.replace(".", "_")}*/"
    // 带标记的过滤条件（标记+原始条件，确保去重生效）
    private val markedFilterCondition = "$tableUniqueMarker $targetColumn = 1"


    /**
     * 拦截SQL预处理过程：修改SQL，添加过滤条件
     */
    @Throws(Throwable::class)
    override fun intercept(invocation: Invocation): Any {
        try {
            // 1. 穿透所有代理，获取原始的RoutingStatementHandler（确保有delegate属性）
            val target = invocation.target as StatementHandler
            val realStatementHandler = getRealTarget(target)

            // 2. 操作原始对象的delegate属性，获取BoundSql（SQL和参数容器）
            val metaObject = SystemMetaObject.forObject(realStatementHandler)
            val boundSql = metaObject.getValue("delegate.boundSql") as BoundSql
            val originalSql = boundSql.sql.trim()

            // 3. 空SQL直接放行
            if (originalSql.isEmpty()) {
                return invocation.proceed()
            }

            // 4. 处理SQL：只对目标表的SELECT语句添加条件（含去重判断）
            val mappedStatement = metaObject.getValue("delegate.mappedStatement") as MappedStatement
            val mapperMethodId = mappedStatement.id  // 例如：com.example.server.v2.vendor.mapper.AdGoodsMapper.findDistributionIdByCategory

            // 处理SQL时传入mapperMethodId（修改这一行）
            val processedSql = processSql(originalSql, mapperMethodId)
            metaObject.setValue("delegate.boundSql.sql", processedSql)

        } catch (e: Exception) {
            // 容错：处理失败不阻断应用，打印日志便于排查
            println(
                "[TableFilterInterceptor] 处理失败！" +
                    "目标表：$targetTableName，" +
                    "错误原因：${e.message}，" +
                    "当前代理对象类型：${(invocation.target as StatementHandler).javaClass.name}"
            )
        }

        // 继续执行MyBatis原始逻辑
        return invocation.proceed()
    }


    /**
     * 核心：穿透JDK/CGLIB多层代理，获取原始的RoutingStatementHandler
     * 最终确保返回对象是RoutingStatementHandler（其必然包含delegate属性）
     */
    private fun getRealTarget(target: Any): RoutingStatementHandler {
        var realTarget = target
        // 循环穿透所有代理层
        while (true) {
            realTarget = when {
                // 情况1：处理JDK动态代理（Proxy子类）
                Proxy.isProxyClass(realTarget.javaClass) -> {
                    val handler = Proxy.getInvocationHandler(realTarget)
                    getTargetFromInvocationHandler(handler) ?: break
                }
                // 情况2：处理CGLIB代理（判断是否实现Factory接口，无任何$符号）
                realTarget is Factory -> {  // 这里彻底不依赖$，不会标红
                    getTargetFromCglibProxy(realTarget) ?: break
                }
                // 情况3：已拿到非代理对象，退出循环
                else -> break
            }
        }

        // 校验：确保最终对象是RoutingStatementHandler（避免后续delegate访问失败）
        if (realTarget !is RoutingStatementHandler) {
            throw IllegalStateException(
                "代理穿透后未得到RoutingStatementHandler！" +
                    "实际对象类型：${realTarget.javaClass.name}，" +
                    "目标表：$targetTableName"
            )
        }
        return realTarget
    }


    /**
     * 从JDK动态代理的InvocationHandler中获取真实目标
     * 适配MyBatis常见的目标字段（h 或 target）
     */
    private fun getTargetFromInvocationHandler(handler: InvocationHandler): Any? {
        return try {
            handler.javaClass.declaredFields
                .firstOrNull { it.name == "h" || it.name == "target" }
                ?.apply { isAccessible = true }
                ?.get(handler)
        } catch (e: Exception) {
            null
        }
    }


    /**
     * 从CGLIB代理中获取真实目标（CGLIB代理的真实对象通常存在于父类的target字段）
     */
    private fun getTargetFromCglibProxy(proxy: Factory): Any? {
        return try {
            // CGLIB代理类的父类是原始类，从父类获取target字段
            val targetField = proxy.javaClass.superclass.getDeclaredField("target")
            targetField.isAccessible = true
            targetField.get(proxy)
        } catch (e: Exception) {
            null
        }
    }


    /**
     * 处理SQL：1. 只处理SELECT 2. 只处理目标表 3. 避免重复添加条件
     */
    private fun processSql(originalSql: String, mapperMethodId: String): String {

        // 判断是否为需要跳过的方法，是的话直接返回原始SQL
        val excludedMethods = listOf(
            // 这里填写需要排除的方法全限定名
            "com.example.server.v2.vendor.mapper.AdGoodsMapper.findDistributionIdByCategory",
            "com.example.server.v2.vendor.mapper.AdGoodsMapper.findIncomeByGoodsId"
        )
        if (excludedMethods.contains(mapperMethodId)) {
            return originalSql
        }

        // 步骤1：非SELECT语句直接放行
        if (!isSelectStatement(originalSql)) {
            return originalSql
        }

        // 步骤2：不包含目标表的SQL直接放行
        if (!containsTargetTable(originalSql)) {
            return originalSql
        }

        // 步骤3：已处理过（含表专属标记）的SQL直接放行（去重核心）
        if (originalSql.contains(tableUniqueMarker)) {
            return originalSql
        }

        // 步骤4：未处理，拼接带标记的过滤条件
        return appendFilterCondition(originalSql)
    }


    /**
     * 判断是否为SELECT语句（忽略大小写和前后空格）
     */
    private fun isSelectStatement(sql: String): Boolean {
        return sql.trim().uppercase(Locale.getDefault()).startsWith("SELECT")
    }


    /**
     * 检查SQL是否包含目标表（支持：原始表名、反引号包裹、带别名）
     * 例：匹配 mydb.t_ad_goods / `mydb`.`t_ad_goods` / mydb.t_ad_goods t
     */
    private fun containsTargetTable(sql: String): Boolean {
        val lowerSql = sql.lowercase(Locale.getDefault())
        val targetTableLower = targetTableName.lowercase(Locale.getDefault())
        // 处理反引号包裹的表名（如 `mydb`.`t_ad_goods`）
        val quotedTargetTableLower = "`" + targetTableName.replace(".", "`.`") + "`"

        // 只从FROM之后查找表名（避免匹配SELECT字段中的表名）
        val fromIndex = lowerSql.indexOf("from")
        if (fromIndex == -1) return false
        val sqlAfterFrom = lowerSql.substring(fromIndex)

        // 匹配表名的常见场景（空格/制表符/逗号/右括号分隔，避免子串匹配）
        return listOf(
            "$targetTableLower ", "$targetTableLower\t", "$targetTableLower,", "$targetTableLower)",
            "$quotedTargetTableLower ", "$quotedTargetTableLower\t", "$quotedTargetTableLower,", "$quotedTargetTableLower)"
        ).any { sqlAfterFrom.contains(it) }
    }


    /**
     * 拼接过滤条件：根据SQL是否有WHERE子句，选择追加AND或插入WHERE
     */
    private fun appendFilterCondition(sql: String): String {
        val keywordMatcher = KEYWORD_PATTERN.matcher(sql)
        var whereIndex = -1  // WHERE子句的起始位置
        var firstOtherKeywordIndex = -1  // 第一个非WHERE关键字（ORDER/GROUP等）的位置

        // 遍历SQL中的关键字，记录WHERE和其他关键字位置
        while (keywordMatcher.find()) {
            val keyword = keywordMatcher.group().uppercase(Locale.getDefault())
            when {
                "WHERE" == keyword -> whereIndex = keywordMatcher.start()
                firstOtherKeywordIndex == -1 -> firstOtherKeywordIndex = keywordMatcher.start()
            }
        }

        // 情况1：SQL已有WHERE子句 → 在WHERE后追加 "AND 带标记条件"
        if (whereIndex != -1) {
            val whereEndIndex = if (firstOtherKeywordIndex != -1 && firstOtherKeywordIndex > whereIndex) {
                firstOtherKeywordIndex  // WHERE子句到下一个关键字结束
            } else {
                sql.length  // WHERE子句到SQL末尾结束
            }
            val beforeWhere = sql.substring(0, whereEndIndex)
            val afterWhere = sql.substring(whereEndIndex)
            return "$beforeWhere AND $markedFilterCondition$afterWhere"
        }

        // 情况2：SQL无WHERE子句 → 插入 "WHERE 带标记条件"（在第一个非SELECT关键字前）
        val insertPosition = firstOtherKeywordIndex.takeIf { it != -1 } ?: sql.length
        val beforeInsert = sql.substring(0, insertPosition)
        val afterInsert = sql.substring(insertPosition)
        return "$beforeInsert WHERE $markedFilterCondition $afterInsert"
    }


    /**
     * 只对StatementHandler类型的对象生成代理（避免拦截其他无关对象）
     */
    override fun plugin(target: Any): Any {
        return if (target is StatementHandler) Plugin.wrap(target, this) else target
    }


    /**
     * 接收配置参数（当前需求无需额外配置，空实现）
     */
    override fun setProperties(properties: Properties) {}


    /**
     * 静态常量：匹配SQL中的关键字（WHERE/ORDER BY/GROUP BY等，用于定位条件插入位置）
     */
    companion object {
        private val KEYWORD_PATTERN = Pattern.compile(
            "\\b(WHERE|ORDER BY|GROUP BY|HAVING|LIMIT)\\b",
            Pattern.CASE_INSENSITIVE
        )
    }
}
```

## 三、几个坑，都是踩出来的

**必须剥代理，不能直接用 `invocation.target`**

同一个 `StatementHandler` 在 MyBatis 内部可能被包好几层：JDK 动态代理套 CGLIB，CGLIB 又套 JDK。直接对最外层 `SystemMetaObject.forObject`，`delegate.boundSql` 根本取不到 —— `delegate` 是 `RoutingStatementHandler` 的字段，代理对象上没有。所以要循环剥到真正的 `RoutingStatementHandler`。

JDK 代理取真实目标靠反射 `InvocationHandler` 里的 `h` 或 `target` 字段；CGLIB 代理的真实对象挂在代理类父类的 `target` 字段。两个都得处理，否则换个 Spring 版本就挂。

**去重靠 SQL 注释标记，不靠变量**

拦截器是单例，多个线程并发处理不同 SQL，用成员变量记「处理过没有」一定错。这里每张表生成一个专属注释 `/*filtered_by_mydb_t_ad_goods*/` 塞进条件里，下次再进来先看 SQL 里有没有这个标记。标记跟着 SQL 走，天然线程安全。

`replace(".", "_")` 把库名点号换掉，否则注释里出现 `.` 在某些方言下会被当语法错误。

**表名匹配要带分隔符**

`contains("mydb.t_ad_goods")` 这种裸子串匹配会误伤 `mydb.t_ad_goods_log`、`backup_mydb.t_ad_goods`。所以要把 `空格 / \t / 逗号 / 右括号` 这几种分隔符都列出来匹配一遍，反引号包裹的表名单独再匹配一次。

另外只能从 `FROM` 之后找表名 —— `SELECT t_ad_goods.id FROM xxx` 里字段名可能就叫表名，从头部找必误判。

**排除列表是必要的退路**

有些 Mapper 方法就是要查全量（统计、导出、对账），加了条件业务就错。`excludedMethods` 用 Mapper 方法全限定名精确匹配，比按 SQL 特征判断可靠得多。

**`LIMIT` 必须在关键字列表里**

没写 `LIMIT` 的话，`SELECT ... WHERE a=1 LIMIT 10` 会被当成「没有其他关键字」，条件拼到末尾变成 `... LIMIT 10 WHERE ...`，直接语法错。`ORDER BY / GROUP BY / HAVING / LIMIT` 四个都得在 `KEYWORD_PATTERN` 里。

**出异常必须 `proceed()`**

`catch` 块里只打日志，然后照样 `invocation.proceed()`。拦截器自己出 bug 不能让整个应用查不了库 —— 降级成「不过滤」比 500 好。
