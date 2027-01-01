---
title: 运行轨迹记录：把一次长跑拆成可复查的每一步
publish: true
description: 一张图看懂智能体运行轨迹记录：一次任务记成 span 树而不是对话副本，每一步记六样字段（动作、意图、结果、用量、父子、判定），存储要分层采样并脱敏、保留期按用途分两套；四组误读；轨迹不是对话副本，是每一步的动作、依据、结果与判定。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>智能体运行时</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-02 · 智能体运行时</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2027-01-02</span>
    </div>
    <h1>运行轨迹记录：把一次长跑拆成可复查的每一步</h1>
    <p class="ka-art-lede">跑完一次长任务，只留下一段对话和最后一句话，出事时几乎查不动。运行轨迹记录换一个单位：把一次任务写成带父子的步树，每一步留下动作、依据、结果与判定，才谈得上复查、复跑和评测。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 运行轨迹记录：把一次长跑拆成可复查的每一步<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1000" role="img" aria-label="运行轨迹记录总览：01 一次任务的四个步骤横条，规划、检索、写文件含重试、汇总，父子连成 span 树；02 每个 span 记六样字段，动作与参数、意图与依据、结果与状态、用量与耗时、父子与会话、判定与评分；03 存与采三列卡，全量留、采样留、必留加脱敏；04 四组误读；底部结论是轨迹不是对话副本，是每一步的动作、依据、结果与判定">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="236" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 一次任务一条轨迹：每一步是一个 span</text>
