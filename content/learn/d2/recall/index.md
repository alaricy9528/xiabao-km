---
title: 知识召回与 RAG · D2-05
publish: true
description: D2 知识工程 · 主题 D2-05：答不对先查取回——候选池、召回、重排、上下文逐层收窄，便宜的召回做宽、昂贵的重排做窄；三种召回各管一类问法，池子里没有的东西后三步都补不回。2 篇知识文章。
---

<div class="ai-learn ka-view ka-view--topic">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D2 知识工程</span> / <span>知识召回与 RAG</span></div>
  <div class="ka-card-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-violet)">D2-05 · 主题</span>
      <span class="ka-tag plain">2 篇知识文章</span>
    </div>
    <h1>知识召回与 RAG</h1>
    <p class="lede">学完能<em>说清一次取回要过几道关口、每道关口的判据为什么贵一档</em>：三种召回各管哪类问法、两段式为什么必须一宽一窄，以及「模型不行」其实发生在哪一步。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◆</span> 知识文章</h2>
    <a class="ka-topic-row" href="learn/d2/recall/recall-ceiling/" data-no-popover="true"><span class="kn">01</span><span class="kt">知识召回：答不对，往往在取回那一步就错了<small>五层收窄、三种召回的分工、两段式的成本差、四组误读</small></span><span class="ko">→</span></a>
    <a class="ka-topic-row" href="learn/d2/recall/recall-hybrid/" data-no-popover="true"><span class="kn">02</span><span class="kt">稀疏、稠密与混合召回：问法形态决定用哪路<small>两本账、四行路由、RRF 合名次、四组误读</small></span><span class="ko">→</span></a>
  </div>
  <div class="ka-topic-block">
    <h2><span>↗</span> 跨域依赖</h2>
    <p class="ka-topic-note"><b>先学</b> · <a href="learn/d2/knowledge-pipeline/" data-no-popover="true">D2-04 知识加工与消费链路</a>——候选池里的切片是怎么来的，决定召回能捞到什么。<br><b>延伸</b> · <a href="learn/d4/" data-no-popover="true">D4 AI 工程与平台</a>——索引怎么更新、权限怎么切、怎么灰度上线，归 D4-04。<br><b>风险</b> · <a href="learn/d5/" data-no-popover="true">D5 AI 治理与安全</a>——召回把谁的资料带进上下文，就是一次越权风险面。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◈</span> 主题边界</h2>
    <p class="ka-topic-note">本主题讲「取回与排序的机制和验收」；<b>D2-04</b> 讲「切成什么形态、由谁发起取数」，问「为什么它答不了计数」去那边；<b>D4-04 RAG 应用交付</b>讲把同一套东西交付成应用（索引增量更新、权限过滤、灰度与回滚），问「怎么上线、怎么不拖垮线上」去那边。</p>
  </div>
  <nav class="ka-kp-nav"><a class="prev" href="learn/d2/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D2 知识工程</div></a><a class="next" href="learn/d2/knowledge-pipeline/" data-no-popover="true"><div class="kn">相邻主题 →</div><div class="kt">知识加工与消费链路</div></a></nav>
</div>
