---
title: 异常分支：流程里给「不确定」留一条路
publish: true
description: 一张图看懂流程里的第三态——模型答了但没把握时，路径要分到哪三条、每条要带什么。报错有类型可以自动回退，不确定没有类型，只能由流程显式接住。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D4 AI 工程与平台</span> / <span>工作流与智能流程自动化</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-amber)">D4-02 · 工作流与智能流程自动化</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-07</span>
    </div>
    <h1>异常分支：流程里给「不确定」留一条路</h1>
    <p class="ka-art-lede">流程里最难处理的不是报错，是模型答了一句「大概是这样」。报错有类型，能自动回退；不确定没有类型，只能由流程提前给它安排好去处。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 判定点与三条岔路<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 640" role="img" aria-label="异常分支总览：01 判定点分出可用、存疑、不可用三种状态；02 从判定点接出三条去向——重试、降级、转人工，各有触发条件；03 每条分支必须携带判定阈值、原因码、输入快照、次数与超时四项；04 三组误读；底部结论是把不确定当成一类输出，流程才敢自动跑">
<defs><marker id="kba-1207" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10Z" style="fill: var(--ka-cyan)"/></marker></defs>
<text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">判定 → 分流</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="250" height="300" rx="12"/>
<text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 为什么二元不够</text>
<rect class="ka-fblock" x="38" y="90" width="214" height="54" rx="8"/>
<text class="ka-ftitle" x="54" y="114">可用</text>
<text class="ka-fsmall" x="54" y="134" style="fill: var(--ka-muted)">阈值内，走下一格</text>
<rect class="ka-fblock" x="38" y="152" width="214" height="54" rx="8"/>
<text class="ka-ftitle" x="54" y="176">存疑</text>
<text class="ka-fsmall" x="54" y="196" style="fill: var(--ka-muted)">答了，但没把握</text>
<rect class="ka-fblock" x="38" y="214" width="214" height="54" rx="8"/>
<text class="ka-ftitle" x="54" y="238">不可用</text>
<text class="ka-fsmall" x="54" y="258" style="fill: var(--ka-muted)">超时、报错、格式坏</text>
<text class="ka-fsmall" x="40" y="296" style="fill: var(--ka-onfill)">三种状态，只备了两条路</text>
<rect class="ka-fblock ka-fz-green" x="286" y="44" width="594" height="300" rx="12"/>
<text class="ka-fnum" x="306" y="76" style="fill: var(--ka-green)">02 三条去向</text>
<rect class="ka-fblock" x="320" y="88" width="540" height="64" rx="8"/><rect class="ka-fbar ka-fbar-green" x="321" y="97" width="4" height="46" rx="2"/>
<text class="ka-ftitle" x="340" y="116">重试</text>
<text class="ka-fsmall" x="340" y="142" style="fill: var(--ka-onfill)">换约束或换证据再问一次，次数与超时写在流程里</text>
<rect class="ka-fblock" x="320" y="160" width="540" height="64" rx="8"/><rect class="ka-fbar ka-fbar-green" x="321" y="169" width="4" height="46" rx="2"/>
<text class="ka-ftitle" x="340" y="188">降级</text>
<text class="ka-fsmall" x="340" y="214" style="fill: var(--ka-onfill)">退回规则、默认值或上一版结果，并标明这是降级产物</text>
<rect class="ka-fblock" x="320" y="232" width="540" height="64" rx="8"/><rect class="ka-fbar ka-fbar-green" x="321" y="241" width="4" height="46" rx="2"/>
<text class="ka-ftitle" x="340" y="260">转人工</text>
<text class="ka-fsmall" x="340" y="286" style="fill: var(--ka-onfill)">带上原因码、候选与输入快照，人一次就能判断</text>
<path d="M270 194H278M278 120V264" style="stroke: var(--ka-cyan); stroke-width: 1.5; fill: none"/>
<path d="M278 120H316" marker-end="url(#kba-1207)" style="stroke: var(--ka-cyan); stroke-width: 1.5; fill: none"/>
<path d="M278 192H316" marker-end="url(#kba-1207)" style="stroke: var(--ka-cyan); stroke-width: 1.5; fill: none"/>
<path d="M278 264H316" marker-end="url(#kba-1207)" style="stroke: var(--ka-cyan); stroke-width: 1.5; fill: none"/>
<rect class="ka-fblock ka-fz-amber" x="20" y="364" width="860" height="104" rx="12"/>
<text class="ka-fnum" x="40" y="392" style="fill: var(--ka-amber)">03 分支要带什么</text>
<text class="ka-fsmall" x="880" y="392" text-anchor="end" style="fill: var(--ka-onfill)">分支不带证据，人接了也得从头查</text>
<rect class="ka-fblock" x="40" y="404" width="188" height="56" rx="8"/>
<text class="ka-ftitle" x="56" y="428">判定阈值</text>
<text class="ka-fsmall" x="56" y="450" style="fill: var(--ka-muted)">凭什么判存疑</text>
<rect class="ka-fblock" x="252" y="404" width="188" height="56" rx="8"/>
<text class="ka-ftitle" x="268" y="428">原因码</text>
<text class="ka-fsmall" x="268" y="450" style="fill: var(--ka-muted)">哪一步、为什么</text>
<rect class="ka-fblock" x="464" y="404" width="188" height="56" rx="8"/>
<text class="ka-ftitle" x="480" y="428">输入快照</text>
<text class="ka-fsmall" x="480" y="450" style="fill: var(--ka-muted)">人能回放那一次</text>
<rect class="ka-fblock" x="676" y="404" width="188" height="56" rx="8"/>
<text class="ka-ftitle" x="692" y="428">次数与超时</text>
<text class="ka-fsmall" x="692" y="450" style="fill: var(--ka-muted)">预算写在流程里</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="484" width="860" height="110" rx="12"/>
<text class="ka-fnum" x="40" y="514" style="fill: var(--ka-violet)">04 三组误读</text>
<text class="ka-fsmall" x="40" y="542" style="fill: var(--ka-onfill)">重试不等于修复——同一输入再问一次，只会得到同一个偏差</text>
<text class="ka-fsmall" x="40" y="564" style="fill: var(--ka-onfill)">异常分支不等于 try-catch——业务上的不确定要人签，程序报错才自动回退</text>
<text class="ka-fsmall" x="40" y="586" style="fill: var(--ka-onfill)">兜底不等于人工——人工同样有容量和时限，不排队就积成债</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="602" width="860" height="34" rx="10"/>
<text class="ka-ftitle" x="44" y="625">把不确定当成一类输出，流程才敢自动跑</text>
</svg>
    <div class="ka-fcap">图注：01 是判定点分出的三种状态，02 是从判定点接出的三条去向，03 是每条去向都要随身带的四项，04 是常被混起来的三组说法；整幅是一棵岔路，不是三条并行的流程。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>为什么二元判断不够</h2>
  <p class="ka-art-note">流程引擎只认两种回答：做成了、没做成。模型插进来后多出一种——答了，但没把握。当成成功放过去，错藏在一句读起来很顺的话里；当成失败退回去，本来能用的结果又被扔掉。所以要给它一个独立出口，而不是让它自己找地方落。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三条去向，各有触发条件</h2>
  <p class="ka-art-note">三条去向不是三种备选。重试得先改条件——换检索、拆小问题、加格式约束，同一个输入再问只会拿到同一个偏差。降级回答的是「这一步能否先不靠模型」，退回规则、默认值或上一版结果，并标明产物是降级的。转人工最贵，只留给不可逆、要签字的步骤。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>分支带什么，决定接手的人要不要从头查</h2>
  <p class="ka-art-note">阈值要和它的来源写在一起，否则调参时没人知道当初为什么定这个数；原因码要指到具体哪一步；输入快照要能回放那一次请求；次数与超时是流程变量，不是代码里的常量。四样缺一件，兜底就变成重新做一遍，而且做的人还不知道上一遍错在哪。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>三组最常被混起来的说法</h2>
  <p class="ka-art-note">重试不是修复；try-catch 接得住程序报错，接不住语义上的不确定；兜底也不等于人工，人工通道同样有容量和时限。三组混起来的后果是：异常分支看着很全，每条路都有去处，实际每条都通向「回头再说」。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://docs.temporal.io/encyclopedia/retry-policies" target="_blank" rel="noopener">Temporal 重试策略文档</a>（重试与超时作为可声明策略）；<a href="https://docs.camunda.io/docs/components/modeler/bpmn/error-events/" target="_blank" rel="noopener">Camunda BPMN 错误事件文档</a>（错误事件与边界事件以已知错误类型为前提）；<a href="https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html" target="_blank" rel="noopener">AWS Step Functions 错误处理</a>（Retry 与 Catch 字段）；<a href="https://www.anthropic.com/engineering/building-effective-agents" target="_blank" rel="noopener">Anthropic：Building effective agents</a>（人在回路与检查点）。均于 2026-12-07 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d4/workflow/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">工作流与智能流程自动化</div></a>
    <a class="next" href="learn/d4/workflow/workflow-model-step/" data-no-popover="true"><div class="kn">先看 →</div><div class="kt">智能流程自动化：模型只占流程里的一格</div></a>
  </nav>
</div>
