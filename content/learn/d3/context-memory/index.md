---
title: 上下文工程与智能体记忆 · D3-08
publish: true
description: D3 智能体工程 · 主题 D3-08：模型只读得到本次窗口，上下文工程负责装配这份输入——裁、挪、取、隔四条路线、压缩的去留与可恢复性，以及记忆与上下文之间那次读入。2 篇知识文章。
---

<div class="ai-learn ka-view ka-view--topic">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>上下文工程与智能体记忆</span></div>
  <div class="ka-card-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-08 · 主题</span>
      <span class="ka-tag plain">2 篇知识文章</span>
    </div>
    <h1>上下文工程与智能体记忆</h1>
    <p class="lede">学完能<em>说清 Agent 每一步该看见什么</em>：窗口为什么是独立的一层装配、裁挪取隔四条根本路线各自的代价、压缩时留什么丢什么丢了怎么回来、记忆与上下文之间那次读入，以及省 token、记得多、上下文这三个最容易搞反的地方。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◆</span> 知识文章</h2>
    <a class="ka-topic-row" href="learn/d3/context-memory/context-what-it-is/" data-no-popover="true"><span class="kn">01</span><span class="kt">上下文工程：每一步只把该看的放进窗口<small>窗口定位、四条路线、记忆交界、三个误读</small></span><span class="ko">→</span></a>
    <a class="ka-topic-row" href="learn/d3/context-memory/context-compaction/" data-no-popover="true"><span class="kn">02</span><span class="kt">上下文压缩：摘要留下的与丢掉的是什么<small>去留三分法、三种触发、可恢复性、四组误读</small></span><span class="ko">→</span></a>
  </div>
  <div class="ka-topic-block">
    <h2><span>↗</span> 跨域依赖</h2>
    <p class="ka-topic-note"><b>先学</b> · <a href="learn/d1/llm-landscape/llm-what-it-is/" data-no-popover="true">D1-01 大模型在应用里占哪一格</a>——先看清模型层与外围工程层的分界。<br><b>延伸</b> · <a href="learn/d3/agent-modes/" data-no-popover="true">D3-02 智能体运行时</a>——中断恢复与运行轨迹怎么记录状态。<br><b>风险</b> · <a href="learn/d5/" data-no-popover="true">D5 AI 治理与安全</a>——长期记忆里的遗忘请求与数据合规。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◈</span> 主题边界</h2>
    <p class="ka-topic-note">本主题讲「窗口内装什么、怎么压缩与卸载」；<b>D3-06</b> 讲 Skills 指令压缩后按预算重附（技能封装侧，问「技能文件怎么管」去那边）；<b>D2-04</b> 讲候选切片怎么切、由谁取数；<b>D4-06</b> 讲上线门禁与版本回滚，问「能不能上线」去那边。</p>
  </div>
  <nav class="ka-kp-nav"><a class="prev" href="learn/d3/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D3 智能体工程</div></a><a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a></nav>
</div>
