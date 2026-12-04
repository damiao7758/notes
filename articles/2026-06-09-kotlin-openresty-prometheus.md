---
title: Kotlin 项目接入 OpenResty + Prometheus + Grafana 全链路监控
date: 2026-06-09
tags: [Kotlin, Prometheus, Grafana, OpenResty, 监控]
category: 运维
description: "只监控应用会漏掉网关那一层，把 OpenResty、Prometheus、Grafana 串成一条全链路。"
---

需求是这样的：Kotlin（Spring Boot）项目已经跑起来了，想看 QPS、看接口耗时、看状态码分布。但项目前面挂了一层 Nginx 做网关，如果只监控应用本身，网关那一层（比如静态资源、被 Nginx 直接挡掉的请求）就看不见。

所以目标是**两层都采**：

- 应用层 → Spring Boot Actuator 暴露 `/actuator/prometheus`
- 网关层 → OpenResty（带 lua 的 Nginx）自己算指标，暴露 `/metrics`

然后 Prometheus 同时抓两边，Grafana 出图。

这篇按 Windows 环境记录完整过程，踩到的坑标出来。

> 包名、应用名、端口等均为示例值。仅作技术记录。

## 一、整体架构

先把链路摊开，后面每一步都对得上号：

```
Kotlin 项目 :8383  ──/actuator/prometheus──┐
                                            ├──> Prometheus :9090 ──> Grafana :3000
OpenResty  :9091  ──/metrics───────────────┘
        │
        └── :80 反向代理到 :8383（顺便在应用前面挡一层）
```

四个组件，四个端口，职责分明：

| 组件 | 端口 | 干什么 |
| --- | --- | --- |
| Kotlin 项目 | 8383 | 业务 + actuator 暴露指标 |
| OpenResty | 80 / 9091 | 反向代理 + lua 统计网关指标 |
| Prometheus | 9090 | 定时拉取（scrape）上面两边 |
| Grafana | 3000 | 查 Prometheus 画图 |

## 二、应用侧：actuator + micrometer

`build.gradle.kts` 加两个依赖：

```kotlin
dependencies {
    // 监控核心
    implementation("org.springframework.boot:spring-boot-starter-actuator") {
        exclude(group = "org.springframework.boot", module = "spring-boot-starter-tomcat")
    }
    // Prometheus 指标输出格式
    implementation("io.micrometer:micrometer-registry-prometheus")
}
```

**注意那个 `exclude`**。`spring-boot-starter-actuator` 默认会带 tomcat，但如果项目本身用的是 Jetty 或者 Undertow，两个 servlet 容器同时存在会冲突——轻则启动报错，重则端口抢占。原文这么写说明项目里已经换过容器了。如果你的项目就是用 tomcat，这个 exclude 要去掉，否则启动直接挂。

`micrometer-registry-prometheus` 是"翻译层"：micrometer 是门面（facade），它负责把指标翻译成 Prometheus 的文本格式，暴露在 `/actuator/prometheus`。

然后开端点：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: prometheus,health  # 暴露监控接口
  metrics:
    tags:
      application: ${spring.application.name}
```

两件事：

- `exposure.include` **必须显式列出**。Spring Boot 2.x 起默认只暴露 `/actuator/health`，不写 `prometheus` 的话那个端点根本不存在，访问是 404
- `metrics.tags.application` 给所有指标统一打上应用名标签。**这个标签后面在 Grafana 里区分多实例非常关键**，不配的话所有实例的指标混在一起没法拆

## 三、网关侧：OpenResty + lua 模块

### 为什么不用现成的 nginx 模块

Nginx 有个 `nginx-prometheus-exporter`，但那是独立进程，只能给 `stub_status` 那点数据（连接数、请求总数），拿不到"按 host、按 status 分组的请求数"。

OpenResty 的好处是能跑 lua：直接在 `log_by_lua_block` 里按请求维度打点，维度想加什么加什么。

### 下载三个 lua 文件

用 [knyar/nginx-lua-prometheus](https://github.com/knyar/nginx-lua-prometheus) 这个库，需要三个文件：

```
prometheus.lua
prometheus_keys.lua
prometheus_resty_counter.lua
```

从仓库对应路径下载（`.lua` 后缀），放到统一目录，比如 `D:\openresty\lua\resty\`。

原笔记里是从 raw.githubusercontent.com 拿的 `prometheus_keys.lua`，**下载时注意别让浏览器把 `.lua` 变成 `.lua.txt`**——Windows 有时候会自作聪明改后缀，改完 lua 就 require 不到了。

### nginx.conf 完整配置

```lua
worker_processes 1;
error_log logs/error.log error;

