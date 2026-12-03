---
layout: default
title: 首页
---

<div class="intro">
  <div class="eyebrow">持续更新中</div>
  <h1>闲散<span class="accent">文章</span></h1>
  <p>平时随手写的东西都放这儿 —— 游戏折腾、工具脚本、踩坑记录，想到啥写啥。</p>
  <div class="intro-stats">
    {%- assign article_pages = site.pages | where: "layout", "post" -%}
    <div><b>{{ article_pages.size }}</b><span>篇文章</span></div>
    <div><b>7</b><span>个分类</span></div>
    <div><b>2022</b><span>最早一篇</span></div>
  </div>
  <div class="live-stats" id="liveStats" hidden>
    <span class="dot-live"></span>
    <span>累计 <b id="livePv">–</b> 次阅读 · <b id="liveUv">–</b> 位访客</span>
  </div>
</div>

<div class="cards-row">
  <section class="card hot-card">
    <div class="card-head">
      <span class="dot-live"></span>
      <span>热门文章</span>
      <span class="spacer"></span>
      <a href="{{ '/' | relative_url }}">数据来自自建统计</a>
    </div>
    <ul class="hot-list" id="hotList">
      <li class="ai-loading">加载中…</li>
    </ul>
  </section>

  <section class="card ai-card">
    <div class="card-head">
      <span>AI 每日新闻</span>
      <span class="spacer"></span>
      <a href="{{ '/ai-news.html' | relative_url }}">全部 →</a>
    </div>
    <ul class="ai-list" id="aiNews">
      <li class="ai-loading">加载中…</li>
    </ul>
  </section>
</div>

<section class="card trend-card" id="trendCard" hidden>
  <div class="card-head">
    <span class="dot-live"></span>
    <span>访问趋势</span>
    <span class="spacer"></span>
    <span class="trend-range">近 30 天</span>
  </div>
  <div class="trend-body">
    <div class="trend-chart">
      <svg id="trendSvg" viewBox="0 0 300 64" preserveAspectRatio="none" aria-hidden="true"></svg>
      <div class="trend-axis" id="trendAxis"></div>
    </div>
    <div class="trend-side">
      <div class="trend-block">
        <div class="trend-label">来源</div>
        <ul class="trend-list" id="trendRefs"></ul>
      </div>
      <div class="trend-block">
        <div class="trend-label">地区</div>
        <ul class="trend-list" id="trendGeo"></ul>
      </div>
    </div>
  </div>
</section>

<div class="section-title">区块链</div>

<ul class="post-list">
  <li>
    <a href="{{ '/articles/2026-03-16-xuperchain-chain-store.html' | relative_url }}">
      <span class="meta"><time>2026-03-16</time></span>
      <span class="body">
        <span class="title">百度超级链（XuperChain）上链与查询实践</span>
        <span class="chips"><span class="chip">区块链</span><span class="chip">Kotlin</span><span class="chip">Spring Boot</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
</ul>

<div class="section-title">后端开发</div>

<ul class="post-list">
  <li>
    <a href="{{ '/articles/2026-09-04-esign-saas-v3-integration.html' | relative_url }}">
      <span class="meta"><time>2026-09-04</time></span>
      <span class="body">
        <span class="title">e签宝 SaaS V3 API 接入：Kotlin 项目对接流程模板签署</span>
        <span class="chips"><span class="chip">Kotlin</span><span class="chip">e签宝</span><span class="chip">电子签</span><span class="chip">Spring Boot</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2025-11-22-unique-code-generator.html' | relative_url }}">
      <span class="meta"><time>2025-11-22</time></span>
      <span class="body">
        <span class="title">随机唯一码生成：16 位明文 + AES 加密成 26 位密文</span>
        <span class="chips"><span class="chip">Kotlin</span><span class="chip">AES</span><span class="chip">Base32</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2025-10-28-mybatis-table-filter-interceptor.html' | relative_url }}">
      <span class="meta"><time>2025-10-28</time></span>
      <span class="body">
        <span class="title">自定义 MyBatis 拦截器：自动给指定表拼过滤条件</span>
        <span class="chips"><span class="chip">Kotlin</span><span class="chip">MyBatis</span><span class="chip">拦截器</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
</ul>

<div class="section-title">运维</div>

<ul class="post-list">
  <li>
    <a href="{{ '/articles/2026-06-09-kotlin-openresty-prometheus.html' | relative_url }}">
      <span class="meta"><time>2026-06-09</time></span>
      <span class="body">
        <span class="title">Kotlin 项目接入 OpenResty + Prometheus + Grafana 全链路监控</span>
        <span class="chips"><span class="chip">Kotlin</span><span class="chip">Prometheus</span><span class="chip">OpenResty</span><span class="chip">监控</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2025-06-24-nginx-rtmp-live-server.html' | relative_url }}">
      <span class="meta"><time>2025-06-24</time></span>
      <span class="body">
        <span class="title">用 Nginx + nginx-http-flv-module 搭一台自己的直播服务器</span>
        <span class="chips"><span class="chip">Nginx</span><span class="chip">RTMP</span><span class="chip">HLS</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
</ul>

<div class="section-title">计算机视觉</div>

