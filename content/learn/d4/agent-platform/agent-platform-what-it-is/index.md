---
title: 智能体开发平台：模型之外的四层，决定 Agent 能不能上线
publish: true
description: 一张图看懂智能体开发平台：模型之外的四层（开发编排、运行托管、集成接入、管控留痕）、三条建法（画布编排、代码框架、托管运行时）的强项与代价、同一案例过四问的比法，以及把平台当模型外壳的四组误读。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D4 AI 工程与平台</span> / <span>智能体开发平台</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-amber)">D4-01 · 智能体开发平台</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-22</span>
    </div>
    <h1>智能体开发平台：模型之外的四层，决定 Agent 能不能上线</h1>
    <p class="ka-art-lede">同一个模型，为什么有的团队两周就能把 Agent 放到业务里，有的写了半年还停在演示？差距往往不在模型，而在模型之外的四层有没有平台接住。这张图讲清平台在架构里占的那一格、三条建法的取舍，以及用同一个案例比平台的四问。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 模型之外的四层：平台收走的是编排、运行、集成与管控<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1200" role="img" aria-label="智能体开发平台总览：01 模型与业务流程之间的分工，平台里装着开发、运行、集成、管控四层；02 画布编排、代码框架、托管运行时三条建法的强项与代价；03 同一案例过四问的核对卡；04 四组误读；底部结论是平台不比节点多少，比同一个案例少写多少胶水、出了事说不说得清">
      <text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">模型之外的一整层</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="352" rx="12"/>
      <text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 平台占哪一格：模型之外的一整层</text>
      <rect class="ka-fblock" x="44" y="94" width="812" height="40" rx="8"/>
      <rect class="ka-fbar ka-fbar-cyan" x="45" y="100" width="4" height="28" rx="2"/>
      <text class="ka-fsmall" x="60" y="120">业务场景与流程</text>
      <text class="ka-fsmall" x="220" y="120" style="fill: var(--ka-muted)">规则、审批、超时与补偿由 D4-02 流程引擎管</text>
      <line x1="450" y1="166" x2="450" y2="142" stroke="var(--ka-cyan)" stroke-width="3"/>
      <polygon points="450,136 440,150 460,150" fill="var(--ka-cyan)"/>
      <text class="ka-fsmall" x="466" y="155" style="fill: var(--ka-onfill)">拼成流程里的动作</text>
      <rect class="ka-fblock" x="44" y="170" width="812" height="126" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="45" y="180" width="4" height="28" rx="2"/>
      <text class="ka-ftext" x="60" y="200">智能体开发平台</text>
      <text class="ka-fsmall" x="240" y="200" style="fill: var(--ka-muted)">开发、运行、集成、管控四层统一底座</text>
      <rect class="ka-fblock" x="60" y="210" width="186" height="72" rx="8"/>
      <rect class="ka-fbar ka-fbar-cyan" x="61" y="218" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="76" y="236">开发</text>
      <text class="ka-fsmall" x="76" y="256" style="fill: var(--ka-muted)">编排控制流、调提示</text>
      <text class="ka-fsmall" x="76" y="276" style="fill: var(--ka-muted)">调试回放</text>
      <rect class="ka-fblock" x="256" y="210" width="186" height="72" rx="8"/>
      <rect class="ka-fbar ka-fbar-cyan" x="257" y="218" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="272" y="236">运行</text>
      <text class="ka-fsmall" x="272" y="256" style="fill: var(--ka-muted)">会话、状态、沙箱</text>
      <text class="ka-fsmall" x="272" y="276" style="fill: var(--ka-muted)">超时与伸缩</text>
      <rect class="ka-fblock" x="452" y="210" width="186" height="72" rx="8"/>
      <rect class="ka-fbar ka-fbar-cyan" x="453" y="218" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="468" y="236">集成</text>
      <text class="ka-fsmall" x="468" y="256" style="fill: var(--ka-muted)">工具接入、系统读写</text>
      <text class="ka-fsmall" x="468" y="276" style="fill: var(--ka-muted)">凭据与权限</text>
      <rect class="ka-fblock" x="648" y="210" width="186" height="72" rx="8"/>
      <rect class="ka-fbar ka-fbar-cyan" x="649" y="218" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="664" y="236">管控</text>
      <text class="ka-fsmall" x="664" y="256" style="fill: var(--ka-muted)">谁能改、谁批准</text>
      <text class="ka-fsmall" x="664" y="276" style="fill: var(--ka-muted)">每步动作留痕</text>
      <line x1="450" y1="330" x2="450" y2="306" stroke="var(--ka-cyan)" stroke-width="3"/>
      <polygon points="450,296 440,310 460,310" fill="var(--ka-cyan)"/>
      <text class="ka-fsmall" x="466" y="318" style="fill: var(--ka-onfill)">模型给出下一步</text>
      <rect class="ka-fblock" x="44" y="332" width="812" height="40" rx="8"/>
      <rect class="ka-fbar ka-fbar-cyan" x="45" y="338" width="4" height="28" rx="2"/>
      <text class="ka-fsmall" x="60" y="358">模型与推理</text>
      <text class="ka-fsmall" x="180" y="358" style="fill: var(--ka-muted)">选型、上下文窗口、单价与延迟由 D1 模型层决定</text>
      <text class="ka-fsmall" x="40" y="384" style="fill: var(--ka-onfill)">模型只负责给出下一步，平台收走的是四层怎么拼、怎么跑、怎么管</text>
      <rect class="ka-fblock ka-fz-green" x="20" y="414" width="860" height="302" rx="12"/>
      <text class="ka-fnum" x="40" y="446" style="fill: var(--ka-green)">02 三条建法：控制流握在谁手里</text>
      <text class="ka-fsmall" x="56" y="470" style="fill: var(--ka-onfill)">路线</text>
      <text class="ka-fsmall" x="262" y="470" style="fill: var(--ka-onfill)">强项</text>
      <text class="ka-fsmall" x="566" y="470" style="fill: var(--ka-onfill)">代价与限制</text>
      <rect class="ka-fblock" x="38" y="478" width="824" height="64" rx="8"/>
      <rect class="ka-fbar ka-fbar-green" x="39" y="486" width="4" height="44" rx="2"/>
      <text class="ka-ftext" x="56" y="502">画布编排</text>
      <text class="ka-fsmall" x="56" y="524" style="fill: var(--ka-muted)">节点与连线</text>
      <text class="ka-fsmall" x="262" y="502" style="fill: var(--ka-onfill)">业务看得懂、改流程不碰代码</text>
      <text class="ka-fsmall" x="262" y="524" style="fill: var(--ka-onfill)">上线快，业务能自助改</text>
      <text class="ka-fsmall" x="566" y="502" style="fill: var(--ka-onfill)">复杂循环、并行与状态一变就拧巴</text>
      <text class="ka-fsmall" x="566" y="524" style="fill: var(--ka-onfill)">调试与复用受画布限制</text>
      <rect class="ka-fblock" x="38" y="548" width="824" height="64" rx="8"/>
      <rect class="ka-fbar ka-fbar-green" x="39" y="556" width="4" height="44" rx="2"/>
      <text class="ka-ftext" x="56" y="572">代码框架</text>
      <text class="ka-fsmall" x="56" y="594" style="fill: var(--ka-muted)">控制流在代码里</text>
      <text class="ka-fsmall" x="262" y="572" style="fill: var(--ka-onfill)">复杂逻辑可控、可测试、进版本库</text>
      <text class="ka-fsmall" x="262" y="594" style="fill: var(--ka-onfill)">工具、状态、评测的积木现成</text>
      <text class="ka-fsmall" x="566" y="572" style="fill: var(--ka-onfill)">要工程团队，业务改不了流程</text>
      <text class="ka-fsmall" x="566" y="594" style="fill: var(--ka-onfill)">框架与依赖升级要跟着走</text>
      <rect class="ka-fblock" x="38" y="618" width="824" height="64" rx="8"/>
      <rect class="ka-fbar ka-fbar-green" x="39" y="626" width="4" height="44" rx="2"/>
      <text class="ka-ftext" x="56" y="642">托管运行时</text>
      <text class="ka-fsmall" x="56" y="664" style="fill: var(--ka-muted)">厂商管会话与沙箱</text>
      <text class="ka-fsmall" x="262" y="642" style="fill: var(--ka-onfill)">上线最快、运维最轻</text>
      <text class="ka-fsmall" x="262" y="664" style="fill: var(--ka-onfill)">沙箱、伸缩、工具由平台兜</text>
      <text class="ka-fsmall" x="566" y="642" style="fill: var(--ka-onfill)">绑定厂商，迁移要看协议</text>
      <text class="ka-fsmall" x="566" y="664" style="fill: var(--ka-onfill)">数据边界与合规要另算</text>
      <text class="ka-fsmall" x="40" y="704" style="fill: var(--ka-onfill)">三条路线没有通吃：复杂业务偏代码与画布，快上线偏托管；控制流握谁手里，代价就在谁身上</text>
      <rect class="ka-fblock ka-fz-amber" x="20" y="734" width="860" height="248" rx="12"/>
      <text class="ka-fnum" x="40" y="766" style="fill: var(--ka-amber)">03 同一案例过四问：开发、运行、集成、管控</text>
      <rect class="ka-fblock" x="38" y="778" width="194" height="160" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="39" y="786" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="54" y="806">开发</text>
      <text class="ka-fsmall" x="54" y="836" style="fill: var(--ka-muted)">改一处流程或循环，</text>
      <text class="ka-fsmall" x="54" y="860" style="fill: var(--ka-muted)">多久能复跑同一案例？</text>
      <text class="ka-fsmall" x="54" y="896" style="fill: var(--ka-onfill)">答不上：改动靠重搭</text>
      <rect class="ka-fblock" x="248" y="778" width="194" height="160" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="249" y="786" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="264" y="806">运行</text>
      <text class="ka-fsmall" x="264" y="836" style="fill: var(--ka-muted)">会话超时、沙箱异常，</text>
      <text class="ka-fsmall" x="264" y="860" style="fill: var(--ka-muted)">谁兜底、怎么恢复？</text>
      <text class="ka-fsmall" x="264" y="896" style="fill: var(--ka-onfill)">答不上：上线靠人盯</text>
      <rect class="ka-fblock" x="458" y="778" width="194" height="160" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="459" y="786" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="474" y="806">集成</text>
      <text class="ka-fsmall" x="474" y="836" style="fill: var(--ka-muted)">接一个新系统或工具，</text>
      <text class="ka-fsmall" x="474" y="860" style="fill: var(--ka-muted)">配协议还是写代码？</text>
      <text class="ka-fsmall" x="474" y="896" style="fill: var(--ka-onfill)">答不上：每接一个重写</text>
      <rect class="ka-fblock" x="668" y="778" width="194" height="160" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="669" y="786" width="4" height="24" rx="2"/>
      <text class="ka-ftext" x="684" y="806">管控</text>
      <text class="ka-fsmall" x="684" y="836" style="fill: var(--ka-muted)">谁能改、谁批准，</text>
      <text class="ka-fsmall" x="684" y="860" style="fill: var(--ka-muted)">每一步留没留痕？</text>
      <text class="ka-fsmall" x="684" y="896" style="fill: var(--ka-onfill)">答不上：出事说不清</text>
      <text class="ka-fsmall" x="40" y="964" style="fill: var(--ka-onfill)">同一个案例过四遍，答不上来的那一格，就是上线后要自己补的一层</text>
      <rect class="ka-fblock ka-fz-violet" x="20" y="1000" width="860" height="128" rx="12"/>
      <text class="ka-fnum" x="40" y="1032" style="fill: var(--ka-violet)">04 四组误读</text>
      <text class="ka-fsmall" x="40" y="1060" style="fill: var(--ka-onfill)">平台是模型的外壳——它卖的是运行时与管控</text>
      <text class="ka-fsmall" x="458" y="1060" style="fill: var(--ka-onfill)">节点越多越强——同一案例少写胶水才算数</text>
      <text class="ka-fsmall" x="40" y="1092" style="fill: var(--ka-onfill)">选了平台就不锁厂商——协议与数据能带走才算</text>
      <text class="ka-fsmall" x="458" y="1092" style="fill: var(--ka-onfill)">上线即完成——门禁、评测与回滚仍在 D4-06</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="1144" width="860" height="40" rx="10"/>
      <text class="ka-ftitle" x="44" y="1170">平台不比节点多少，比同一个案例里少写多少胶水、出了事说不说得清</text>
    </svg>
    <div class="ka-fcap">图注：01 是模型、平台与业务流程三层的分界，平台里装着开发、运行、集成、管控四层；02 是画布编排、代码框架、托管运行时三条建法的强项与代价；03 是用同一个案例过四问的核对卡；04 是常把平台当模型外壳的几组误读；整幅讲的是平台在架构里收走哪一层，不是某家产品的功能清单。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>平台占哪一格：模型之外的一整层</h2>
  <p class="ka-art-note">模型只给出下一步，任务跑完靠外面四层：编排管步骤怎么连、何时停；运行管会话、沙箱、超时与伸缩；集成管工具与系统读写；管控管谁能改、谁批准、怎么留痕。平台把这四层收进统一底座。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三条建法：控制流握在谁手里</h2>
  <p class="ka-art-note">差别在控制流握谁手里：画布摆成节点连线，业务看得懂、改流程不碰代码，复杂循环难表达；代码框架把控制流留在版本库，可测可控但要工程团队；托管运行时由厂商管会话、沙箱与伸缩，上线快，代价是绑定与数据边界。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>同一个案例，四个面怎么比</h2>
  <p class="ka-art-note">选平台别比功能清单，拿同一个案例过四问：改一处流程多久能复跑；会话超时、沙箱异常谁兜底；接新系统是配协议还是写代码；谁能改、谁批准、每步留没留痕。答不上来的那一格，就是上线后要自己补的一层。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读：平台不只是外壳</h2>
  <p class="ka-art-note">四组误读都源于把平台当模型外壳。它真正收走的是随规模变疼的运行时与管控：节点再多，改一处不能复跑、权限留痕说不清，最后仍要自建一层。平台不管上线门禁与回滚，也不决定流程怎么排，边界划清再比价。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.anthropic.com/engineering/building-effective-agents" target="_blank" rel="noopener">Anthropic《Building effective agents》</a>（workflow 按预定义代码路径编排、agent 动态决定流程与工具的分界）；<a href="https://modelcontextprotocol.io/specification" target="_blank" rel="noopener">Model Context Protocol 规范</a>（工具与资源的统一接入协议）；<a href="https://github.com/langchain-ai/langgraph" target="_blank" rel="noopener">LangGraph</a>（图式编排：节点、状态、检查点与人工中断）；<a href="https://github.com/openai/openai-agents-python" target="_blank" rel="noopener">OpenAI Agents SDK</a>（agents、handoffs、guardrails、tracing、sessions 的代码框架形态）；<a href="https://www.anthropic.com/engineering/code-execution-with-mcp" target="_blank" rel="noopener">Anthropic：Code execution with MCP</a>（工具接入与运行时如何被统一托管）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d4/agent-platform/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">智能体开发平台</div></a>
    <a class="next" href="learn/d4/workflow/workflow-model-step/" data-no-popover="true"><div class="kn">延伸 →</div><div class="kt">智能流程自动化：模型只占流程里的一格</div></a>
  </nav>
</div>