# 必须有的 events 块（缺失会直接报错）
events {
    worker_connections 1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    # 指标存这个共享内存字典
    lua_shared_dict prometheus_metrics 10m;
    lua_package_path "D:/openresty/lua/resty/?.lua;;";

    init_worker_by_lua_block {
        prom = require("prometheus").init("prometheus_metrics")

        req_counter = prom:counter(
            "nginx_http_requests_total",
            "Total HTTP requests",
            {"host", "status"}
        )
    }

    # 反向代理到业务端口
    server {
        listen 80;
        location / {
            proxy_pass http://127.0.0.1:8383;
            proxy_set_header Host $host;
        }

        log_by_lua_block {
            req_counter:inc(1, {ngx.var.host, ngx.var.status})
        }
    }

    # 指标输出端口
    server {
        listen 9091;
        location /metrics {
            content_by_lua_block {
                prom:collect();
            }
        }
    }
}
```

几个要点：

**`events` 块必须写**。原笔记里明确记了这个坑：漏掉 `events {}` 之后 OpenResty 起不来，报错信息还不指向这里。Nginx 配置里 `events` 和 `http` 是同级的，`events` 不能省。

**`lua_package_path` 用正斜杠**。Windows 下也得写 `D:/openresty/lua/resty/?.lua`，不要写 `D:\openresty\...`。反斜杠在 lua 字符串里是转义符，`\o`、`\l` 这些拿不到你想要的结果。末尾的 `;;` 是保留默认搜索路径，别丢。

**`lua_shared_dict` 大小**。`10m` 存指标够用，但如果标签维度爆炸（比如把 `$request_uri` 当标签，带参数的 URL 每个都是新组合），字典会被撑满，然后开始 LRU 淘汰 → **指标数据静默丢失**。这个库专门有个 `nginx_metric_errors_total` 计数器报这个错。真要按 URI 打点，先把查询参数剔掉。

**`init_worker_by_lua_block`** 里初始化。每个 worker 都会执行一次，但 `prom:init()` 是线程安全的，重复调用没问题。

**打点位置选 `log_by_lua_block`**。这时候响应已经发完，能拿到最终的 `$status`。放在 `access` 阶段的话 status 还没定。

## 四、应用内的自定义指标

actuator 自带 JVM、HTTP 那些指标，但业务指标得自己埋。用 `HandlerInterceptor` 统一处理：

```kotlin
package com.example.server.v2.wd.util

import io.micrometer.core.instrument.MeterRegistry
import io.micrometer.core.instrument.Timer
import org.springframework.stereotype.Component
import org.springframework.web.servlet.HandlerInterceptor
import javax.servlet.http.HttpServletRequest
import javax.servlet.http.HttpServletResponse

@Component
class ApiMetricInterceptor(private val registry: MeterRegistry) : HandlerInterceptor {
    private val startAttr = "req_start_time"

    override fun preHandle(
        request: HttpServletRequest,
        response: HttpServletResponse,
        handler: Any
    ): Boolean {
        request.setAttribute(startAttr, System.nanoTime())
        return true
    }

