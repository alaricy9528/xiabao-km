---
title: 多智能体协作：该不该拆、怎么交接、成本怎么算
publish: true
description: 一张图看懂多智能体协作：该拆的三条信号、主管-工人与对等无总指挥与流水线交接三种组织形态、交接物五件与 token 成本账、四组误读；多智能体不是越多越好，能拆、能交接、付得起账才拆。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>多智能体协作</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D3-09 · 多智能体协作</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2027-01-01</span>
    </div>
    <h1>多智能体协作：该不该拆、怎么交接、成本怎么算</h1>
    <p class="ka-art-lede">多智能体协作不是人越多越好：它把任务拆给几个独立窗口，再用交接物连起来，代价是 token 与返工。值不值得拆，看能不能拆、能不能交接、账算不算得平。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 多智能体协作：该不该拆、怎么交接、成本怎么算<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1120" role="img" aria-label="多智能体协作总览：01 该拆的三条信号，上下文放不下、子任务能并行、专长或权限不同；02 主管-工人、对等无总指挥、流水线交接三种组织形态；03 交接物五件——目标、已做、证据、未决、验收，以及两组成本读数；04 四组误读；底部结论是多智能体不是越多越好，能拆、能交接、付得起账才拆">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="256" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 什么时候该拆：三条信号，不是一种冲动</text>
