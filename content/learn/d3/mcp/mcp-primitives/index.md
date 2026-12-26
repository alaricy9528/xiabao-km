---
title: MCP 能力原语：工具归模型选，资源归应用给，提示归用户点
publish: true
description: 一张图看懂 MCP 三原语的分界不在返回什么，而在控制权归谁：提示由用户主动挑、资源由应用按上下文挂、工具由模型自己发现并调用；客户端侧还有反向三原语采样、根目录、信息征询，让服务器借宿主的模型、边界与用户。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>MCP</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-05 · MCP</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-27</span>
    </div>
    <h1>MCP 能力原语：工具归模型选，资源归应用给，提示归用户点</h1>
    <p class="ka-art-lede">同样由一台服务器提供，提示、资源、工具三样常被当成三个并列的功能位。真正的分界是控制权：谁决定它被用、谁去发现、怎么调用。把这层看清，服务器三原语与客户端反向三原语才站得成一盘棋。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 三原语：谁拍板、怎么发现、怎么调用<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1130" role="img" aria-label="MCP 能力原语总览：01 三原语按控制权分成用户控制的提示、应用控制的资源、模型控制的工具；02 每张原语卡问五行——谁触发、怎么发现、怎么调用、返回什么、例子；03 客户端反向三原语采样、根目录、信息征询；04 四组误读；底部结论是工具归模型选，资源归应用配，提示归用户点">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="150" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 三原语不是三个功能位，是三种控制权</text>
