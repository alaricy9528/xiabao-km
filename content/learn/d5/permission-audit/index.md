---
title: 权限、人工审批与动作审计 · D5-03
publish: true
description: D5 AI 治理与安全 · 主题 D5-03：agent 的风险落在动作上，动作可以切成三段时间分别设卡——做之前的授权、正在做的闸门、做完之后的证据；审计的判据不是有没有日志，而是别人能不能把一条动作拼回来。2 篇知识文章。
---

<div class="ai-learn ka-view ka-view--topic">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D5 AI 治理与安全</span> / <span>权限、人工审批与动作审计</span></div>
  <div class="ka-card-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-rot)">D5-03 · 主题</span>
      <span class="ka-tag plain">2 篇知识文章</span>
    </div>
    <h1>权限、人工审批与动作审计</h1>
    <p class="lede">学完能<em>说清控制点为什么必须压在动作上</em>：同一件事被切成三个时刻，各自卡什么、闸门按什么分级、证据要满足什么才算数，以及四组最容易混起来的说法。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>◆</span> 知识文章</h2>
    <a class="ka-topic-row" href="learn/d5/permission-audit/authorize-gate-evidence/" data-no-popover="true"><span class="kn">01</span><span class="kt">授权、闸门、证据：把 agent 的动作分成三段时间<small>三段时间上的卡点、按可逆性分级的闸门、可重建的证据链、四组误读</small></span><span class="ko">→</span></a>
    <a class="ka-topic-row" href="learn/d5/permission-audit/permission-least-privilege/" data-no-popover="true"><span class="kn">02</span><span class="kt">最小权限：agent 的权限按任务开，也按任务收<small>身份/范围/时效三层同心收窄、静态窄角色与按任务签发两条发法、四组误读</small></span><span class="ko">→</span></a>
  </div>
  <div class="ka-topic-block">
    <h2><span>↗</span> 跨域依赖</h2>
    <p class="ka-topic-note"><b>先学</b> · <a href="learn/d3/harness/" data-no-popover="true">D3-01 智能体架构与执行循环</a>——先分清模型与外面那层控制的分工，才知道权限装在哪。<br><b>延伸</b> · <a href="learn/d3/skills/skill-sandbox/" data-no-popover="true">D3-06 能力沙箱</a>——把权限边界装进封装里的工程做法。<br><b>风险</b> · <a href="learn/d5/" data-no-popover="true">D5 其余主题</a>——D5-06 接本篇，管出事之后的响应与复盘。</p>
  </div>
  <div class="ka-topic-block">
    <h2><span>·</span> 主题边界</h2>
    <p class="ka-topic-note">本主题与 D3-01 规划里的「权限」一项分工不同：那里讲怎么把权限做进 harness（工程实现），这里讲为什么这样设卡、责任落在谁、证据给谁看（治理口径）。与 D5-06 的分界是时间点：本主题管动作发生前后的拦截与留证，D5-06 管出事之后的响应流程与复盘。</p>
  </div>
  <nav class="ka-kp-nav"><a class="prev" href="learn/d5/" data-no-popover="true"><div class="kn">← 返回知识域</div><div class="kt">D5 AI 治理与安全</div></a><a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a></nav>
</div>