<ul class="post-list">
  <li>
    <a href="{{ '/articles/2025-09-16-region-people-counter.html' | relative_url }}">
      <span class="meta"><time>2025-09-16</time></span>
      <span class="body">
        <span class="title">仿百度「框选区域识别人数」：Tkinter + YOLOv8 做区域进出计数</span>
        <span class="chips"><span class="chip">Python</span><span class="chip">YOLO</span><span class="chip">目标跟踪</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2025-08-13-face-recognition-tool.html' | relative_url }}">
      <span class="meta"><time>2025-08-13</time></span>
      <span class="body">
        <span class="title">用 face_recognition 做一个人脸识别小工具：从单张比对到持久化人脸库</span>
        <span class="chips"><span class="chip">Python</span><span class="chip">OpenCV</span><span class="chip">人脸识别</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2025-08-07-yolo-people-count.html' | relative_url }}">
      <span class="meta"><time>2025-08-07</time></span>
      <span class="body">
        <span class="title">YOLO 实时人数统计：从「能跑」到「跑得顺」的五个版本</span>
        <span class="chips"><span class="chip">Python</span><span class="chip">YOLO</span><span class="chip">OpenCV</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
</ul>

<div class="section-title">自动化</div>

<ul class="post-list">
  <li>
    <a href="{{ '/articles/2025-09-11-jeecg-ocr-order-audit.html' | relative_url }}">
      <span class="meta"><time>2025-09-11</time></span>
      <span class="body">
        <span class="title">自动登录 + OCR 比对订单：把人工核对报表这件事自动化</span>
        <span class="chips"><span class="chip">Python</span><span class="chip">OCR</span><span class="chip">JeecgBoot</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
</ul>

<div class="section-title">逆向分析</div>

<ul class="post-list">
  <li>
    <a href="{{ '/articles/2026-05-06-museum-booking-api-analysis.html' | relative_url }}">
      <span class="meta"><time>2026-05-06</time></span>
      <span class="body">
        <span class="title">某场馆预约小程序接口分析：AES nonce、两类验证码与下单链路</span>
        <span class="chips"><span class="chip">逆向</span><span class="chip">AES</span><span class="chip">验证码</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2025-12-02-kwai-theater-decrypt.html' | relative_url }}">
      <span class="meta"><time>2025-12-02</time></span>
      <span class="body">
        <span class="title">某短剧 App（快手系）响应解密：密钥藏在 PNG 里</span>
        <span class="chips"><span class="chip">逆向</span><span class="chip">Android</span><span class="chip">加密</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2025-06-04-jsdecode-live.html' | relative_url }}">
      <span class="meta"><time>2025-06-04</time></span>
      <span class="body">
        <span class="title">某直播源 App 加密 JS 还原（极速播 / 电视大全）</span>
        <span class="chips"><span class="chip">逆向</span><span class="chip">Android</span><span class="chip">JS</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
</ul>

<div class="section-title">游戏 GM</div>

<ul class="post-list">
  <li>
    <a href="{{ '/articles/2023-11-09-rexuejianghu-gm.html' | relative_url }}">
      <span class="meta"><time>2023-11-09</time></span>
      <span class="body">
        <span class="title">热血江湖手游内置GM命令+物品ID</span>
        <span class="chips"><span class="chip">手游</span><span class="chip">逆向</span><span class="chip">物品ID</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2023-11-04-dahuaxiyou-gm.html' | relative_url }}">
      <span class="meta"><time>2023-11-04</time></span>
      <span class="body">
        <span class="title">大话西游手游 游戏内使用GM命令</span>
        <span class="chips"><span class="chip">手游</span><span class="chip">服务端</span><span class="chip">TypeScript</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2023-04-24-baibaosuiyue-xiyou-gm.html' | relative_url }}">
      <span class="meta"><time>2023-04-24</time></span>
      <span class="body">
        <span class="title">【百宝岁月西游】手游 开启内置GM方法</span>
        <span class="chips"><span class="chip">手游</span><span class="chip">客户端</span><span class="chip">Lua</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2022-12-15-tianshuqitan-3d-gm.html' | relative_url }}">
      <span class="meta"><time>2022-12-15</time></span>
      <span class="body">
        <span class="title">天书奇谈手游（3D版本）内置GM开启方法+GM命令</span>
        <span class="chips"><span class="chip">手游</span><span class="chip">客户端</span><span class="chip">Lua</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
  <li>
    <a href="{{ '/articles/2022-06-09-tianshuqitan-gm.html' | relative_url }}">
      <span class="meta"><time>2022-06-09</time></span>
      <span class="body">
        <span class="title">天书奇谈手游GM命令+全物品ID</span>
        <span class="chips"><span class="chip">手游</span><span class="chip">GM命令</span><span class="chip">全物品ID</span></span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
</ul>

<script>
(function () {
  fetch('https://junanfou.com/stats-data.json', { cache: 'no-cache' })
    .then(function (r) { return r.json(); })
    .then(function (d) {
      var box = document.getElementById('liveStats');
      if (!box || !d.totals) return;
      var pv = d.totals.pageviews || 0;
      if (pv <= 0) return;
      var fmt = function (n) { return n >= 10000 ? (n / 10000).toFixed(1) + '万' : n; };
      document.getElementById('livePv').textContent = fmt(pv);
      document.getElementById('liveUv').textContent = fmt(d.totals.visitors || 0);
      box.hidden = false;
    })
    .catch(function () {});
})();
</script>