<rect class="ka-fblock" x="40" y="92" width="164" height="88" rx="8"/>
<rect x="41" y="102" width="4" height="34" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="56" y="120">① 规划</text>
<text class="ka-fsmall" x="56" y="146" style="fill: var(--ka-onfill)">想清要查什么</text>
<text class="ka-fsmall" x="56" y="168" style="fill: var(--ka-onfill)">1.2s</text>
<polyline points="208,130 240,136 208,142" fill="none" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<rect class="ka-fblock" x="248" y="92" width="164" height="88" rx="8"/>
<rect x="249" y="102" width="4" height="34" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="264" y="120">② 检索</text>
<text class="ka-fsmall" x="264" y="146" style="fill: var(--ka-onfill)">调工具，取 5 条</text>
<text class="ka-fsmall" x="264" y="168" style="fill: var(--ka-onfill)">3.4s</text>
<polyline points="416,130 448,136 416,142" fill="none" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<rect class="ka-fblock" x="456" y="92" width="164" height="88" rx="8"/>
<rect x="457" y="102" width="4" height="34" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="472" y="120">③ 写文件</text>
<text class="ka-fsmall" x="472" y="146" style="fill: var(--ka-onfill)">报错→重试 1 次</text>
<text class="ka-fsmall" x="472" y="168" style="fill: var(--ka-onfill)">0.9s＋1.8s</text>
<polyline points="624,130 656,136 624,142" fill="none" stroke="var(--ka-cyan)" stroke-width="2.5"/>
<rect class="ka-fblock" x="664" y="92" width="164" height="88" rx="8"/>
<rect x="665" y="102" width="4" height="34" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="680" y="120">④ 汇总</text>
<text class="ka-fsmall" x="680" y="146" style="fill: var(--ka-onfill)">结论＋引用</text>
<text class="ka-fsmall" x="680" y="168" style="fill: var(--ka-onfill)">2.1s</text>
<text class="ka-ftext" x="40" y="210">重试不是新任务：它挂在 ③ 下面当子步，父子连成一棵树</text>
<text class="ka-fsmall" x="40" y="244" style="fill: var(--ka-onfill)">日志是散行；轨迹有父子、耗时与结果：查一次失败，从根顺到出错那一步</text>
<rect class="ka-fblock ka-fz-green" x="20" y="292" width="860" height="270" rx="12"/>
<text class="ka-fnum" x="40" y="320" style="fill: var(--ka-green)">02 每个 span 记六样：缺一样就复查不了</text>
<rect class="ka-fblock" x="40" y="336" width="260" height="92" rx="8"/>
<rect x="41" y="346" width="4" height="32" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="56" y="358">动作与参数</text>
<text class="ka-fsmall" x="56" y="382" style="fill: var(--ka-onfill)">调了哪个工具、哪一步</text>
<text class="ka-fsmall" x="56" y="406" style="fill: var(--ka-onfill)">入参只留摘要与脱敏</text>
<rect class="ka-fblock" x="320" y="336" width="260" height="92" rx="8"/>
<rect x="321" y="346" width="4" height="32" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="336" y="358">意图与依据</text>
<text class="ka-fsmall" x="336" y="382" style="fill: var(--ka-onfill)">这一步想达成什么</text>
<text class="ka-fsmall" x="336" y="406" style="fill: var(--ka-onfill)">依据上一步哪条结果</text>
<rect class="ka-fblock" x="600" y="336" width="260" height="92" rx="8"/>
<rect x="601" y="346" width="4" height="32" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="616" y="358">结果与状态</text>
<text class="ka-fsmall" x="616" y="382" style="fill: var(--ka-onfill)">返回摘要＋成功或失败</text>
<text class="ka-fsmall" x="616" y="406" style="fill: var(--ka-onfill)">错误码、重试次数</text>
<rect class="ka-fblock" x="40" y="440" width="260" height="92" rx="8"/>
<rect x="41" y="450" width="4" height="32" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="56" y="462">用量与耗时</text>
<text class="ka-fsmall" x="56" y="486" style="fill: var(--ka-onfill)">输入/输出 token 数</text>
<text class="ka-fsmall" x="56" y="510" style="fill: var(--ka-onfill)">起止时间、等待与排队</text>
<rect class="ka-fblock" x="320" y="440" width="260" height="92" rx="8"/>
<rect x="321" y="450" width="4" height="32" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="336" y="462">父子与会话</text>
<text class="ka-fsmall" x="336" y="486" style="fill: var(--ka-onfill)">父步 id、任务根 id</text>
<text class="ka-fsmall" x="336" y="510" style="fill: var(--ka-onfill)">会话 id 与代码版本</text>
<rect class="ka-fblock" x="600" y="440" width="260" height="92" rx="8"/>
<rect x="601" y="450" width="4" height="32" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="616" y="462">判定与评分</text>
<text class="ka-fsmall" x="616" y="486" style="fill: var(--ka-onfill)">自检或评分器的结论</text>
<text class="ka-fsmall" x="616" y="510" style="fill: var(--ka-onfill)">有没有人工介入</text>
<text class="ka-fsmall" x="40" y="552" style="fill: var(--ka-onfill)">字段对齐 OpenTelemetry 的 GenAI 约定：模型、操作名、token 用量都有标准名</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="574" width="860" height="180" rx="12"/>
<text class="ka-fnum" x="40" y="604" style="fill: var(--ka-amber)">03 存与采：全留留不起，只留结果查不动</text>
<rect class="ka-fblock" x="40" y="620" width="260" height="80" rx="8"/>
<rect x="41" y="630" width="4" height="32" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="646">全量留</text>
<text class="ka-fsmall" x="56" y="670" style="fill: var(--ka-onfill)">评估期、低流量才划得来</text>
<text class="ka-fsmall" x="56" y="692" style="fill: var(--ka-onfill)">一期长跑烧出几十万 token</text>
<rect class="ka-fblock" x="320" y="620" width="260" height="80" rx="8"/>
<rect x="321" y="630" width="4" height="32" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="336" y="646">采样留</text>
<text class="ka-fsmall" x="336" y="670" style="fill: var(--ka-onfill)">头部＋尾部，中间按比例抽</text>
<text class="ka-fsmall" x="336" y="692" style="fill: var(--ka-onfill)">省成本，长尾失败易漏掉</text>
<rect class="ka-fblock" x="600" y="620" width="260" height="80" rx="8"/>
<rect x="601" y="630" width="4" height="32" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="616" y="646">必留＋脱敏</text>
<text class="ka-fsmall" x="616" y="670" style="fill: var(--ka-onfill)">报错、人工介入、写操作必留</text>
<text class="ka-fsmall" x="616" y="692" style="fill: var(--ka-onfill)">密钥与个人信息先打码</text>
<text class="ka-fsmall" x="40" y="730" style="fill: var(--ka-onfill)">保留期按用途分两套：调试几周就够，审计按合规年限——同一份轨迹两种留存</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="766" width="860" height="186" rx="12"/>
<text class="ka-fnum" x="40" y="796" style="fill: var(--ka-violet)">04 四组误读：多半把日志或对话记录当成轨迹</text>
<rect class="ka-fblock" x="40" y="812" width="400" height="60" rx="8"/>
<rect x="41" y="822" width="4" height="32" rx="2" fill="var(--ka-violet)"/>
<text class="ka-ftext" x="56" y="836">「有日志就等于有轨迹」</text>
<text class="ka-fsmall" x="56" y="858" style="fill: var(--ka-onfill)">散行没有父子与耗时，串不回一次任务</text>
<rect class="ka-fblock" x="460" y="812" width="400" height="60" rx="8"/>
<rect x="461" y="822" width="4" height="32" rx="2" fill="var(--ka-violet)"/>
<text class="ka-ftext" x="476" y="836">「存下 prompt 全文就能复查」</text>
<text class="ka-fsmall" x="476" y="858" style="fill: var(--ka-onfill)">全文不带状态与判定，也存不起、难脱敏</text>
<rect class="ka-fblock" x="40" y="884" width="400" height="60" rx="8"/>
<rect x="41" y="894" width="4" height="32" rx="2" fill="var(--ka-violet)"/>
<text class="ka-ftext" x="56" y="908">「记越多越好」</text>
<text class="ka-fsmall" x="56" y="930" style="fill: var(--ka-onfill)">采样与保留没定，越记越贵、越不敢用</text>
<rect class="ka-fblock" x="460" y="884" width="400" height="60" rx="8"/>
<rect x="461" y="894" width="4" height="32" rx="2" fill="var(--ka-violet)"/>
<text class="ka-ftext" x="476" y="908">「轨迹只用来事后追责」</text>
<text class="ka-fsmall" x="476" y="930" style="fill: var(--ka-onfill)">不喂回评测与回归，同样的失败还会再犯</text>
<text class="ka-fsay" x="40" y="986" style="fill: var(--ka-muted)">轨迹不是对话副本，是每一步的动作、依据、结果与判定</text>
    </svg>
    <div class="ka-fcap">图注：01 是一次任务的四个步骤与父子关系，02 是每个 span 要记的六样字段，03 是存储的三种做法，04 是四种常见说法；整幅讲的是运行轨迹记录该以什么为单位记、记什么、怎么存。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>一次任务一条轨迹：每一步是一个 span</h2>
  <p class="ka-art-note">日志一行行散着，只能看到「发生过什么」；轨迹把一次任务记成一棵树——每个 span 是一次动作，带父子、起止时间、结果与重试。失败步能顺着父链找到是谁给的前提，子步能看出是原动作还是补救。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>每个 span 记六样：缺一样就复查不了</h2>
  <p class="ka-art-note">六样缺一不可：动作与参数答做了什么，意图与依据答为什么，结果与状态答成不成，用量与耗时答贵不贵，父子与会话答属于哪次任务，判定与评分答算不算对。字段对齐 OpenTelemetry 的 GenAI 约定。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>存与采：全留留不起，只留结果查不动</h2>
  <p class="ka-art-note">全量留只在评估期和小流量划得来；线上要按头部、尾部与错误分层采，写操作和人工介入必留。落盘前脱敏——提示词和入参里的密钥、个人信息先打码；保留期按用途分两套，调试短、审计长。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读：多半把日志或对话记录当成轨迹</h2>
  <p class="ka-art-note">日志不等于轨迹，散行串不回一次任务；prompt 全文不是状态，不带判定也存不起；记录不是越多越好，没定采样与保留期只会越记越贵；轨迹也不只用于事后追责，喂回评测与回归才算闭环。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://opentelemetry.io/docs/specs/semconv/gen-ai/" target="_blank" rel="noopener">OpenTelemetry GenAI 语义约定</a>（span 与 gen_ai.* 属性、token 用量标准名）；<a href="https://openai.github.io/openai-agents-python/tracing/" target="_blank" rel="noopener">OpenAI Agents SDK Tracing 文档</a>（trace/span 模型与可替换 processor）；<a href="https://docs.langchain.com/langsmith/observability-concepts" target="_blank" rel="noopener">LangSmith Observability 概念文档</a>（trace 树、运行记录与采样取舍）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/agent-modes/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">智能体运行时</div></a>
    <a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a>
  </nav>
</div>
