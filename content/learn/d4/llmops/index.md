---
title: LLMOps 与上线运维 · D4-06
publish: true
description: D4 AI 工程与平台 · 主题 D4-06：模型上线后运维对象从「进程存活」变成「行为在允诺范围内」，靠发布前门禁、发布中灰度、发布后观测三道闸门加一条回滚回路闭合；三条路线有先后，跳过门禁直接灰度就是赌。2 篇知识文章。
---

<div class="ai-learn ka-view ka-view--topic">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D4 AI 工程与平台</span> / <span>LLMOps 与上线运维</span></div>
  <div class="ka-card-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-amber)">D4-06 · 主题</span>
      <span class="ka-tag plain">2 篇知识文章</span>
    </div>
    <h1>LLMOps 与上线运维</h1>
    <p class="lede">学完能<em>说清模型上线后到底在运维什么</em>：为什么行为不可复现是分水岭、三道闸门各自判哪一件事、三条路线为什么有先后，以及把「有日志」「能回滚」「A/B 过」当成质量保证的四个误读。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◆</span> 知识文章</h2>
    <a class="ka-topic-row" href="learn/d4/llmops/llmops-what-it-is/" data-no-popover="true"><span class="kn">01</span><span class="kt">LLMOps：上线之后，运维到底在运什么<small>三处差异、三道闸门与回滚回路、三条路线、四组误读</small></span><span class="ko">→</span></a>
    <a class="ka-topic-row" href="learn/d4/llmops/eval-gate/" data-no-popover="true"><span class="kn">02</span><span class="kt">评测门禁：把「能上」写成可复算的分数<small>四步与分数卡、三种判分口径、三层门禁、四组误读</small></span><span class="ko">→</span></a>
  </div>
  <div class="ka-topic-block">
    <h2><span>↗</span> 跨域依赖</h2>
    <p class="ka-topic-note"><b>先学</b> · <a href="learn/d3/harness/" data-no-popover="true">D3-01 智能体架构与执行循环</a>——先分清模型与外面那层控制的分工，才知道运维的边界在哪。<br><b>延伸</b> · <a href="learn/d1/model-selection/" data-no-popover="true">D1-05 模型选型与能力边界</a>——门禁里的题集要从任务档位来。<br><b>风险</b> · <a href="learn/d5/permission-audit/" data-no-popover="true">D5-03 权限、人工审批与动作审计</a>——线上观测到异常之后，谁有权停、留什么证据。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>·</span> 主题边界</h2>
    <p class="ka-topic-note"><b>本主题</b>管「一个已经在跑的版本，怎样判断它还合格、不合格怎么退回来」。<b>D4-02 工作流与智能流程自动化</b>管流程里模型占哪一格、异常分支怎么走；<b>D4-07 企业 IT 架构中的 AI</b>管系统放在哪一层、和哪些系统互换数据；<b>D4-05 提示词配置与版本实验</b>管提示词与实验配置本身怎么组织。变更的「执行手段」不在这里，这里只管判定与退回。</p>
  </div>
  <nav class="ka-kp-nav"><a class="prev" href="learn/d4/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D4 AI 工程与平台</div></a><a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a></nav>
</div>
