---
title: 授权、闸门、证据：把 agent 的动作分成三段时间
publish: true
description: 一张图看懂 agent 动作的三段时间——做之前的最小权限、正在做的分级闸门、做完之后的证据链。审计的判据不是有没有日志，而是别人能不能把一条动作拼回来。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D5 AI 治理与安全</span> / <span>权限、人工审批与动作审计</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D5-03 · 权限、人工审批与动作审计</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-06</span>
    </div>
    <h1>授权、闸门、证据：把 agent 的动作分成三段时间</h1>
    <p class="ka-art-lede">模型说了什么很难管，agent 做了什么可以管。同一件事被切成三个时刻，每个时刻各设一道卡，缺哪一道都会退化成只能追责、不能防灾。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 三段时间<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 560" role="img" aria-label="agent 动作的三段时间总览：顶部一条时间轴分做之前、正在做、做完之后三段；01 授权给出身份、范围、时效三条；02 闸门按可逆程度分自动过、要人签、就地停三级；03 证据由谁批准、做了什么、结果如何三段拼成一条链；04 四组误读；底部结论是管不住它怎么想就管住它做了什么">
<text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">时间 →</text>
<text class="ka-fsmall" x="155" y="58" text-anchor="middle" style="fill: var(--ka-cyan)">做之前</text>
<text class="ka-fsmall" x="465" y="58" text-anchor="middle" style="fill: var(--ka-green)">正在做</text>
<text class="ka-fsmall" x="760" y="58" text-anchor="middle" style="fill: var(--ka-amber)">做完之后</text>
<path d="M40 72H860" style="stroke: var(--ka-muted); stroke-width: 1.5; fill: none"/>
<circle cx="155" cy="72" r="5" style="fill: var(--ka-cyan)"/>
<circle cx="465" cy="72" r="5" style="fill: var(--ka-green)"/>
<circle cx="760" cy="72" r="5" style="fill: var(--ka-amber)"/>
<path d="M155 78V104" style="stroke: var(--ka-cyan); stroke-width: 1.5; fill: none; stroke-dasharray: 4 4"/>
<path d="M465 78V104" style="stroke: var(--ka-green); stroke-width: 1.5; fill: none; stroke-dasharray: 4 4"/>
<path d="M760 78V104" style="stroke: var(--ka-amber); stroke-width: 1.5; fill: none; stroke-dasharray: 4 4"/>
<text class="ka-fnum" x="20" y="124" style="fill: var(--ka-cyan)">01 做之前 · 授权</text>
<circle cx="30" cy="143" r="4" style="fill: var(--ka-cyan)"/>
<text class="ka-ftitle" x="44" y="148">身份</text>
<text class="ka-fsmall" x="44" y="170" style="fill: var(--ka-onfill)">一张自己的凭证，不动人的账号</text>
<circle cx="30" cy="191" r="4" style="fill: var(--ka-cyan)"/>
<text class="ka-ftitle" x="44" y="196">范围</text>
<text class="ka-fsmall" x="44" y="218" style="fill: var(--ka-onfill)">只给这一步要碰的系统</text>
<circle cx="30" cy="239" r="4" style="fill: var(--ka-cyan)"/>
<text class="ka-ftitle" x="44" y="244">时效</text>
<text class="ka-fsmall" x="44" y="266" style="fill: var(--ka-onfill)">到期就失效，不是长期票</text>
<text class="ka-fnum" x="330" y="124" style="fill: var(--ka-green)">02 正在做 · 闸门</text>
<rect class="ka-fblock ka-fz-green" x="330" y="136" width="270" height="46" rx="8"/><rect class="ka-fbar ka-fbar-green" x="331" y="145" width="4" height="28" rx="2"/>
<text class="ka-ftitle" x="350" y="164">可逆动作</text>
<text class="ka-fsmall" x="582" y="164" text-anchor="end" style="fill: var(--ka-onfill)">自动过</text>
<rect class="ka-fblock ka-fz-green" x="330" y="192" width="270" height="46" rx="8"/><rect class="ka-fbar ka-fbar-green" x="331" y="201" width="4" height="28" rx="2"/>
<text class="ka-ftitle" x="350" y="220">不可逆动作</text>
<text class="ka-fsmall" x="582" y="220" text-anchor="end" style="fill: var(--ka-onfill)">要人签</text>
<rect class="ka-fblock ka-fzline-green" x="330" y="248" width="270" height="46" rx="8" style="stroke-width: 2.5"/>
<text class="ka-ftitle" x="350" y="276">越界动作</text>
<text class="ka-fsmall" x="582" y="276" text-anchor="end" style="fill: var(--ka-onfill)">就地停</text>
<text class="ka-fnum" x="640" y="124" style="fill: var(--ka-amber)">03 做完之后 · 证据</text>
<rect class="ka-fblock ka-fz-amber" x="640" y="132" width="240" height="38" rx="6"/>
<text class="ka-ftext" x="760" y="156" text-anchor="middle" style="fill: var(--ka-onfill)">谁批准</text>
<rect class="ka-fblock ka-fz-amber" x="640" y="174" width="240" height="38" rx="6"/>
<text class="ka-ftext" x="760" y="198" text-anchor="middle" style="fill: var(--ka-onfill)">做了什么</text>
<rect class="ka-fblock ka-fz-amber" x="640" y="216" width="240" height="38" rx="6"/>
<text class="ka-ftext" x="760" y="240" text-anchor="middle" style="fill: var(--ka-onfill)">结果如何</text>
<text class="ka-fsmall" x="640" y="270" style="fill: var(--ka-text)">· 写日志的不是它自己</text>
<text class="ka-fsmall" x="640" y="288" style="fill: var(--ka-text)">· 跨系统能拼回一条</text>
<text class="ka-fsmall" x="640" y="306" style="fill: var(--ka-text)">· 保留多久是设计项</text>
<text class="ka-fsmall" x="20" y="330" style="fill: var(--ka-muted)">先问它能碰什么，再问它能做什么</text>
<text class="ka-fsmall" x="330" y="330" style="fill: var(--ka-muted)">按不可逆程度分级，不按金额</text>
<text class="ka-fsmall" x="640" y="330" style="fill: var(--ka-muted)">能重建，才谈得上追责</text>
<text class="ka-fnum" x="20" y="358" style="fill: var(--ka-violet)">04 四组误读</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="370" width="200" height="86" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="21" y="379" width="4" height="68" rx="2"/>
<text class="ka-ftitle" x="38" y="396" style="fill: var(--ka-onfill)">日志不是证据</text>
<text class="ka-fsmall" x="38" y="418" style="fill: var(--ka-onfill)">日志能删，也能缺行</text>
<text class="ka-fsmall" x="38" y="438" style="fill: var(--ka-onfill)">拼不回一条就只是原料</text>
<rect class="ka-fblock ka-fz-violet" x="240" y="370" width="200" height="86" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="241" y="379" width="4" height="68" rx="2"/>
<text class="ka-ftitle" x="258" y="396" style="fill: var(--ka-onfill)">签字不是负责</text>
<text class="ka-fsmall" x="258" y="418" style="fill: var(--ka-onfill)">签字的人可能没看懂</text>
<text class="ka-fsmall" x="258" y="438" style="fill: var(--ka-onfill)">走量审批等于没审</text>
<rect class="ka-fblock ka-fz-violet" x="460" y="370" width="200" height="86" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="461" y="379" width="4" height="68" rx="2"/>
<text class="ka-ftitle" x="478" y="396" style="fill: var(--ka-onfill)">最小权限不是只读</text>
<text class="ka-fsmall" x="478" y="418" style="fill: var(--ka-onfill)">读写都能出事</text>
<text class="ka-fsmall" x="478" y="438" style="fill: var(--ka-onfill)">要的是范围，不是禁止</text>
<rect class="ka-fblock ka-fz-violet" x="680" y="370" width="200" height="86" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="681" y="379" width="4" height="68" rx="2"/>
<text class="ka-ftitle" x="698" y="396" style="fill: var(--ka-onfill)">能查不是能拦</text>
<text class="ka-fsmall" x="698" y="418" style="fill: var(--ka-onfill)">拦住靠闸门</text>
<text class="ka-fsmall" x="698" y="438" style="fill: var(--ka-onfill)">审计只负责事后说清</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="476" width="860" height="52" rx="12" style="stroke: var(--ka-cyan); stroke-width: 2"/>
<text class="ka-fbig" x="44" y="510" style="fill: var(--ka-text)">管不住它怎么想，就管住它做了什么</text>
</svg>
    <div class="ka-fcap">图注：01 02 03 依次是同一动作在做之前、正在做、做完之后的卡点，04 是四组常被混起来的说法；顶部那条轴说明它们是三个时刻，不是三套并列方案。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>授权：它能碰什么，在动手前就定完</h2>
  <p class="ka-art-note">权限不能照抄人的账号。人的账号绑着岗位和责任，agent 没有岗位，只有一个任务；按任务开权限的好处是任务结束权限自然消失，坏处是一个人可能同时要维护很多张凭证，工程上得能批量签发与回收。这一层做不好，后面两道闸门都是在给一个不该进门的人放行。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>闸门：按可逆程度分级，不按金额</h2>
  <p class="ka-art-note">分级看的是一步做错能不能退回，不是这笔钱多少。转账可以冲正，删掉一份归档、发出去一通通知都收不回来。闸门要放在不可逆那一步之前，让人看到的是「将要做什么」而不是「已经做了什么」；放错位置的审批只是事后通知，还多了一道走量的签字。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>证据：难点不在存，在能拼回来</h2>
  <p class="ka-art-note">一个动作往往跨模型调用、工具、业务系统三处，各自记各自的，事后就拼不成一条。所以写日志的装置要在 agent 之外，并且带上同一个动作号；保留多久按「这件事多久之后还会被问起」倒推。零数据保留听起来干净，但在需要重建动作的场合，它本身就是一个要解释的选择。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组最常被混起来的说法</h2>
  <p class="ka-art-note">日志是原料，证据是能重建的链条；签字是流程，负责是有人真的判断过；最小权限说的是范围，不是只读禁写；审计管事后说清，闸门管事中拦住。四组各差一层，混起来就会出现「审计很全、事故照发」的场面。</p>
  <div class="ka-art-src">
    <p>来源：美国司法部 2026-12-03 合规指引备忘录（多家聚合站转述，原文未直接核验，故不列链接）；<a href="https://ciomonitor.com/articles/rbi-finalises-model-risk-rules-with-kill-switches-for-agentic-ai" target="_blank" rel="noopener">印度 RBI《模型风险管理监管原则指引 2026》</a>（12-03 定稿：最小权限、端到端可追溯、权限复核、kill switch）；<a href="https://m.thepaper.cn/newsDetail_forward_34630269" target="_blank" rel="noopener">中国信通院可信互联网智能体首批评估</a>（12-01，采集工具调用链与行为轨迹）；<a href="https://m.10jqka.com.cn/20261204/c682547745.shtml" target="_blank" rel="noopener">金融 AI 安全两项团体标准</a>（12-02，资金类操作强制人工复核、全链路留痕）；<a href="https://news.qq.com/rain/a/20261205A07HK500" target="_blank" rel="noopener">腾讯新闻全球 AI 治理动向汇总</a>（12-04 欧盟拟启动程序、英国十项原则）。英国 AISI 监控漏检数据沿用 2026-12-04 记录。均于 2026-12-06 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d5/permission-audit/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">权限、人工审批与动作审计</div></a>
    <a class="next" href="learn/d3/skills/skill-sandbox/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">能力沙箱：把权限边界装进封装</div></a>
  </nav>
</div>
