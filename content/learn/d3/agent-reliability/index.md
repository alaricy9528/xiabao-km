---
title: 智能体评测与可靠性 · D3-10
publish: true
description: D3 智能体工程 · 主题 D3-10：智能体评测的对象是整条任务轨迹而不是一条回复，先要能复跑环境，再量跑得成（pass@k 与 pass^k）、会停（停止条件四条线）、坏了能回来（断点、回滚、幂等）三件事；四组误读都出在把一次跑通当常态。1 篇知识文章。
---

<div class="ai-learn ka-view ka-view--topic">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>智能体评测与可靠性</span></div>
  <div class="ka-card-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-10 · 主题</span>
      <span class="ka-tag plain">1 篇知识文章</span>
    </div>
    <h1>智能体评测与可靠性</h1>
    <p class="lede">学完能<em>说清智能体跑得稳不稳到底怎么量</em>：为什么评测对象是多步任务轨迹、pass@k 与 pass^k 两个口径差在哪、停止四条线与恢复三件事各管什么，以及把一次跑通当常态的四个误读。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◆</span> 知识文章</h2>
    <a class="ka-topic-row" href="learn/d3/agent-reliability/agent-reliability-what-it-is/" data-no-popover="true"><span class="kn">01</span><span class="kt">智能体评测与可靠性：把「跑成了」拆成成功率、停止与恢复<small>任务轨迹树、pass@k 与 pass^k、停止四条线与恢复三件事、四组误读</small></span><span class="ko">→</span></a>
  </div>
  <div class="ka-topic-block">
    <h2><span>↗</span> 跨域依赖</h2>
    <p class="ka-topic-note"><b>先学</b> · <a href="learn/d3/harness/" data-no-popover="true">D3-01 智能体架构与执行循环</a>——先分清模型与外面控制层的分工，才知道一条任务轨迹上该量什么。<br><b>延伸</b> · <a href="learn/d4/llmops/eval-gate/" data-no-popover="true">D4-06 LLMOps 与上线运维</a>——版本换新前相对冻结基线过门禁，不在此展开。<br><b>风险</b> · <a href="learn/d5/permission-audit/" data-no-popover="true">D5-03 权限、人工审批与动作审计</a>——越权与不可逆动作要交回人，谁批、留什么证据。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>·</span> 主题边界</h2>
    <p class="ka-topic-note"><b>本主题</b>管「这个智能体在任务里跑得稳不稳」：可复跑环境、成功率口径、停止条件与失败恢复。<b>D4-06 LLMOps 与上线运维</b>的评测门禁管「换一版相对冻结基线能不能上」，对象是版本分数；<b>D3-02 智能体运行时</b>管断点状态怎么存、怎么接回；<b>D1-05 模型选型与能力边界</b>管单次能力档位。权限审批与动作审计在 D5-03，这里只讲「该停就停、坏了能回来」。</p>
  </div>
  <nav class="ka-kp-nav"><a class="prev" href="learn/d3/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D3 智能体工程</div></a><a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a></nav>
</div>