<rect class="ka-fblock" x="40" y="92" width="268" height="78" rx="8"/>
<rect x="41" y="100" width="4" height="62" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-fsmall" x="56" y="114" style="fill: var(--ka-onfill)">用户控制</text>
<text class="ka-ftext" x="56" y="138">提示 Prompts</text>
<text class="ka-fsmall" x="56" y="160" style="fill: var(--ka-onfill)">用户选了才注入</text>
<rect class="ka-fblock" x="315" y="92" width="270" height="78" rx="8"/>
<rect x="316" y="100" width="4" height="62" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-fsmall" x="331" y="114" style="fill: var(--ka-onfill)">应用控制</text>
<text class="ka-ftext" x="331" y="138">资源 Resources</text>
<text class="ka-fsmall" x="331" y="160" style="fill: var(--ka-onfill)">应用决定挂进上下文</text>
<rect class="ka-fblock" x="590" y="92" width="270" height="78" rx="8"/>
<rect x="591" y="100" width="4" height="62" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-fsmall" x="606" y="114" style="fill: var(--ka-onfill)">模型控制</text>
<text class="ka-ftext" x="606" y="138">工具 Tools</text>
<text class="ka-fsmall" x="606" y="160" style="fill: var(--ka-onfill)">模型自己挑、自己调</text>
<text class="ka-fsmall" x="40" y="184" style="fill: var(--ka-onfill)">决定权依次从用户交给应用、再交给模型——同一台服务器可以三样都提供</text>
<rect class="ka-fblock ka-fz-green" x="20" y="210" width="860" height="380" rx="12"/>
<text class="ka-fnum" x="40" y="240" style="fill: var(--ka-green)">02 每张原语卡问五行：谁触发、怎么发现、怎么调用、返回什么、例子</text>
<rect class="ka-fblock" x="40" y="258" width="270" height="250" rx="8"/>
<rect x="41" y="266" width="4" height="44" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftitle" x="56" y="288">提示 Prompts</text>
<text class="ka-fsmall" x="56" y="322" style="fill: var(--ka-onfill)">触发：用户在菜单里选</text>
<text class="ka-fsmall" x="56" y="352" style="fill: var(--ka-onfill)">发现：prompts/list</text>
<text class="ka-fsmall" x="56" y="382" style="fill: var(--ka-onfill)">调用：prompts/get 带参数</text>
<text class="ka-fsmall" x="56" y="412" style="fill: var(--ka-onfill)">返回：拼好的消息序列</text>
<text class="ka-fsmall" x="56" y="442" style="fill: var(--ka-onfill)">例子：斜杠命令、菜单选项</text>
<rect class="ka-fblock" x="315" y="258" width="270" height="250" rx="8"/>
<rect x="316" y="266" width="4" height="44" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftitle" x="331" y="288">资源 Resources</text>
<text class="ka-fsmall" x="331" y="322" style="fill: var(--ka-onfill)">触发：应用按上下文挑</text>
<text class="ka-fsmall" x="331" y="352" style="fill: var(--ka-onfill)">发现：resources/list</text>
<text class="ka-fsmall" x="331" y="382" style="fill: var(--ka-onfill)">调用：resources/read</text>
<text class="ka-fsmall" x="331" y="412" style="fill: var(--ka-onfill)">返回：文件、记录、页面</text>
<text class="ka-fsmall" x="331" y="442" style="fill: var(--ka-onfill)">例子：文件内容、git 历史</text>
<rect class="ka-fblock" x="590" y="258" width="270" height="250" rx="8"/>
<rect x="591" y="266" width="4" height="44" rx="2" fill="var(--ka-green)"/>
<text class="ka-ftitle" x="606" y="288">工具 Tools</text>
<text class="ka-fsmall" x="606" y="322" style="fill: var(--ka-onfill)">触发：模型看描述自选</text>
<text class="ka-fsmall" x="606" y="352" style="fill: var(--ka-onfill)">发现：tools/list 带 schema</text>
<text class="ka-fsmall" x="606" y="382" style="fill: var(--ka-onfill)">调用：tools/call 传参数</text>
<text class="ka-fsmall" x="606" y="412" style="fill: var(--ka-onfill)">返回：文本、图片、结构化</text>
<text class="ka-fsmall" x="606" y="442" style="fill: var(--ka-onfill)">例子：查库、调接口、写文件</text>
<text class="ka-fsmall" x="40" y="538" style="fill: var(--ka-onfill)">三样都能由同一台服务器提供，差别只在谁拍板：提示按人点、资源按应用挂、工具按模型调</text>
<text class="ka-fsmall" x="40" y="566" style="fill: var(--ka-onfill)">工具清单可按请求授权范围变化，但同一连接内不能忽有忽无；描述与注解默认按不可信处理</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="610" width="860" height="268" rx="12"/>
<text class="ka-fnum" x="40" y="640" style="fill: var(--ka-amber)">03 客户端也能反向给：采样、根目录、信息征询</text>
<rect class="ka-fblock" x="40" y="654" width="270" height="152" rx="8"/>
<rect x="41" y="662" width="4" height="60" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="56" y="686">采样 Sampling</text>
<text class="ka-fsmall" x="56" y="714" style="fill: var(--ka-onfill)">服务器借宿主模型跑一轮</text>
<text class="ka-fsmall" x="56" y="740" style="fill: var(--ka-onfill)">sampling/createMessage</text>
<text class="ka-fsmall" x="56" y="766" style="fill: var(--ka-onfill)">用途：不持模型也能推理</text>
<text class="ka-fsmall" x="56" y="790" style="fill: var(--ka-onfill)">边界：模型与密钥留在宿主</text>
<rect class="ka-fblock" x="315" y="654" width="270" height="152" rx="8"/>
<rect x="316" y="662" width="4" height="60" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="331" y="686">根目录 Roots</text>
<text class="ka-fsmall" x="331" y="714" style="fill: var(--ka-onfill)">宿主告诉服务器能碰哪些目录</text>
<text class="ka-fsmall" x="331" y="740" style="fill: var(--ka-onfill)">roots/list</text>
<text class="ka-fsmall" x="331" y="766" style="fill: var(--ka-onfill)">用途：把文件边界交给服务器</text>
<text class="ka-fsmall" x="331" y="790" style="fill: var(--ka-onfill)">边界：目录一变就重新通知</text>
<rect class="ka-fblock" x="590" y="654" width="270" height="152" rx="8"/>
<rect x="591" y="662" width="4" height="60" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftext" x="606" y="686">信息征询 Elicitation</text>
<text class="ka-fsmall" x="606" y="714" style="fill: var(--ka-onfill)">服务器请宿主向用户要信息</text>
<text class="ka-fsmall" x="606" y="740" style="fill: var(--ka-onfill)">elicitation/create</text>
<text class="ka-fsmall" x="606" y="766" style="fill: var(--ka-onfill)">用途：缺参数时问人，不瞎猜</text>
<text class="ka-fsmall" x="606" y="790" style="fill: var(--ka-onfill)">边界：用户可拒绝或跳过</text>
<text class="ka-fsmall" x="40" y="834" style="fill: var(--ka-onfill)">反向三样同样要先声明可用；宿主可以不提供，也可以拒绝——借力不等于交出控制权</text>
<text class="ka-fsmall" x="40" y="860" style="fill: var(--ka-onfill)">服务器因此不必自带模型和界面；但反向请求的发起权在服务器、同意权仍在宿主</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="898" width="860" height="148" rx="12"/>
<text class="ka-fnum" x="40" y="928" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="962" style="fill: var(--ka-onfill)">「工具=普通 API」→ 模型自选自调，人可拒绝</text>
<text class="ka-fsmall" x="460" y="962" style="fill: var(--ka-onfill)">「资源=喂给模型」→ 先经应用，应用决定挂不挂</text>
<text class="ka-fsmall" x="56" y="1000" style="fill: var(--ka-onfill)">「提示=系统提示词」→ 是用户挑的模板，模型不选</text>
<text class="ka-fsmall" x="460" y="1000" style="fill: var(--ka-onfill)">「服务器只给能力」→ 客户端也反向借力</text>
<text class="ka-fsay" x="40" y="1104" style="fill: var(--ka-muted)">工具归模型选，资源归应用配，提示归用户点</text>
    </svg>
    <div class="ka-fcap">图注：01 是三原语按控制权的分工，02 是每张原语卡要问的五行，03 是客户端反向提供的采样、根目录与信息征询，04 是四种常见说法；整幅讲的是同一台服务器上的三样能力，分界在谁拍板用、谁去发现、怎么调用。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>三原语按控制权分工：用户点提示、应用配资源、模型调工具</h2>
  <p class="ka-art-note">三原语常被背成三个并列名词，分界其实在控制权：提示由用户主动挑，资源由应用按上下文挂，工具由模型自己发现并调用。同一台服务器可以三样都提供，判断该用哪样，先问一句「谁拍板才被用」。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>每张原语卡要问五行：谁触发、怎么发现、怎么调用、返回什么</h2>
  <p class="ka-art-note">三样各有自己的方法：提示 prompts/get、资源 resources/read、工具 tools/call，工具定义还带输入输出 schema。清单可按请求授权变化，同连接内不得忽有忽无；描述与注解默认不可信。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>反向三原语：服务器也能借宿主的模型、边界与用户</h2>
  <p class="ka-art-note">反向三样补的是服务器的短板：采样让服务器借宿主模型推理，不必自己持有模型密钥；根目录把可操作的目录边界告诉服务器；信息征询让服务器缺参数时请用户补。它们同样要先声明，宿主可以不提供、用户也可以拒绝。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都把原语当成普通功能接口</h2>
  <p class="ka-art-note">四组误读都出在把原语当普通功能接口：工具不是普通 API，模型自选自调，人仍可拒绝；资源不直接塞给模型，先过应用；提示不是系统提示词，由用户触发；服务器也不只是输出能力，客户端同样能反向借力。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://modelcontextprotocol.io/specification/2026-07-28/server/index" target="_blank" rel="noopener">MCP · Server Overview（2026-07-28）</a>——提示/资源/工具三原语与用户/应用/模型控制层级；<a href="https://modelcontextprotocol.io/specification/2026-07-28/server/tools" target="_blank" rel="noopener">MCP · Server / Tools</a>——tools/list、tools/call、输入输出 schema 与不可信注解；<a href="https://modelcontextprotocol.io/specification/2026-07-28/server/resources" target="_blank" rel="noopener">MCP · Server / Resources</a>——resources/list、resources/read 与模板；<a href="https://modelcontextprotocol.io/specification/2026-07-28/server/prompts" target="_blank" rel="noopener">MCP · Server / Prompts</a>——prompts/list、prompts/get；<a href="https://modelcontextprotocol.io/specification/2025-11-25/client/sampling" target="_blank" rel="noopener">MCP · Client / Sampling</a>、<a href="https://modelcontextprotocol.io/specification/2025-11-25/client/roots" target="_blank" rel="noopener">Roots</a>、<a href="https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation" target="_blank" rel="noopener">Elicitation</a>——客户端反向三能力。均于 2026-12-27 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/mcp/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">MCP</div></a>
    <a class="next" href="learn/d5/permission-audit/authorize-gate-evidence/" data-no-popover="true"><div class="kn">延伸 →</div><div class="kt">授权、闸门、证据：把 agent 的动作分成三段时间</div></a>
  </nav>
</div>