    override fun afterCompletion(
        request: HttpServletRequest,
        response: HttpServletResponse,
        handler: Any,
        ex: Exception?
    ) {
        val start = request.getAttribute(startAttr) as Long
        val costNs = System.nanoTime() - start
        val uri = request.requestURI
        val status = response.status.toString()

        // Counter：QPS、请求总数
        registry.counter("api.request.total", "uri", uri, "status", status).increment()

        // Timer：接口耗时
        Timer.builder("api.request.duration")
            .tag("uri", uri)
            .tag("status", status)
            .register(registry)
            .record(costNs, java.util.concurrent.TimeUnit.NANOSECONDS)
    }
}
```

注册：

```kotlin
package com.example.server.v2.wd.util

import org.springframework.context.annotation.Configuration
import org.springframework.web.servlet.config.annotation.InterceptorRegistry
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer

@Configuration
class WebConfig(private val interceptor: ApiMetricInterceptor) : WebMvcConfigurer {
    override fun addInterceptors(registry: InterceptorRegistry) {
        registry.addInterceptor(interceptor).addPathPatterns("/**")
    }
}
```

三个细节值得说：

**用 `System.nanoTime()` 不用 `currentTimeMillis()`**。后者是墙上时间，NTP 校时的时候会跳变，算出来的耗时会变成负数或者几十秒。`nanoTime` 是单调递增的，只适合算差值（它没有绝对意义，别拿它当日历用）。

**Counter 和 Timer 都要带 `uri` + `status` 标签**。Counter 统计次数（QPS），Timer 统计耗时分布（还能算 P95/P99）。只埋 Counter 的话，接口慢了你只看得到"请求变少了"，看不到"慢在哪"。

**`requestURI` 有基数风险**。如果接口是 `/api/user/12345` 这种路径带 ID 的 RESTful 风格，每个 ID 都会生成一个独立的时间序列，几千个用户就把 Prometheus 撑爆了。生产环境应该用 `HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE` 拿路径模板（`/api/user/{id}`）：

```kotlin
val uri = request.getAttribute(
    HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE
) as? String ?: request.requestURI
```

这个坑很隐蔽——本地测几个接口一切正常，一上量 Prometheus 内存直接飙。

## 五、Prometheus 安装与配置

下载：<https://prometheus.io/download/>，选 `prometheus-xxx.windows-amd64.zip`。

解压到 `D:\prometheus`。**路径不要带中文和空格**，Prometheus 对路径处理不太健壮。

`prometheus.yml` 全量替换：

```yaml
global:
  scrape_interval: 1s

scrape_configs:
  # 1. Kotlin 项目（8383 端口）
  - job_name: kotlin-api
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["127.0.0.1:8383"]

  # 2. Nginx 网关指标（9091 端口）
  - job_name: nginx-gateway
    metrics_path: /metrics
    static_configs:
      - targets: ["127.0.0.1:9091"]
```

`scrape_interval: 1s` 这个值是**调试用的**，不是生产值。1 秒抓一次，Grafana 上图几乎是实时的，看效果很爽。代价是：

- 每分钟每目标 60 次请求，两个目标就是 120 次
- 时间序列的存储量翻 15 倍（默认是 15s）
- 如果后端偶尔响应慢，多次抓取会重叠

调通了之后建议改回 `15s`，PromQL 里 `rate(...[1m])` 也跟着放宽到 `[5m]`，曲线更平滑。原笔记用 `1s` 纯粹是为了调试时立刻看到数据变化，这个取舍合理。

启动（CMD，D 盘目录下）：

```plain
D:
cd D:\prometheus
prometheus.exe --config.file=prometheus.yml
```

**黑窗口别关**，关了 Prometheus 就停了。要长期跑得注册成 Windows 服务，用 `nssm` 或者 `sc create`。

浏览器打开 `http://127.0.0.1:9090/targets`，两个 target 都显示 `UP` 就对了：

<picture><source srcset="../assets/2026-06-kotlin-openresty-prometheus/1780648322648-12a9ce6f-6aae-4352-a969-30dc65f52926.webp" type="image/webp"><img src="../assets/2026-06-kotlin-openresty-prometheus/1780648322648-12a9ce6f-6aae-4352-a969-30dc65f52926.png" alt="Prometheus targets 两个目标均为 UP" loading="lazy" decoding="async"></picture>

