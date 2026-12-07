---
title: 智能流程自动化：模型只占流程里的一格
publish: true
description: 一张图看懂智能流程自动化：流程引擎管顺序、状态、超时与补偿，模型只补「这一步该怎么判」那一格。三种摆法看谁决定下一步，交界处靠结构化输出、校验与人工闸门交接。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D4 AI 工程与平台</span> / <span>工作流与智能流程自动化</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-amber)">D4-02 · 工作流与智能流程自动化</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-04</span>
    </div>
    <h1>智能流程自动化：模型只占流程里的一格</h1>
    <p class="ka-art-lede">真正要回答的不是「要不要用模型」，而是「模型放在流程的哪一格」。一句话记住了，剩下的是交界处那份契约。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 四个点位<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 620" role="img" aria-label="智能流程自动化一图总览：01 一条泳道，触发、取数、判断、审批、执行五个节点横排，判断是唯一放模型的一格；02 三种摆法，流程驱动、智能体驱动、分段混合，差别在谁决定下一步；03 交界契约，只回固定字段、越界就拦下、拦住谁接；04 三组误读；结论是自动化的是路径，判断得单独装">
      <text class="ka-fnum" x="20" y="30" style="fill: var(--ka-cyan)">01 一条流程</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="46" width="136" height="56" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="21" y="54" width="4" height="40" rx="2"/>
      <text class="ka-ftitle" x="36" y="72">触发</text>
      <text class="ka-fsmall" x="36" y="92" style="fill: var(--ka-onfill)">订单进来</text>
      <path d="M162 74h26" style="stroke: var(--ka-cyan); stroke-width: 2; fill: none" opacity="0.7"/>
      <path d="M184 68l10 6-10 6z" style="fill: var(--ka-cyan)" opacity="0.7"/>
      <rect class="ka-fblock ka-fz-cyan" x="201" y="46" width="136" height="56" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="202" y="54" width="4" height="40" rx="2"/>
      <text class="ka-ftitle" x="217" y="72">取数</text>
      <text class="ka-fsmall" x="217" y="92" style="fill: var(--ka-onfill)">三个系统</text>
      <path d="M343 74h26" style="stroke: var(--ka-cyan); stroke-width: 2; fill: none" opacity="0.7"/>
      <path d="M365 68l10 6-10 6z" style="fill: var(--ka-cyan)" opacity="0.7"/>
      <rect class="ka-fblock ka-fz-cyan" x="382" y="46" width="136" height="56" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="383" y="54" width="4" height="40" rx="2"/>
      <rect x="382" y="46" width="136" height="56" rx="9" fill="none" style="stroke: var(--ka-cyan); stroke-width: 2.5"/>
      <text class="ka-ftitle" x="398" y="72">判断</text>
      <text class="ka-fsmall" x="398" y="92" style="fill: var(--ka-text)">放模型的一格</text>
      <path d="M524 74h26" style="stroke: var(--ka-cyan); stroke-width: 2; fill: none" opacity="0.7"/>
      <path d="M546 68l10 6-10 6z" style="fill: var(--ka-cyan)" opacity="0.7"/>
      <rect class="ka-fblock ka-fz-cyan" x="563" y="46" width="136" height="56" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="564" y="54" width="4" height="40" rx="2"/>
      <text class="ka-ftitle" x="579" y="72">审批</text>
      <text class="ka-fsmall" x="579" y="92" style="fill: var(--ka-onfill)">人点确认</text>
      <path d="M705 74h26" style="stroke: var(--ka-cyan); stroke-width: 2; fill: none" opacity="0.7"/>
      <path d="M727 68l10 6-10 6z" style="fill: var(--ka-cyan)" opacity="0.7"/>
      <rect class="ka-fblock ka-fz-cyan" x="744" y="46" width="136" height="56" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="745" y="54" width="4" height="40" rx="2"/>
      <text class="ka-ftitle" x="760" y="72">执行</text>
      <text class="ka-fsmall" x="760" y="92" style="fill: var(--ka-onfill)">写回系统</text>
      <text class="ka-fsmall" x="20" y="130" style="fill: var(--ka-muted)">流程引擎管的是顺序、状态、超时与失败回退——它不会判断这张单据归谁、这笔金额对不上该怎么记</text>
      <text class="ka-fnum" x="20" y="170" style="fill: var(--ka-green)">02 三种摆法</text>
      <text class="ka-fnum" x="440" y="170" style="fill: var(--ka-amber)">03 交界契约</text>
      <rect class="ka-fblock ka-fz-green" x="20" y="182" width="400" height="60" rx="9"/><rect class="ka-fbar ka-fbar-green" x="21" y="190" width="4" height="44" rx="2"/>
      <text class="ka-ftitle" x="36" y="206">流程驱动</text>
      <text class="ka-ftext" x="36" y="232" style="fill: var(--ka-onfill)">下一格走哪，流程图说了算</text>
      <rect class="ka-fblock ka-fz-green" x="20" y="250" width="400" height="60" rx="9"/><rect class="ka-fbar ka-fbar-green" x="21" y="258" width="4" height="44" rx="2"/>
      <text class="ka-ftitle" x="36" y="274">智能体驱动</text>
      <text class="ka-ftext" x="36" y="300" style="fill: var(--ka-onfill)">模型自己挑下一步，路径不定</text>
      <rect class="ka-fblock ka-fz-green" x="20" y="318" width="400" height="60" rx="9"/><rect class="ka-fbar ka-fbar-green" x="21" y="326" width="4" height="44" rx="2"/>
      <text class="ka-ftitle" x="36" y="342">分段混合</text>
      <text class="ka-ftext" x="36" y="368" style="fill: var(--ka-onfill)">骨架照旧，只把几段放开</text>
      <rect class="ka-fblock ka-fz-amber" x="440" y="182" width="440" height="60" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="441" y="190" width="4" height="44" rx="2"/>
      <text class="ka-ftitle" x="456" y="206">只回固定字段</text>
      <text class="ka-ftext" x="456" y="232" style="fill: var(--ka-onfill)">不要一段话，要能填进表的值</text>
      <rect class="ka-fblock ka-fz-amber" x="440" y="250" width="440" height="60" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="441" y="258" width="4" height="44" rx="2"/>
      <text class="ka-ftitle" x="456" y="274">越界就拦下</text>
      <text class="ka-ftext" x="456" y="300" style="fill: var(--ka-onfill)">缺字段、超范围、对不上账</text>
      <rect class="ka-fblock ka-fz-amber" x="440" y="318" width="440" height="60" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="441" y="326" width="4" height="44" rx="2"/>
      <text class="ka-ftitle" x="456" y="342">拦住谁接</text>
      <text class="ka-ftext" x="456" y="368" style="fill: var(--ka-onfill)">退到人工闸门，不是重试到碰对</text>
      <text class="ka-fnum" x="20" y="404" style="fill: var(--ka-violet)">04 三组误读</text>
      <rect class="ka-fblock ka-fz-violet" x="20" y="416" width="272" height="88" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="21" y="424" width="4" height="72" rx="2"/>
      <text class="ka-ftext" x="36" y="444" style="fill: var(--ka-onfill)">画到图上就叫自动化</text>
      <text class="ka-fsmall" x="36" y="470" style="fill: var(--ka-onfill)">画得出来的是正常路径，</text>
      <text class="ka-fsmall" x="36" y="490" style="fill: var(--ka-onfill)">真正吃时间的是异常分支</text>
      <rect class="ka-fblock ka-fz-violet" x="314" y="416" width="272" height="88" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="315" y="424" width="4" height="72" rx="2"/>
      <text class="ka-ftext" x="330" y="444" style="fill: var(--ka-onfill)">有智能体就不要引擎</text>
      <text class="ka-fsmall" x="330" y="470" style="fill: var(--ka-onfill)">状态持久化、超时、补偿，</text>
      <text class="ka-fsmall" x="330" y="490" style="fill: var(--ka-onfill)">这几件事智能体不管</text>
      <rect class="ka-fblock ka-fz-violet" x="608" y="416" width="272" height="88" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="609" y="424" width="4" height="72" rx="2"/>
      <text class="ka-ftext" x="624" y="444" style="fill: var(--ka-onfill)">模型直接替人那一步</text>
      <text class="ka-fsmall" x="624" y="470" style="fill: var(--ka-onfill)">替得掉动作，</text>
      <text class="ka-fsmall" x="624" y="490" style="fill: var(--ka-onfill)">替不掉那一步的责任签章</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="532" width="860" height="76" rx="12" style="stroke: var(--ka-cyan); stroke-width: 2"/>
      <text class="ka-fbig" x="44" y="568" style="fill: var(--ka-text)">自动化的是路径，判断得单独装</text>
      <text class="ka-ftext" x="44" y="594" style="fill: var(--ka-onfill)">流程管顺序与兜底，模型管这一格里的取舍</text>
    </svg>
    <div class="ka-fcap">图注：01 是一条流程里各节点各自负责什么，02 与 03 依次讲模型该摆在哪、交界处怎么交接，04 是常被混起来的三对说法；底部一句是整篇的骨架 —— 路径可以画死，判断必须单独装。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>流程早就在跑，缺的是那一格判断</h2>
  <p class="ka-art-note">顺序、状态、超时、失败回退，流程引擎几十年前就管好了。它不会判断：这张单据归谁、这段说明合不合规、金额对不上按哪种口径记。模型补的正是这一格 —— 不是拿智能体重做流程，而是先找到只有人才判得了的那格。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三种摆法，差别在谁握着路径</h2>
  <p class="ka-art-note">流程驱动把下一步写死在图里，路径可测可审，代价是画不出来的情况接不住。智能体驱动把路径交给模型，能应付没预设的场景，代价是耗时与花费都不定。分段混合最常见：骨架照旧只放开几段，难点全压到交界处。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>交界处要有一份能执行的契约</h2>
  <p class="ka-art-note">模型交回来的必须是可校验的东西：固定字段、可枚举的取值、能对账的编号。校验不过就停下退回人工闸门，而不是让它重试到碰对为止。这一步决定自动化能不能上生产 —— 错在中间而没人发现，比慢一点贵得多。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>三组最常被混起来的说法</h2>
  <p class="ka-art-note">把审批画到图上不叫自动化：画得出来的是正常路径，真正吃时间的是异常分支。有智能体也不等于不要流程引擎：状态持久化、超时、补偿这些它不管。模型替得掉人那一步的动作，替不掉那一步的责任签章。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.anthropic.com/engineering/building-effective-agents" target="_blank" rel="noopener">Anthropic · Building effective agents</a>（workflow 与 agent 的分界：下一步由代码定还是由模型定）；<a href="https://blog.langchain.com" target="_blank" rel="noopener">LangChain Blog</a>（确定性步骤与自主步骤的混编实践）；<a href="https://temporal.io/blog" target="_blank" rel="noopener">Temporal Blog</a>（持久化执行、超时与补偿）。均于 2026-12-04 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d4/workflow/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">工作流与智能流程自动化</div></a>
    <a class="next" href="learn/d4/workflow/workflow-exception-branch/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">异常分支：流程里给「不确定」留一条路</div></a>
  </nav>
</div>
