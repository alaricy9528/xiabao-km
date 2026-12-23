---
title: 上下文、推理成本与延迟 · D1-04
publish: true
description: D1 AI 认知基础 · 主题 D1-04：一次调用的输入与输出两笔账、首字与逐字的延迟两段、三条降账路线；1 篇知识文章。
---

<div class="ai-learn ka-view ka-view--topic">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>上下文、推理成本与延迟</span></div>
  <div class="ka-card-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-04 · 主题</span>
      <span class="ka-tag plain">1 篇知识文章</span>
    </div>
    <h1>上下文、推理成本与延迟</h1>
    <p class="lede">学完能<em>把一次模型调用的成本与延迟拆开算</em>：分清输入与输出两笔单价、首字延迟与逐 token 间隔，再按任务选缓存、批处理或限输出的路线。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◆</span> 知识文章</h2>
    <a class="ka-topic-row" href="learn/d1/context-cost/context-cost-what-it-is/" data-no-popover="true"><span class="kn">01</span><span class="kt">上下文、推理成本与延迟：输入贵在长度，输出贵在逐字<small>两笔单价、两段延迟、三条降账路线、四组误读</small></span><span class="ko">→</span></a>
  </div>
  <div class="ka-topic-block">
    <h2><span>↗</span> 跨域依赖</h2>
    <p class="ka-topic-note"><b>先学</b> · <a href="learn/d1/llm-landscape/llm-what-it-is/" data-no-popover="true">D1-01 大模型在应用里占哪一格</a>——先分清模型、工具与应用各层责任，再谈一次调用花在哪。<br><b>延伸</b> · <a href="learn/d1/model-selection/capability-tier/" data-no-popover="true">D1-05 模型选型：把任务对到能力分层上</a>——同一批任务选哪一档；<a href="learn/d1/transformer/transformer-what-it-is/" data-no-popover="true">D1-02 Transformer 与注意力</a>——注意力计算与 KV 缓存从哪来。<br><b>风险</b> · <a href="learn/d4/llmops/" data-no-popover="true">D4-06 LLMOps 与上线运维</a>——成本预算与超时要在上线门禁里定，不能等账单出来才想起。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>·</span> 主题边界</h2>
    <p class="ka-topic-note">本主题讲「单次调用的成本与延迟结构」，不讲同一批任务该落到哪个档位（属 D1-05），不讲注意力的数学（属 D1-02），也不讲服务端如何调度与部署（属 D4-06 与 D4-01）。</p>
  </div>
  <nav class="ka-kp-nav"><a class="prev" href="learn/d1/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D1 AI 认知基础</div></a><a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a></nav>
</div>