如果显示 `DOWN`，点开看 error 那一列，通常是端口没监听或者路径写错。先手动 curl 一下 `http://127.0.0.1:8383/actuator/prometheus` 和 `http://127.0.0.1:9091/metrics`，确认两个端点各自能出数据，再回来查 Prometheus。

这一步能出的数据长这样（JVM 相关指标）：

<picture><source srcset="../assets/2026-06-kotlin-openresty-prometheus/1780646249133-02a647a4-6d05-40b0-929d-791f23851ce9.webp" type="image/webp"><img src="../assets/2026-06-kotlin-openresty-prometheus/1780646249133-02a647a4-6d05-40b0-929d-791f23851ce9.png" alt="actuator 暴露的 JVM 指标原文输出" loading="lazy" decoding="async"></picture>

网关那边的输出简短得多，正常情况只有：

```
# HELP nginx_metric_errors_total Number of nginx-lua-prometheus errors
# TYPE nginx_metric_errors_total counter
nginx_metric_errors_total 0
```

<picture><source srcset="../assets/2026-06-kotlin-openresty-prometheus/1780646278314-57750c2c-9d5b-4e0d-b284-4505bc133713.webp" type="image/webp"><img src="../assets/2026-06-kotlin-openresty-prometheus/1780646278314-57750c2c-9d5b-4e0d-b284-4505bc133713.png" alt="OpenResty /metrics 输出，errors 计数为 0" loading="lazy" decoding="async"></picture>

**这个 `errors` 计数器一定要盯**。它是 0 才说明一切正常；非 0 通常是共享字典满了（前面说的标签基数问题）或者 lua 里抛了异常。指标"看起来有数据"但实际已经在丢，就是靠这个发现的。

## 六、Grafana 安装与绑定

下载：<https://grafana.com/grafana/download?platform=windows>，推荐 `.msi` 一键包。

一路下一步，装完自动注册成 Windows 服务（所以不用像 Prometheus 那样挂着黑窗口）。

打开 `http://localhost:3000`，初始账号 `admin / admin`，**首次登录强制改密码**。

绑定数据源：

1. 左侧【Connections → Data sources → Add data source → Prometheus】
2. URL 填 `http://127.0.0.1:9090`
3. 点【Save & test】，出现绿色的成功提示就完事

<picture><source srcset="../assets/2026-06-kotlin-openresty-prometheus/1780648494412-0606f4a9-b32b-4f15-a18b-5cbd71a37c1c.webp" type="image/webp"><img src="../assets/2026-06-kotlin-openresty-prometheus/1780648494412-0606f4a9-b32b-4f15-a18b-5cbd71a37c1c.png" alt="Grafana 数据源绑定成功" loading="lazy" decoding="async"></picture>

如果 Save & test 报错，八成分两种情况：

- **连接被拒** → Prometheus 没起来，或者防火墙挡了 9090
- **连上了但返回 4xx** → URL 末尾多了斜杠，或者填成了 `/graph` 这类子路径

## 七、PromQL 与面板

【New → New dashboard → Add panel】，数据源选刚配的 Prometheus，然后填查询语句。

```plain
# 1. 项目总 QPS
sum(rate(http_server_requests_seconds_count[1m]))

# 2. Nginx 网关 QPS
sum(rate(nginx_http_requests_total[1m]))

# 3. 各状态码请求量
sum by(status)(rate(http_server_requests_seconds_count[1m]))

# 4. 接口平均耗时
sum(rate(http_server_requests_seconds_sum[1m])) / sum(rate(http_server_requests_seconds_count[1m]))
```

四条语句背后的逻辑是一套：

**为什么用 `rate` 不用原始 counter。** `http_server_requests_seconds_count` 是个只增不减的累计值，直接画出来是一条斜线，看不出任何信息。`rate(...[1m])` 算的是"最近 1 分钟每秒的增量"，也就是 QPS。**这是 Prometheus 里最容易犯的错**——新手经常直接把 counter 画出来，然后觉得"这图怎么是条直线"。