<rect class="ka-fblock" x="40" y="92" width="820" height="54" rx="8"/>
<rect x="41" y="102" width="4" height="34" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="113">上下文放不下：子任务多、每步翻全文，窗口被挤满</text>
<text class="ka-fsmall" x="58" y="135" style="fill: var(--ka-onfill)">拆开各给一个窗口，单窗不再互相挤</text>
<rect class="ka-fblock" x="40" y="154" width="820" height="54" rx="8"/>
<rect x="41" y="164" width="4" height="34" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="175">子任务能并行：几件事互不依赖，可以先各自做完</text>
<text class="ka-fsmall" x="58" y="197" style="fill: var(--ka-onfill)">并行省时间，但汇总那一步仍要有人判断</text>
<rect class="ka-fblock" x="40" y="216" width="820" height="54" rx="8"/>
<rect x="41" y="226" width="4" height="34" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="237">专长或权限不同：要不同的工具、身份、判断标准</text>
<text class="ka-fsmall" x="58" y="259" style="fill: var(--ka-onfill)">给每个子任务配它最合适的工具与角色</text>
<text class="ka-fsmall" x="40" y="288" style="fill: var(--ka-onfill)">三条里凑不出一条，拆开只是多开几个窗口、多付一份 token</text>
<rect class="ka-fblock ka-fz-green" x="20" y="316" width="860" height="280" rx="12"/>
<text class="ka-fnum" x="40" y="346" style="fill: var(--ka-green)">02 三种组织形态：上下文在哪断，责任落给谁</text>
<rect class="ka-fblock" x="40" y="362" width="260" height="160" rx="8"/>
<rect x="41" y="372" width="4" height="32" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="58" y="392">主管-工人</text>
<text class="ka-fsmall" x="58" y="424" style="fill: var(--ka-onfill)">lead 拆活、派活、汇总</text>
<text class="ka-fsmall" x="58" y="450" style="fill: var(--ka-onfill)">强项：可拆、可并行</text>
<text class="ka-fsmall" x="58" y="476" style="fill: var(--ka-onfill)">代价：lead 判错全队错</text>
<text class="ka-fsmall" x="58" y="502" style="fill: var(--ka-onfill)">适用：广搜、调研</text>
<rect class="ka-fblock" x="320" y="362" width="260" height="160" rx="8"/>
<rect x="321" y="372" width="4" height="32" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="338" y="392">对等无总指挥</text>
<text class="ka-fsmall" x="338" y="424" style="fill: var(--ka-onfill)">共享板放契约，各自领活</text>
<text class="ka-fsmall" x="338" y="450" style="fill: var(--ka-onfill)">强项：不必有总指挥</text>
<text class="ka-fsmall" x="338" y="476" style="fill: var(--ka-onfill)">代价：进度不保证</text>
<text class="ka-fsmall" x="338" y="502" style="fill: var(--ka-onfill)">适用：可自组织探索</text>
<rect class="ka-fblock" x="600" y="362" width="260" height="160" rx="8"/>
<rect x="601" y="372" width="4" height="32" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftext" x="618" y="392">流水线交接</text>
<text class="ka-fsmall" x="618" y="424" style="fill: var(--ka-onfill)">上一个产出交给下一个</text>
<text class="ka-fsmall" x="618" y="450" style="fill: var(--ka-onfill)">强项：步骤清楚</text>
<text class="ka-fsmall" x="618" y="476" style="fill: var(--ka-onfill)">代价：一次漏后面全错</text>
<text class="ka-fsmall" x="618" y="502" style="fill: var(--ka-onfill)">适用：阶段清晰长流程</text>
<text class="ka-fsmall" x="40" y="556" style="fill: var(--ka-onfill)">先选形态再定验收：形态决定上下文在哪一刀切断、返工找谁</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="612" width="860" height="280" rx="12"/>
<text class="ka-fnum" x="40" y="642" style="fill: var(--ka-amber)">03 交接物五件与成本账：断点写什么，账怎么算</text>
<rect class="ka-fblock" x="40" y="658" width="152" height="64" rx="8"/>
<text class="ka-ftext" x="54" y="686">目标</text>
<text class="ka-fsmall" x="54" y="708" style="fill: var(--ka-onfill)">交什么、交到哪</text>
<rect class="ka-fblock" x="206" y="658" width="152" height="64" rx="8"/>
<text class="ka-ftext" x="220" y="686">已做</text>
<text class="ka-fsmall" x="220" y="708" style="fill: var(--ka-onfill)">做到哪、留什么</text>
<rect class="ka-fblock" x="372" y="658" width="152" height="64" rx="8"/>
<text class="ka-ftext" x="386" y="686">证据</text>
<text class="ka-fsmall" x="386" y="708" style="fill: var(--ka-onfill)">凭什么算做对</text>
<rect class="ka-fblock" x="538" y="658" width="152" height="64" rx="8"/>
<text class="ka-ftext" x="552" y="686">未决</text>
<text class="ka-fsmall" x="552" y="708" style="fill: var(--ka-onfill)">差什么、卡在哪</text>
<rect class="ka-fblock" x="704" y="658" width="152" height="64" rx="8"/>
<text class="ka-ftext" x="718" y="686">验收</text>
<text class="ka-fsmall" x="718" y="708" style="fill: var(--ka-onfill)">按什么判合格</text>
<rect class="ka-fblock" x="40" y="738" width="820" height="54" rx="8"/>
<rect x="41" y="748" width="4" height="34" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="58" y="758">多智能体研究系统：复杂研究任务比单 agent 高 90.2%，token 约 15 倍</text>
<text class="ka-fsmall" x="58" y="780" style="fill: var(--ka-onfill)">token 消耗解释了约 80% 的性能差异：省时间，也烧钱</text>
<rect class="ka-fblock" x="40" y="800" width="820" height="54" rx="8"/>
<rect x="41" y="810" width="4" height="34" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="58" y="820">反证：Cognition 在串行依赖任务上不用多智能体，交接会丢上下文</text>
<text class="ka-fsmall" x="58" y="842" style="fill: var(--ka-onfill)">子 agent 各做各的决策，矛盾时没人能判断，错误一路放大</text>
<text class="ka-fsmall" x="40" y="878" style="fill: var(--ka-onfill)">省的是单窗口压力，花的是 token 与交接返工：账能算平才拆</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="908" width="860" height="164" rx="12"/>
<text class="ka-fnum" x="40" y="938" style="fill: var(--ka-violet)">04 四组误读，都出在看形态不看账</text>
<text class="ka-fsmall" x="56" y="966" style="fill: var(--ka-onfill)">「agent 越多判断越强」→ 多开分支不增加判断，汇总那步照旧靠模型</text>
<text class="ka-fsmall" x="56" y="996" style="fill: var(--ka-onfill)">「拆开就等于并行」→ 有先后依赖的子任务并行只会互相等</text>
<text class="ka-fsmall" x="56" y="1026" style="fill: var(--ka-onfill)">「交接就是发条消息」→ 没写证据与验收，接手的只能重新猜</text>
<text class="ka-fsmall" x="56" y="1056" style="fill: var(--ka-onfill)">「形态选好就稳了」→ 不维护交接契约和预算，质量退回单 agent</text>
<text class="ka-fsay" x="40" y="1108" style="fill: var(--ka-muted)">多智能体不是越多越好：能拆、能交接、付得起账才拆</text>
    </svg>
    <div class="ka-fcap">图注：01 是该拆的三条信号，02 是主管-工人、对等无总指挥、流水线交接三种组织形态，03 是交接物五件与成本账的两组读数，04 是四种常见说法；整幅讲的是多智能体值不值得拆，看能不能拆、能不能交接、账算不算得平。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>什么时候该拆：三条信号，不是一种冲动</h2>
  <p class="ka-art-note">单智能体把上下文、工具和进度都装在一个窗口里，任务一长就互相挤；值得拆的信号只有三类——上下文放不下、子任务互不依赖能并行、需要不同专长或工具权限。凑不出这三类，拆开只多付一份成本。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三种组织形态：上下文在哪断，责任落给谁</h2>
  <p class="ka-art-note">主管-工人由 lead 拆活、派活、汇总验收，最常用也最吃 lead 的判断；对等模式没有总指挥，靠共享板上的契约与状态各自领活；流水线交接是上一个 agent 把产出交给下一个。形态决定上下文在哪断。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>交接物五件与成本账：断点写什么，账怎么算</h2>
  <p class="ka-art-note">交接物要写清五件——目标、已做、证据、未决、验收，缺一件就得重猜。成本不隐蔽：多智能体研究系统 token 用量约聊天 15 倍，换来复杂研究任务高 90.2%；串行依赖任务上 Cognition 反对多智能体。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都出在看形态不看账</h2>
  <p class="ka-art-note">agent 多不增加判断力，汇总那步照旧靠模型；有依赖的子任务并行只会互相等；交接只发消息不写证据与验收，接手方只能重猜；形态定完不维护契约与预算，质量退回单 agent。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.anthropic.com/engineering/multi-agent-research-system" target="_blank" rel="noopener">Anthropic《How we built our multi-agent research system》</a>（主从多智能体、90.2% 与约 15 倍 token 数据）；<a href="https://cognition.ai/blog/dont-build-multi-agents" target="_blank" rel="noopener">Cognition《Don't Build Multi-Agents》</a>（共享上下文与隐含决策两条原则）；<a href="https://openai.github.io/openai-agents-python/handoffs/" target="_blank" rel="noopener">OpenAI Agents SDK Handoffs 文档</a>（结构化交接）；<a href="https://arxiv.org/abs/2308.08155" target="_blank" rel="noopener">AutoGen（arXiv:2308.08155）</a>（多智能体对话框架）；<a href="https://arxiv.org/abs/2612.34628" target="_blank" rel="noopener">SMAT（arXiv:2612.34628）</a>（无总指挥对等协作的近期实证）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/multi-agent/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">多智能体协作</div></a>
    <a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a>
  </nav>
</div>
