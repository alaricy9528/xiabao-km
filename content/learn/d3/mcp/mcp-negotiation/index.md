---
title: MCP 能力协商：从一次握手到每个请求自带声明
publish: true
description: 协商谈的是版本、能力与扩展三样，产出的是本次会话的许可清单而非功能清单。谈不拢只有回退、重试、断开三条路；2026-07-28 修订把「连接时谈一次」换成了「每个请求自带声明」。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>MCP</span> / 知识文章</div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-green)">D3-05 · MCP</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-01</span>
    </div>
    <h1>MCP 能力协商：从一次握手到每个请求自带声明</h1>
    <p class="ka-art-lede">协商不是互相打听会什么，是定下这次只许用哪些。版本、能力、扩展逐项声明，谈不拢只有回退、重试、断开三条路；而协商发生的时机，两版修订给的是两个答案。</p>
  </div>
  <h2 class="ka-art-h2">01 谈的是哪三样</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 1 · 三样声明，一张许可清单</div>
    <svg class="fig-w" viewBox="0 0 640 316" role="img" aria-label="协商谈三样东西：协议版本、能力与扩展，双方各自列支持项逐项接受或拒绝，产出是本次会话的许可清单而不是双方功能清单">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">协商谈三样</text>
      <rect class="ka-fblock" x="16" y="44" width="196" height="148" rx="9"/>
      <text class="ka-ftitle" x="32" y="76">协议版本</text>
      <text class="ka-ftext" x="32" y="106">客户端先报一个</text>
      <text class="ka-ftext" x="32" y="130">它支持的版本</text>
      <text class="ka-fsmall" x="32" y="160">服务器支持就原样回</text>
      <rect class="ka-fblock" x="222" y="44" width="196" height="148" rx="9"/>
      <text class="ka-ftitle" x="238" y="76">能力</text>
      <text class="ka-ftext" x="238" y="106">各自列出支持项</text>
      <text class="ka-ftext" x="238" y="130">逐项接受或拒绝</text>
      <text class="ka-fsmall" x="238" y="160">没列出的不算数</text>
      <rect class="ka-fblock" x="428" y="44" width="196" height="148" rx="9"/>
      <text class="ka-ftitle" x="444" y="76">扩展</text>
      <text class="ka-ftext" x="444" y="106">带前缀的标识符</text>
      <text class="ka-ftext" x="444" y="130">各自声明支持</text>
      <text class="ka-fsmall" x="444" y="160">设置项随声明走</text>
      <rect class="ka-fblock" x="16" y="212" width="608" height="44" rx="10"/>
      <text class="ka-ftext" x="36" y="240">三样谈完，这次能用什么就定了——不是双方各会什么</text>
      <rect class="ka-fblock" x="16" y="268" width="608" height="36" rx="10"/>
      <text class="ka-fsay" x="36" y="292">协商产出的是许可清单</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 626" role="img" aria-label="协商谈三样东西：协议版本、能力与扩展，双方各自列支持项逐项接受或拒绝，产出是本次会话的许可清单而不是双方功能清单">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">协商谈三样</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">版本</text>
      <text class="ka-ftitle" x="32" y="104">先报一个我支持的</text>
      <text class="ka-ftext" x="32" y="130">服务器原样回或换一个</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-cyan)">能力</text>
      <text class="ka-ftitle" x="32" y="232">各自列出支持项</text>
      <text class="ka-ftext" x="32" y="258">逐项接受或拒绝</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="324" style="fill: var(--ka-cyan)">扩展</text>
      <text class="ka-ftitle" x="32" y="360">带前缀的标识符</text>
      <text class="ka-ftext" x="32" y="386">没声明的不算数</text>
      <path d="M169 410l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="424" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="452" style="fill: var(--ka-green)">产出</text>
      <text class="ka-ftitle" x="32" y="488">一张许可清单</text>
      <text class="ka-ftext" x="32" y="514">这次只许用清单里的</text>
      <rect class="ka-fblock" x="14" y="552" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="580">不是问双方会什么</text>
      <text class="ka-ftext" x="32" y="602">是定下这次能用什么</text>
    </svg>
    <div class="ka-fcap">图注：版本、能力、扩展依次声明，谈完得到一张许可清单——越往后越具体，但它约束的是本次会话，不是双方的全部本事。</div>
  </div>
  <div class="ka-art-note">
    <p>协商谈三样：协议版本、能力、扩展。双方各自把支持项摆出来，对方逐项接受或拒绝。它产出的不是「双方各会什么」的功能表，而是「本次会话里哪些能力合法存在」——规范的原话是协商成功后双方必须遵守协商版本、只能使用协商成功的能力。</p>
  </div>
  <h2 class="ka-art-h2">02 版本谈不拢：三条路</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 2 · 版本对不上时的三条路</div>
    <svg class="fig-w" viewBox="0 0 640 348" role="img" aria-label="版本谈不拢的三条路：服务器回退到它支持的最新版由客户端决定接不接受、服务器报错并列支持的版本由客户端挑一个重发、找不到共同版本就断开">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">版本谈不拢，只有三条路</text>
      <rect class="ka-fblock" x="16" y="46" width="150" height="180" rx="9"/>
      <text class="ka-ftitle" x="30" y="78">版本对不上</text>
      <text class="ka-ftext" x="30" y="108">客户端报的</text>
      <text class="ka-ftext" x="30" y="132">服务器不实现</text>
      <text class="ka-fsmall" x="30" y="166">谈不成就得有个结果</text>
      <path d="M168 96h30" stroke="var(--ka-cyan)" stroke-width="2" opacity="0.6"/>
      <path d="M198 91l8 5-8 5z" fill="var(--ka-cyan)" opacity="0.6"/>
      <path d="M168 156h30" stroke="var(--ka-cyan)" stroke-width="2" opacity="0.6"/>
      <path d="M198 151l8 5-8 5z" fill="var(--ka-cyan)" opacity="0.6"/>
      <path d="M168 216h30" stroke="var(--ka-cyan)" stroke-width="2" opacity="0.6"/>
      <path d="M198 211l8 5-8 5z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="210" y="70" width="414" height="52" rx="9"/>
      <text class="ka-ftitle" x="226" y="94">回退：服务器回它支持的最新版</text>
      <text class="ka-ftext" x="226" y="113">客户端接受则继续，不接受就断开</text>
      <rect class="ka-fblock" x="210" y="130" width="414" height="52" rx="9"/>
      <text class="ka-ftitle" x="226" y="154">重试：报错并列 supported</text>
      <text class="ka-ftext" x="226" y="173">客户端挑一个共同版本重发</text>
      <rect class="ka-fblock" x="210" y="190" width="414" height="52" rx="9"/>
      <text class="ka-ftitle" x="226" y="214">断开：没有共同版本</text>
      <text class="ka-ftext" x="226" y="233">把不兼容如实交给使用者</text>
      <rect class="ka-fblock" x="16" y="254" width="608" height="40" rx="10"/>
      <text class="ka-ftext" x="36" y="280">旧机制靠回退，新机制靠报错——两条都要求对端显式接受或拒绝</text>
      <rect class="ka-fblock" x="16" y="304" width="608" height="36" rx="10"/>
      <text class="ka-fsay" x="36" y="328">不许猜，也不许假装谈成了</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 626" role="img" aria-label="版本谈不拢的三条路：服务器回退到它支持的最新版由客户端决定接不接受、服务器报错并列支持的版本由客户端挑一个重发、找不到共同版本就断开">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">版本谈不拢</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-rose)">起点</text>
      <text class="ka-ftitle" x="32" y="104">版本对不上</text>
      <text class="ka-ftext" x="32" y="130">客户端报的，服务器不实现</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-cyan)">路一 · 旧机制</text>
      <text class="ka-ftitle" x="32" y="232">回退到支持的最新版</text>
      <text class="ka-ftext" x="32" y="258">客户端接受则继续，不接受断开</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="324" style="fill: var(--ka-cyan)">路二 · 新机制</text>
      <text class="ka-ftitle" x="32" y="360">报错并列 supported</text>
      <text class="ka-ftext" x="32" y="386">客户端挑共同版本重发</text>
      <path d="M169 410l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="424" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="452" style="fill: var(--ka-rose)">路三</text>
      <text class="ka-ftitle" x="32" y="488">断开</text>
      <text class="ka-ftext" x="32" y="514">没有共同版本就如实说不兼容</text>
      <rect class="ka-fblock" x="14" y="552" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="580">三条路都要显式接受或拒绝</text>
      <text class="ka-ftext" x="32" y="602">没有「先猜着用」这一档</text>
    </svg>
    <div class="ka-fcap">图注：版本对不上之后依次是回退、报错重试、断开三种结局；越往后越干脆，但都不允许一方自作主张地继续。</div>
  </div>
  <div class="ka-art-note">
    <p>握手版的规则是回落：服务器不支持客户端报的版本，就必须回一个它自己支持的最新版本；客户端不支持这个回包，就应当断开。无握手版换成报错：服务器返回一个「版本不支持」的错误并列出它支持的版本，客户端从里面挑一个双方都有的重发，挑不出来就把错误交给使用者。</p>
    <p>三条路的共同点是没有「先猜着用」这一档——协商里不存在模糊的中间态。</p>
  </div>
  <h2 class="ka-art-h2">03 没声明的，等于不存在</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 3 · 能力按清单放行，扩展必须退让</div>
    <svg class="fig-w" viewBox="0 0 640 340" role="img" aria-label="能力与扩展的谈法：服务器只声明工具时客户端就不能调提示，属于不可用而不是报错；扩展一方支持一方不支持时支持方必须退回核心行为或拒绝">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">没声明的，等于不存在</text>
      <rect class="ka-fblock" x="16" y="44" width="300" height="180" rx="10"/>
      <text class="ka-ftitle" x="36" y="76" style="fill: var(--ka-cyan)">能力：按清单放行</text>
      <text class="ka-ftext" x="36" y="108">服务器只声明了工具</text>
      <text class="ka-ftext" x="36" y="132">客户端就不得调提示</text>
      <text class="ka-ftext" x="36" y="158">这是不可用，不是报错</text>
      <text class="ka-fsmall" x="36" y="190">谈成之后只许用谈成的那部分</text>
      <rect class="ka-fblock" x="352" y="44" width="272" height="180" rx="10"/>
      <text class="ka-ftitle" x="372" y="76" style="fill: var(--ka-amber)">扩展：一方有、一方没有</text>
      <text class="ka-ftext" x="372" y="108">支持方退回核心行为</text>
      <text class="ka-ftext" x="372" y="132">或者拒绝并报错</text>
      <text class="ka-fsmall" x="372" y="164">标识符带强制前缀</text>
      <text class="ka-fsmall" x="372" y="190">io.modelcontextprotocol/tasks</text>
      <rect class="ka-fblock" x="16" y="240" width="608" height="40" rx="10"/>
      <text class="ka-ftext" x="36" y="266">降级是义务：规范写的是必须或应当，不是各家自觉</text>
      <rect class="ka-fblock" x="16" y="292" width="608" height="36" rx="10"/>
      <text class="ka-fsay" x="36" y="316">谈成的是清单，没谈成的是禁区</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 498" role="img" aria-label="能力与扩展的谈法：服务器只声明工具时客户端就不能调提示，属于不可用而不是报错；扩展一方支持一方不支持时支持方必须退回核心行为或拒绝">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">没声明的，等于不存在</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">能力</text>
      <text class="ka-ftitle" x="32" y="104">按清单放行</text>
      <text class="ka-ftext" x="32" y="130">没声明就不得调用</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-amber)">扩展</text>
      <text class="ka-ftitle" x="32" y="232">支持方必须退让</text>
      <text class="ka-ftext" x="32" y="258">退回核心行为或拒绝</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="324" style="fill: var(--ka-green)">为什么是义务</text>
      <text class="ka-ftitle" x="32" y="360">规范用的是必须</text>
      <text class="ka-ftext" x="32" y="386">不是各家自觉</text>
      <rect class="ka-fblock" x="14" y="424" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="452">谈成的是清单</text>
      <text class="ka-ftext" x="32" y="474">没谈成的是禁区</text>
    </svg>
    <div class="ka-fcap">图注：能力与扩展两栏对照着看；能力缺项表现为「这条路上没有这个动作」，扩展缺项则要求支持方主动退回或明拒。</div>
  </div>
  <div class="ka-art-note">
    <p>能力和扩展谈不拢更容易被忽略。服务器只在清单里声明了工具，客户端就不能调提示——这不是调用失败，而是那条路根本不存在。扩展（比如界面渲染、长任务这类附加能力）一方支持一方不支持时，支持方必须退回核心协议行为，或者明确拒绝并报错。</p>
    <p>容易被误读成「协商失败就整体不可用」。规范给的常态是降级：核心照跑，附加能力按谈成的范围裁剪。</p>
  </div>
  <h2 class="ka-art-h2">04 时机也换了：握手一次，还是每次自带</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 4 · 协商发生的时机，与两版之间的互通</div>
    <svg class="fig-w" viewBox="0 0 640 340" role="img" aria-label="两版修订的时机差别：握手版在连接建立时谈一次、会话级有状态，无握手版每个请求自带版本与能力、请求级无状态；互通只有双时代实现两头通，旧客户端遇现代服务器直接失败">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">时机换了</text>
      <rect class="ka-fblock" x="16" y="44" width="608" height="104" rx="10"/>
      <text class="ka-ftitle" x="36" y="74">握手版（2025-11-25）：连接时谈一次</text>
      <text class="ka-ftext" x="36" y="102">会话级、有状态：谈成的版本与能力在整条连接里沿用</text>
      <text class="ka-fsmall" x="36" y="128">谈崩只能断开重来，横向扩容要共享会话</text>
      <rect class="ka-fblock" x="16" y="160" width="608" height="104" rx="10"/>
      <text class="ka-ftitle" x="36" y="190">无握手版（2026-07-28）：每个请求自带</text>
      <text class="ka-ftext" x="36" y="218">请求级、无状态：版本与能力随请求走，服务器逐条接受或拒绝</text>
      <text class="ka-fsmall" x="36" y="244">可横向扩，代价是每条请求都要重报</text>
      <rect class="ka-fblock" x="16" y="272" width="296" height="56" rx="10"/>
      <text class="ka-ftitle" x="34" y="298">现代客户端遇旧服务器</text>
      <text class="ka-ftext" x="34" y="320">先探测，探测失败再回退握手</text>
      <rect class="ka-fblock" x="328" y="272" width="296" height="56" rx="10"/>
      <text class="ka-ftitle" x="346" y="298">旧客户端遇现代服务器</text>
      <text class="ka-ftext" x="346" y="320">直接失败，旧端没有向前兼容</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 626" role="img" aria-label="两版修订的时机差别：握手版在连接建立时谈一次、会话级有状态，无握手版每个请求自带版本与能力、请求级无状态；互通只有双时代实现两头通，旧客户端遇现代服务器直接失败">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">时机换了</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">握手版 2025-11-25</text>
      <text class="ka-ftitle" x="32" y="104">连接时谈一次</text>
      <text class="ka-ftext" x="32" y="130">会话级、有状态</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-amber)">无握手版 2026-07-28</text>
      <text class="ka-ftitle" x="32" y="232">每个请求自带</text>
      <text class="ka-ftext" x="32" y="258">请求级、无状态</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="324" style="fill: var(--ka-green)">代价换在哪</text>
      <text class="ka-ftitle" x="32" y="360">谈一次省在后续</text>
      <text class="ka-ftext" x="32" y="386">自带一次省在横向扩</text>
      <path d="M169 410l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="424" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="452" style="fill: var(--ka-rose)">互通</text>
      <text class="ka-ftitle" x="32" y="488">只有双时代两头通</text>
      <text class="ka-ftext" x="32" y="514">旧端遇新端没有向前兼容</text>
      <rect class="ka-fblock" x="14" y="552" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="580">选哪档看部署形态</text>
      <text class="ka-ftext" x="32" y="602">长连接走握手，短请求走自带</text>
    </svg>
    <div class="ka-fcap">图注：两档时机对照着看——握手版把成本集中在连接建立时，自带版把它摊到每个请求；越往后越适合无状态的部署形态，但互通要靠双时代实现兜住。</div>
  </div>
  <div class="ka-art-note">
    <p>还差一层容易被当成实现细节的差别：协商发生在什么时候。握手版在连接建立时谈一次，谈成的版本与能力整条连接沿用，谈崩只能断开重来；无握手版让每个请求自带版本与能力声明，服务器逐条接受或拒绝，代价是每条请求都要重报。</p>
    <p>两种修订之间不自动兼容。现代客户端遇到旧服务器要先探测再回退，旧客户端遇到现代服务器则直接失败——旧端没有向前兼容的机制。看一份 MCP 集成方案，先问它谈的是哪一版、失败时走的是回退还是重试，基本就能判断它到底能不能接上对面。</p>
  </div>
  <div class="ka-art-src">
    <p>来源：<a href="https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle" target="_blank" rel="noopener">MCP · Lifecycle（2025-11-25）</a>——initialize 三方字段、版本回落规则、能力协商与 operation 阶段的约束；<a href="https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning" target="_blank" rel="noopener">MCP · Versioning and Compatibility（2026-07-28）</a>——每请求声明、UnsupportedProtocolVersionError、server/discover、扩展协商与兼容性矩阵；<a href="https://modelcontextprotocol.io/extensions/overview" target="_blank" rel="noopener">MCP · Extensions overview</a>——扩展标识符前缀与降级口径。均于 2026-12-01 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/mcp/mcp-what-it-is/" data-no-popover="true"><div class="kn">← 上一篇</div><div class="kt">MCP 到底约定了什么</div></a>
    <a class="next" href="learn/d3/mcp/mcp-primitives/" data-no-popover="true"><div class="kn">下一篇 →</div><div class="kt">MCP 能力原语：工具归模型选，资源归应用给，提示归用户点</div></a>
  </nav>
</div>