**为什么都要 `sum`。** 指标带了 `uri`、`status`、`instance` 一堆标签，每个组合都是一条独立曲线。不加聚合的话画面上是几十条线叠在一起。`sum(...)` 把所有合并成一条就是总量；`sum by(status)(...)` 保留 status 维度、合并其他，就能看到 200/4xx/5xx 各占多少。

**平均耗时为什么是 sum 除 sum。** 这其实是"总耗时 ÷ 总请求数"。不能用 `avg(rate(...))`，那是"各标签曲线速率的平均"，跟真实的平均响应时间完全是两码事。

**注意分母类型。** `http_server_requests_seconds_sum` 是"秒数总和"，除以 count 得到的是秒。如果图上是 0.05 这种值，意思是 50ms，别再乘 1000 的时候搞错。

调试期 `scrape_interval` 是 1s，所以 `[1m]` 窗口里有 60 个点，`rate` 结果还算稳。如果改回 15s 抓取，`[1m]` 只有 4 个点，曲线会抖得厉害，得同步改成 `[5m]`。

效果大概这样：

<picture><source srcset="../assets/2026-06-kotlin-openresty-prometheus/1780652114172-04dd323a-98aa-4311-b816-ad7475a7fa44.webp" type="image/webp"><img src="../assets/2026-06-kotlin-openresty-prometheus/1780652114172-04dd323a-98aa-4311-b816-ad7475a7fa44.png" alt="Grafana 面板：全局服务 QPS" loading="lazy" decoding="async"></picture>

图里能看到图例带着 `application`、`instance`、`job` 这些标签——这正是第二步配 `metrics.tags.application` 的意义。多实例部署时，靠这个标签就能拆开看每台机器。

## 八、几个容易漏的点

**actuator 端点别对公网开放。** `/actuator/prometheus` 里能看到 JVM 内存、线程数、类加载数，甚至部分配置信息。9091 那个 `/metrics` 同理。正确做法是**只监听内网或者 127.0.0.1**，Prometheus 也部署在同一台机器上。如果要跨机器抓，用防火墙限制来源 IP。

**`scrape_interval: 1s` 上线前必改。** 前面说过，调试期 1s 很爽，但长期跑会把磁盘吃满——Prometheus 默认保留 15 天，1s 采样下单个目标一天就是 8 万多个样本点。改回 15s 存储直接降到 1/15。

**`nginx.conf` 改完记得 reload，不是 restart。** `nginx -s reload` 会平滑加载新配置，不断连接；`restart` 会断掉正在传输的请求。

**Windows 下 Prometheus 和 Grafana 都要处理开机自启。** Grafana 的 msi 装完自动注册服务，Prometheus 是解压即用的绿色包，不注册服务的话重启就没了。用 `nssm install prometheus D:\prometheus\prometheus.exe` 最省事。

## 九、这套方案的价值

单看每一步都不复杂，价值在于**两层指标能对上**：

- 网关 QPS 高、应用 QPS 低 → 说明请求被 Nginx 挡掉了（静态资源、限流、404）
- 应用 QPS 正常但网关 QPS 掉了 → 上游有问题，或者 DNS/LB 出了状况
- 应用平均耗时涨、网关耗时也涨 → 确实是业务慢
- 应用耗时正常、网关耗时涨 → 慢在网络或者代理层

只看应用层是看不出这些差异的。这也是为什么值得多花力气在 OpenResty 那层埋点，而不是只接一个 actuator 就完事。

再往深可以做告警（Prometheus 的 `alerting_rules` + Alertmanager），但那属于另一篇的内容了。

---

参考：
- [掘金原文](https://juejin.cn/post/7541801054189060122)
- [OpenResty 下载](https://openresty.org/cn/download.html)
- [Prometheus 下载](https://prometheus.io/download/)
- [knyar/nginx-lua-prometheus](https://github.com/knyar/nginx-lua-prometheus)
- [Grafana 下载](https://grafana.com/grafana/download?platform=windows)
