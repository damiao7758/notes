---
layout: default
title: 首页
---

{%- assign article_pages = site.pages | where: "layout", "post" | sort: "date" | reverse -%}
{%- assign cat_order = "区块链,后端开发,运维,计算机视觉,自动化,逆向分析,游戏 GM" | split: "," -%}
{%- assign all_cats = article_pages | map: "category" | uniq -%}
{%- assign newest = article_pages | first -%}
{%- assign oldest = article_pages | last -%}

<div class="intro">
  <div class="eyebrow">持续更新中</div>
  <h1>闲散<span class="accent">文章</span></h1>
  <p>平时随手写的东西都放这儿 —— 游戏折腾、工具脚本、踩坑记录，想到啥写啥。</p>
  <div class="intro-stats">
    <div><b>{{ article_pages.size }}</b><span>篇文章</span></div>
    <div><b>{{ all_cats.size }}</b><span>个分类</span></div>
    <div><b>{{ oldest.date | date: "%Y" }}</b><span>最早一篇</span></div>
    <div><b>{{ newest.date | date: "%m-%d" }}</b><span>最近更新</span></div>
  </div>
  <div class="intro-meta">
    <div class="live-stats" id="liveStats" hidden>
      <span class="dot-live"></span>
      <span>今日 <b id="livePv">–</b> 次阅读 · 累计 <b id="liveUv">–</b> 位访客</span>
    </div>
    <button class="search-tip" id="searchTip" type="button">
      <svg width="13" height="13" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round"><circle cx="11" cy="11" r="7"/><path d="M20 20l-3.5-3.5"/></svg>
      <span class="tip-long">按 <kbd>Ctrl</kbd><kbd>K</kbd> 搜文章</span>
      <span class="tip-short">搜索文章</span>
    </button>
  </div>
</div>

<div class="cards-row">
  <section class="card hot-card">
    <div class="card-head">
      <span class="dot-live" id="hotDot" hidden></span>
      <span id="hotHeadText">最近更新</span>
      <span class="spacer"></span>
    </div>
    <ul class="hot-list" id="hotList" hidden></ul>
    <ul class="hot-list" id="recentList">
      {%- for p in article_pages limit: 5 %}
      <li><a href="{{ p.url | relative_url }}">
        <span class="hot-rank">{{ forloop.index }}</span>
        <span class="hot-title">{{ p.title }}</span>
        <span class="hot-views">{{ p.date | date: "%m-%d" }}</span>
      </a></li>
      {%- endfor %}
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
    <span id="trendHeadText">访问趋势</span>
    <span class="spacer"></span>
    <span class="trend-range" id="trendRange">近 30 天</span>
  </div>
  <div class="trend-body" id="trendBody">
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
  <ul class="week-top" id="weekTop" hidden></ul>
</section>

{%- for cat in cat_order %}
  {%- assign group = article_pages | where: "category", cat -%}
  {%- if group.size > 0 %}
<div class="section-title">{{ cat }}</div>

<ul class="post-list">
    {%- for p in group %}
  <li>
    <a href="{{ p.url | relative_url }}">
      <span class="meta"><time>{{ p.date | date: "%Y-%m-%d" }}</time></span>
      <span class="body">
        <span class="title">{{ p.title }}</span>
        {%- if p.description %}
        <span class="desc">{{ p.description }}</span>
        {%- endif %}
        <span class="chips">{% for t in p.tags %}<span class="chip">{{ t }}</span>{% endfor %}</span>
      </span>
      <svg class="arrow" width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg>
    </a>
  </li>
    {%- endfor %}
</ul>
  {%- endif %}
{%- endfor %}

<script>
(function () {
  fetch('https://junanfou.com/stats-data.json', { cache: 'no-cache' })
    .then(function (r) { return r.json(); })
    .then(function (d) {
      var box = document.getElementById('liveStats');
      if (!box || !d.totals) return;
      var fmt = function (n) { return n >= 10000 ? (n / 10000).toFixed(1) + '万' : n; };
      document.getElementById('livePv').textContent = fmt((d.today && d.today.pageviews) || 0);
      document.getElementById('liveUv').textContent = fmt(d.totals.visitors || 0);
      box.hidden = false;
    })
    .catch(function () {});
})();

/* 搜索提示 → 打开搜索面板 */
(function () {
  var tip = document.getElementById('searchTip');
  var btn = document.getElementById('searchBtn');
  if (!tip) return;
  tip.addEventListener('click', function () {
    if (btn) btn.click();
    else document.dispatchEvent(new KeyboardEvent('keydown', { key: 'k', ctrlKey: true }));
  });
})();
</script>
