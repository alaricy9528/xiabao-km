---
title: Transformer 与注意力 · D1-02
publish: true
description: D1 AI 认知基础 · 主题 D1-02：Query、Key、Value 怎样算出一张注意力权重矩阵，位置编码、多头与平方成本为何是配套的三条补丁；1 篇知识文章。
---

<div class="ai-learn ka-view ka-view--topic">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>Transformer 与注意力</span></div>
  <div class="ka-card-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-02 · 主题</span>
      <span class="ka-tag plain">1 篇知识文章</span>
    </div>
    <h1>Transformer 与注意力</h1>
    <p class="lede">学完能<em>用一个架构例子说清上下文长度、延迟与资源占用的关系</em>：自注意力让每个词给全句打分、按权重取内容，整句并行换来的是平方成本；位置编码、多头分工与 KV 缓存是围着这笔账的三条补丁。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◆</span> 知识文章</h2>
    <a class="ka-topic-row" href="learn/d1/transformer/transformer-what-it-is/" data-no-popover="true"><span class="kn">01</span><span class="kt">Transformer：一句话里谁该看谁，一遍算完<small>Q/K/V 三步流水线、注意力权重矩阵、位置与多头补丁、四组误读</small></span><span class="ko">→</span></a>
  </div>
  <div class="ka-topic-block">
    <h2><span>↗</span> 跨域依赖</h2>
    <p class="ka-topic-note"><b>先学</b> · <a href="learn/d1/llm-landscape/llm-what-it-is/" data-no-popover="true">D1-01 大模型在应用里占哪一格</a>——先知道大模型在系统里站在哪，再看它内部的这台计算装置。<br><b>延伸</b> · D1-04 上下文、推理成本与延迟（规划中）——长度怎样直接变成等待与账单；<a href="learn/d3/context-memory/context-what-it-is/" data-no-popover="true">D3-08 上下文工程</a>——窗口装不下时怎么剪、怎么挪、怎么取。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>·</span> 主题边界</h2>
    <p class="ka-topic-note">本主题讲「一层注意力与一套 Transformer 的计算结构」，不讲解估口径与档位选择（属 D1-05），不讲上下文怎么经营（属 D3-08），也不重复拿到模型能力的几条路线（属 D1-01）。</p>
  </div>
  <nav class="ka-kp-nav"><a class="prev" href="learn/d1/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D1 AI 认知基础</div></a><a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a></nav>
</div>
