---
title: 智能体架构与执行循环 · D3-01
publish: true
description: D3 智能体工程 · 主题 D3-01：模型只会预测下一个 token，把它变成能干活的智能体，靠的是外面那层 Harness——装配上下文、执行工具、管权限与重试。3 篇知识文章。
---

<div class="ai-learn ka-view ka-view--topic">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>智能体架构与执行循环</span></div>
  <div class="ka-card-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-01 · 主题</span>
      <span class="ka-tag plain">3 篇知识文章</span>
    </div>
    <h1>智能体架构与执行循环</h1>
    <p class="lede">学完能<em>说清智能体凭什么能干活</em>：模型与 Harness 各管哪一段、这条工程线怎么从提示词一路搬家到整套机制、三条造法厚薄差在哪、每一步由谁判定做对，以及把它当模型问题看的三个误读。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◆</span> 知识文章</h2>
    <a class="ka-topic-row" href="learn/d3/harness/harness-what-it-is/" data-no-popover="true"><span class="kn">01</span><span class="kt">Harness 工程：模型之外那层，决定它能不能干活<small>架构定位、三次搬家、三条造法、三组误读</small></span><span class="ko">→</span></a>
    <a class="ka-topic-row" href="learn/d3/harness/harness-tool-contract/" data-no-popover="true"><span class="kn">02</span><span class="kt">工具契约：一个终端能顶掉二十几个工具<small>宽度光谱、三笔成本、按需加载、四组误读</small></span><span class="ko">→</span></a>
    <a class="ka-topic-row" href="learn/d3/harness/harness-verify/" data-no-popover="true"><span class="kn">03</span><span class="kt">验证闭环：谁来判断这一步做对了<small>双轨核对、判决口、三档判据、四组误读</small></span><span class="ko">→</span></a>
  </div>
  <div class="ka-topic-block">
    <h2><span>↗</span> 跨域依赖</h2>
    <p class="ka-topic-note"><b>先学</b> · <a href="learn/d1/llm-landscape/llm-what-it-is/" data-no-popover="true">D1-01 大模型在应用里占哪一格</a>——先分清模型层与外围工程层。<br><b>延伸</b> · <a href="learn/d3/mcp/" data-no-popover="true">D3-05 MCP</a>——动作空间用什么协议连进来。<br><b>延伸</b> · <a href="learn/d3/context-memory/" data-no-popover="true">D3-08 上下文工程与智能体记忆</a>——Harness 装配输入的那一段单独展开。<br><b>风险</b> · <a href="learn/d5/" data-no-popover="true">D5 AI 治理与安全</a>——权限与审计落在 Harness 这一层。</p>
  </div>
  <nav class="ka-kp-nav"><a class="prev" href="learn/d3/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D3 智能体工程</div></a><a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a></nav>
</div>
