---
title: 智能体运行时 · D3-02
publish: true
description: D3 智能体工程 · 主题 D3-02：分清交互形态、权限审批、推理深度三层控制，为同一任务设计中断恢复、降级和运行轨迹记录。3 篇知识文章。
---

<div class="ai-learn ka-view ka-view--topic">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>智能体运行时</span></div>
  <div class="ka-card-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-02 · 已开通</span>
      <span class="ka-tag plain">3 篇知识文章</span>
    </div>
    <h1>智能体运行时</h1>
    <p class="lede">学完能<em>分清交互形态、权限审批、推理深度三层控制，为同一任务设计中断恢复、降级和运行轨迹记录</em>。先看「计划 / 思考 / Agent」这些名字各自落在哪一层。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◆</span> 知识文章</h2>
    <a class="ka-topic-row" href="learn/d3/agent-modes/agent-modes-knobs/" data-no-popover="true"><span class="kn">01</span><span class="kt">Agent 模式、计划模式、思考模式：三层控制<small>谁圈定范围 · 审批与沙箱两层 · 努力档与思考开关</small></span><span class="ko">→</span></a>
    <a class="ka-topic-row" href="learn/d3/agent-modes/agent-interrupt/" data-no-popover="true"><span class="kn">02</span><span class="kt">中断与恢复：长跑被打断之后，状态存在哪<small>断点四件套 · 副作用不可重复 · 重跑与续跑的判据</small></span><span class="ko">→</span></a>
    <a class="ka-topic-row" href="learn/d3/agent-modes/agent-trace/" data-no-popover="true"><span class="kn">03</span><span class="kt">运行轨迹记录：把一次长跑拆成可复查的每一步<small>span 树非对话副本 · 六样字段 · 分层采样、脱敏与两套保留期</small></span><span class="ko">→</span></a>
  </div>
  <div class="ka-topic-block">
    <h2><span>↗</span> 跨域依赖</h2>
    <p class="ka-topic-note"><b>先学</b> · D3-01 智能体架构与执行循环——先看清一次任务怎么输入、调工具、更新状态、停下。<br><b>边界</b> · D3-01 的「失败之后：重试、换路还是停」讲的是失败后的策略选择；本主题的「中断与恢复」讲的是被打断之后靠什么状态接上，两处不重复。<br><b>延伸</b> · <a href="learn/d3/skills/" data-no-popover="true">D3-06 Skills 与能力封装</a>——把可重复任务写成能被触发的能力。<br><b>风险</b> · <a href="learn/d5/" data-no-popover="true">D5-03 权限、人工审批与动作审计</a>——放行写权限之前，先想清楚授权范围与留痕。</p>
  </div>
  <nav class="ka-kp-nav"><a class="prev" href="learn/d3/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D3 智能体工程</div></a><a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a></nav>
</div>
