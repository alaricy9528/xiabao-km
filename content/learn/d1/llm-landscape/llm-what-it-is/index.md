---
title: 大模型在应用里占哪一格
publish: true
description: 大模型是什么：一组预训练参数把「读文本、续写」变成通用接口，在架构里占模型层一格。拿到能力有三条路线——托管 API、开源权重自部署、端侧小模型；可靠性靠外围工程补，模型本身不负责。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>大模型全景</span> / 知识文章</div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-01 · 大模型全景</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-11-30</span>
    </div>
    <h1>大模型在应用里占哪一格</h1>
    <p class="ka-art-lede">不为每种任务写专门程序——一组预训练参数把「读文本、续写」变成通用接口。模型只占一格：管读懂与生成，可靠性与行动能力都靠外围工程。</p>
  </div>
  <h2 class="ka-art-h2">01 它解决的根本问题：一网通用</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 1 · 模型层与它的上下两层</div>
    <svg class="fig-w" viewBox="0 0 640 368" role="img" aria-label="架构定位：从底座（算力、数据、预训练）到模型层（大模型，读提示出文本）、外围工程层（提示、检索、工具、校验）再到应用层，模型只占其中一格，可靠性与行动能力在外围工程层补">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">先定位：模型占哪一格</text>
      <rect class="ka-fblock" x="16" y="40" width="608" height="52" rx="9"/>
      <text class="ka-ftitle" x="36" y="72">应用层</text>
      <text class="ka-ftext" x="452" y="72">用户看到的成品在这层拼装</text>
      <rect class="ka-fblock" x="16" y="104" width="608" height="60" rx="9"/>
      <text class="ka-ftitle" x="36" y="140" style="fill: var(--ka-amber)">外围工程层</text>
      <text class="ka-ftext" x="176" y="140">提示 · 检索 · 工具 · 校验</text>
      <rect class="ka-fblock" x="16" y="176" width="608" height="64" rx="9"/>
      <text class="ka-ftitle" x="36" y="214" style="fill: var(--ka-cyan)">模型层（大模型）</text>
      <text class="ka-ftext" x="240" y="214">读提示、出文本——一格通用能力</text>
      <rect class="ka-fblock" x="16" y="252" width="608" height="56" rx="9"/>
      <text class="ka-ftitle" x="36" y="286">底座</text>
      <text class="ka-ftext" x="140" y="286">算力 + 数据 + 预训练</text>
      <rect class="ka-fblock" x="16" y="320" width="608" height="40" rx="10"/>
      <text class="ka-fsay" x="36" y="346">模型只占一格：管读懂与生成，不管可靠与行动</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 626" role="img" aria-label="架构定位：从底座（算力、数据、预训练）到模型层（大模型，读提示出文本）、外围工程层（提示、检索、工具、校验）再到应用层，模型只占其中一格，可靠性与行动能力在外围工程层补">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">先定位：模型占哪一格</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">01 应用层</text>
      <text class="ka-ftitle" x="32" y="104">用户看到的成品</text>
      <text class="ka-ftext" x="32" y="130">在这层拼装交付</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-amber)">02 外围工程层</text>
      <text class="ka-ftitle" x="32" y="232">提示 · 检索 · 工具 · 校验</text>
      <text class="ka-ftext" x="32" y="258">可靠性与行动能力在这层补</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="324" style="fill: var(--ka-cyan)">03 模型层</text>
      <text class="ka-ftitle" x="32" y="360">读提示、出文本</text>
      <text class="ka-ftext" x="32" y="386">大模型占的一格</text>
      <path d="M169 410l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="424" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="452">04 底座</text>
      <text class="ka-ftitle" x="32" y="488">算力 + 数据 + 预训练</text>
      <text class="ka-ftext" x="32" y="514">模型从这里长出来</text>
      <rect class="ka-fblock" x="14" y="552" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="580">模型只占一格</text>
      <text class="ka-ftext" x="32" y="602">管读懂与生成</text>
    </svg>
    <div class="ka-fcap">图注：应用层、外围工程层、模型层、底座依次从交付侧落到地基侧；模型管读懂与生成，越往外可靠性与行动能力越齐全。</div>
  </div>
  <div class="ka-art-note">
    <p>大模型解决的根本问题是「每类任务各写一套程序」：一组在海量文本上预训练的参数，把「读懂文本、续写文本」变成通用接口，语言规律、知识与推理套路压在同一组参数里。它在架构里占「模型层」这一格——底下是算力与数据，上面靠外围工程补可靠性与行动能力。</p>
  </div>
  <h2 class="ka-art-h2">02 核心机制：预测下一个 token</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 2 · 训练时学什么，使用时做什么</div>
    <svg class="fig-w" viewBox="0 0 640 328" role="img" aria-label="核心机制：训练时在海量文本上学预测下一个 token，把语言规律、知识与推理套路压进同一组参数；使用时输入提示、逐 token 续写，输出拼回输入循环到停；续写是概率性的">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">核心机制一句话</text>
      <rect class="ka-fblock" x="16" y="40" width="608" height="100" rx="10"/>
      <text class="ka-fnum" x="36" y="68" style="fill: var(--ka-cyan)">训练时</text>
      <text class="ka-ftitle" x="36" y="100">海量文本上学「预测下一个 token」</text>
      <text class="ka-ftext" x="36" y="128">规律、知识、推理套路压进同一组参数</text>
      <rect class="ka-fblock" x="16" y="156" width="608" height="100" rx="10"/>
      <text class="ka-fnum" x="36" y="184" style="fill: var(--ka-amber)">使用时</text>
      <text class="ka-ftitle" x="36" y="216">输入提示，一个 token 一个 token 往后续写</text>
      <text class="ka-ftext" x="36" y="244">写出来的又拼回输入，循环到停下</text>
      <rect class="ka-fblock" x="16" y="272" width="608" height="40" rx="10"/>
      <text class="ka-fsay" x="36" y="298">训练一次，处处续写；续写是概率性的，会出错</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 626" role="img" aria-label="核心机制：训练时在海量文本上学预测下一个 token，使用时逐 token 接龙、输出拼回输入；续写是概率性的，同一提示两次答案可以不同">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">核心机制一句话</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">01 训练时</text>
      <text class="ka-ftitle" x="32" y="104">学预测下一个 token</text>
      <text class="ka-ftext" x="32" y="130">规律、知识进同一组参数</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-amber)">02 使用时</text>
      <text class="ka-ftitle" x="32" y="232">逐 token 接龙</text>
      <text class="ka-ftext" x="32" y="258">输出拼回输入，循环到停</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="324">03 概率性</text>
      <text class="ka-ftitle" x="32" y="360">续写会出错</text>
      <text class="ka-ftext" x="32" y="386">同一提示两次答案可不同</text>
      <path d="M169 410l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="424" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="452">04 结论</text>
      <text class="ka-ftitle" x="32" y="488">训练一次，处处续写</text>
      <text class="ka-ftext" x="32" y="514">通用接口由此而来</text>
      <rect class="ka-fblock" x="14" y="552" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="580">能力在参数里</text>
      <text class="ka-ftext" x="32" y="602">不在运行时临时学</text>
    </svg>
    <div class="ka-fcap">图注：训练时学「预测下一个 token」，使用时逐 token 接龙；同一提示越往后越可能给出不同答案，概率性是一切边界问题的根源。</div>
  </div>
  <div class="ka-art-note">
    <p>核心机制一句话：训练时在海量文本上学「预测下一个 token」，使用时输入提示、逐 token 续写，写出来的内容又拼回输入循环到停。续写是概率性的——同一个提示两次可以给出不同答案，这是后面所有边界问题的根源。</p>
  </div>
  <h2 class="ka-art-h2">03 拿到能力的三条路线</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 3 · 三条路线对照与可叠加的定制</div>
    <svg class="fig-w" viewBox="0 0 640 380" role="img" aria-label="三条获取模型能力的路线对照：托管 API（分钟级上手、数据出域、服务商运维）、开源权重自部署（周级起步、数据在自己机房、自己养工程）、端侧小模型（随设备分发、离线低延迟、上限有限）；微调定制可叠加在任一路线上">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">拿到能力的三条路线</text>
      <rect class="ka-fblock" x="16" y="40" width="192" height="200" rx="9"/>
      <text class="ka-ftitle" x="32" y="72" style="fill: var(--ka-cyan)">托管 API</text>
      <text class="ka-ftext" x="32" y="100">上手：分钟级</text>
      <text class="ka-ftext" x="32" y="124">数据：出域，在服务商</text>
      <text class="ka-ftext" x="32" y="148">运维：服务商全管</text>
      <text class="ka-fsmall" x="32" y="176">取舍：快，数据要出去</text>
      <rect class="ka-fblock" x="224" y="40" width="192" height="200" rx="9"/>
      <text class="ka-ftitle" x="240" y="72" style="fill: var(--ka-amber)">开源自部署</text>
      <text class="ka-ftext" x="240" y="100">上手：周级起步</text>
      <text class="ka-ftext" x="240" y="124">数据：在自己机房</text>
      <text class="ka-ftext" x="240" y="148">运维：自己养工程</text>
      <text class="ka-fsmall" x="240" y="176">取舍：可控，成本自担</text>
      <rect class="ka-fblock" x="432" y="40" width="192" height="200" rx="9"/>
      <text class="ka-ftitle" x="448" y="72" style="fill: var(--ka-green)">端侧小模型</text>
      <text class="ka-ftext" x="448" y="100">上手：看机型支持</text>
      <text class="ka-ftext" x="448" y="124">数据：不出设备</text>
      <text class="ka-ftext" x="448" y="148">运维：随设备分发</text>
      <text class="ka-fsmall" x="448" y="176">取舍：离线低延迟，上限低</text>
      <rect class="ka-fblock" x="16" y="256" width="608" height="60" rx="10"/>
      <text class="ka-ftext" x="36" y="286">微调定制可叠加在任一路线上——按自己的数据把通用能力掰向任务</text>
      <text class="ka-fsmall" x="36" y="306">叠不叠加，路线本身的数据与运维取舍不变</text>
      <rect class="ka-fblock" x="16" y="328" width="608" height="40" rx="10"/>
      <text class="ka-fsay" x="36" y="354">先按数据敏感度与运维成本选路线，再谈模型能力</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 754" role="img" aria-label="三条获取模型能力的路线对照：托管 API（分钟级、数据出域）、开源权重自部署（数据在自己机房、自己养工程）、端侧小模型（数据不出设备、上限有限）；微调定制可叠加在任一路线上；先按数据敏感度与成本选路线">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">拿到能力的三条路线</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">01 托管 API</text>
      <text class="ka-ftitle" x="32" y="104">最快拿到能力</text>
      <text class="ka-ftext" x="32" y="130">数据出域，分钟级上手</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-amber)">02 开源自部署</text>
      <text class="ka-ftitle" x="32" y="232">权重搬进自己机房</text>
      <text class="ka-ftext" x="32" y="258">数据在手，自己养工程</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="324" style="fill: var(--ka-green)">03 端侧小模型</text>
      <text class="ka-ftitle" x="32" y="360">能力装进设备</text>
      <text class="ka-ftext" x="32" y="386">离线低延迟，上限有限</text>
      <path d="M169 410l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="424" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="452">04 叠加定制</text>
      <text class="ka-ftitle" x="32" y="488">微调可叠加任一路线</text>
      <text class="ka-ftext" x="32" y="514">按自己的数据掰向任务</text>
      <path d="M169 538l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="552" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="580">05 结论</text>
      <text class="ka-ftitle" x="32" y="616">先选路线再谈能力</text>
      <text class="ka-ftext" x="32" y="642">数据敏感度当尺子</text>
      <rect class="ka-fblock" x="14" y="680" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="708">路线定了再挑模型</text>
      <text class="ka-ftext" x="32" y="730">顺序反了账算不清</text>
    </svg>
    <div class="ka-fcap">图注：托管 API、开源自部署、端侧小模型依次排列，微调定制是三者之上的叠加项；数据敏感度与运维成本是选路线的尺子，越往后越可控。</div>
  </div>
  <div class="ka-art-note">
    <p>拿到能力有三条路线：托管 API 上手最快，但数据要出域；开源权重自部署把模型搬进自己机房，可控但要自己养工程；端侧小模型能力装进设备，离线低延迟但上限有限。微调定制是叠加项，可落在任一条路线上。选型先看数据敏感度与运维成本，再谈参数大小。</p>
  </div>
  <h2 class="ka-art-h2">04 边界与最常见误读</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 4 · 三组误读与实际</div>
    <svg class="fig-w" viewBox="0 0 640 352" role="img" aria-label="三组常见误读与实际对照：接上模型不等于产品（输出概率性，可靠性靠外围工程补）、参数大不等于适合你的任务（任务与数据一起看）、上下文窗口不等于记忆（跨会话要另外建）；结论：模型是底座之一，不是成品">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">边界与最常见误读</text>
      <rect class="ka-fblock" x="16" y="40" width="300" height="32" rx="8"/>
      <text class="ka-ftext" x="36" y="62" style="fill: var(--ka-amber)">常见误读</text>
      <rect class="ka-fblock" x="352" y="40" width="272" height="32" rx="8"/>
      <text class="ka-ftext" x="372" y="62" style="fill: var(--ka-cyan)">实际</text>
      <rect class="ka-fblock" x="16" y="84" width="300" height="60" rx="8"/>
      <text class="ka-ftext" x="36" y="120">「接上模型就是产品」</text>
      <rect class="ka-fblock" x="352" y="84" width="272" height="60" rx="8"/>
      <text class="ka-ftext" x="372" y="112">输出概率性</text>
      <text class="ka-ftext" x="372" y="134">可靠性靠外围工程补</text>
      <rect class="ka-fblock" x="16" y="156" width="300" height="60" rx="8"/>
      <text class="ka-ftext" x="36" y="192">「参数越大越适合我的任务」</text>
      <rect class="ka-fblock" x="352" y="156" width="272" height="60" rx="8"/>
      <text class="ka-ftext" x="372" y="184">合适要看任务与数据</text>
      <text class="ka-ftext" x="372" y="206">成本与延迟也要算</text>
      <rect class="ka-fblock" x="16" y="228" width="300" height="60" rx="8"/>
      <text class="ka-ftext" x="36" y="264">「上下文窗口就是记忆」</text>
      <rect class="ka-fblock" x="352" y="228" width="272" height="60" rx="8"/>
      <text class="ka-ftext" x="372" y="256">窗口只管本次对话</text>
      <text class="ka-ftext" x="372" y="278">跨会话要另外建</text>
      <rect class="ka-fblock" x="16" y="300" width="608" height="40" rx="10"/>
      <text class="ka-fsay" x="36" y="326">模型是底座之一，不是成品</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 626" role="img" aria-label="三组常见误读与实际对照：接上模型不等于产品、参数大不等于适合你的任务、上下文窗口不等于记忆；结论：模型是底座之一，不是成品">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">边界与最常见误读</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-rose)">01 误读 · 产品</text>
      <text class="ka-ftitle" x="32" y="104">接上模型不等于产品</text>
      <text class="ka-ftext" x="32" y="130">可靠性靠外围工程补</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-rose)">02 误读 · 大小</text>
      <text class="ka-ftitle" x="32" y="232">参数大不等于合适</text>
      <text class="ka-ftext" x="32" y="258">任务、数据、成本一起看</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="324" style="fill: var(--ka-rose)">03 误读 · 记忆</text>
      <text class="ka-ftitle" x="32" y="360">窗口不等于记忆</text>
      <text class="ka-ftext" x="32" y="386">跨会话要另外建</text>
      <path d="M169 410l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="424" width="332" height="112" rx="9"/>
      <text class="ka-fnum" x="32" y="452">04 结论</text>
      <text class="ka-ftitle" x="32" y="488">模型是底座之一</text>
      <text class="ka-ftext" x="32" y="514">不是成品，也不是全部</text>
      <rect class="ka-fblock" x="14" y="552" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="580">先分清「不是什么」</text>
      <text class="ka-ftext" x="32" y="602">再把模型放进架构</text>
    </svg>
    <div class="ka-fcap">图注：误读与实际对照着看，三组依次是产品、选型、记忆；模型是底座之一，越往后越要把期望放回外围工程。</div>
  </div>
  <div class="ka-art-note">
    <p>三个最常见误读：接上模型不等于产品——输出概率性，可靠性要靠提示、检索、工具与校验补；参数大不等于更适合你的任务——合适要看任务、数据与成本一起算；上下文窗口不等于记忆——窗口只管本次对话，跨会话记住要另外建。</p>
    <p>决策前自问三句：这是模型层的事，还是外围工程的事？选哪条路线拿能力？哪些误读正在影响眼下的设计？三句过完再谈集成。</p>
  </div>
  <div class="ka-art-src">
    <p>来源：托管 API——<a href="https://platform.openai.com/docs" target="_blank" rel="noopener">OpenAI · 开发者文档</a>、<a href="https://docs.anthropic.com" target="_blank" rel="noopener">Anthropic · 文档</a>；开源权重——<a href="https://huggingface.co/models" target="_blank" rel="noopener">Hugging Face · Models</a>；端侧运行时——<a href="https://ollama.com" target="_blank" rel="noopener">Ollama · 官网</a>。均于 2026-11-30 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d1/llm-landscape/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">大模型全景</div></a>
    <a class="next" href="learn/d1/llm-landscape/llm-api-route/" data-no-popover="true"><div class="kn">姐妹篇 →</div><div class="kt">托管 API：买的是运维，付的是计价器</div></a>
  </nav>
</div>
