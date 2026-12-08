---
title: 知识加工链路：切成什么样，就只能答什么样的问题
publish: true
description: 一张图看懂知识加工链：切成块只能答措辞相近的问题，抽成记录才能答计数与多跳，整篇塞窗口能通篇总结但付不起目录的账。加工形态决定以后能被问什么，消费端谁发起取数也只是同一结论的另一面。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D2 知识工程</span> / <span>知识加工与消费链路</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-violet)">D2-04 · 知识加工与消费链路</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-08</span>
    </div>
    <h1>知识加工链路：切成什么样，就只能答什么样的问题</h1>
    <p class="ka-art-lede">加工不是把资料摆整齐，它是给下游定能力边界。同一份资料切块存进向量库，只能回答措辞对得上的问题；抽成带字段的记录，才能回答几件、哪些、先谁后谁。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 加工链路与三种形态<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 770" role="img" aria-label="知识加工链路总览：01 一条链的四格各有产物；02 同一批资料的三种形态各自答得了什么、答不了什么；03 消费端谁发起取数——应用先取还是模型自取；04 三组误读；底部结论是先定要答哪类问题，再定切成什么样">
<defs><marker id="kba-1208" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10Z" style="fill: var(--ka-cyan)"/></marker></defs>
<text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">形态 → 可答</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="148" rx="12"/>
<text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 一条链，四格各有产物</text>
<rect class="ka-fblock" x="38" y="88" width="182" height="72" rx="8"/>
<text class="ka-ftitle" x="54" y="116">采集清洗</text>
<text class="ka-fsmall" x="54" y="140" style="fill: var(--ka-muted)">产物：可读原文</text>
<path d="M221 124H249" marker-end="url(#kba-1208)" style="stroke: var(--ka-cyan); stroke-width: 1.5; fill: none"/>
<rect class="ka-fblock" x="250" y="88" width="182" height="72" rx="8"/>
<text class="ka-ftitle" x="266" y="116">切分</text>
<text class="ka-fsmall" x="266" y="140" style="fill: var(--ka-muted)">产物：原文块</text>
<path d="M433 124H461" marker-end="url(#kba-1208)" style="stroke: var(--ka-cyan); stroke-width: 1.5; fill: none"/>
<rect class="ka-fblock" x="462" y="88" width="182" height="72" rx="8"/>
<text class="ka-ftitle" x="478" y="116">结构化</text>
<text class="ka-fsmall" x="478" y="140" style="fill: var(--ka-muted)">产物：字段与实体</text>
<path d="M645 124H673" marker-end="url(#kba-1208)" style="stroke: var(--ka-cyan); stroke-width: 1.5; fill: none"/>
<rect class="ka-fblock" x="674" y="88" width="182" height="72" rx="8"/>
<text class="ka-ftitle" x="690" y="116">建索引</text>
<text class="ka-fsmall" x="690" y="140" style="fill: var(--ka-muted)">产物：向量·倒排·图</text>
<text class="ka-fsmall" x="40" y="176" style="fill: var(--ka-onfill)">依次四格：每格换一次形态，形态决定下游能问什么</text>
<rect class="ka-fblock ka-fz-green" x="20" y="208" width="860" height="208" rx="12"/>
<text class="ka-fnum" x="40" y="240" style="fill: var(--ka-green)">02 三种形态，各答得了什么</text>
<rect class="ka-fblock" x="40" y="252" width="270" height="152" rx="8"/><rect class="ka-fbar ka-fbar-green" x="41" y="264" width="4" height="128" rx="2"/>
<text class="ka-ftitle" x="58" y="278">切成块</text>
<text class="ka-fsmall" x="58" y="302" style="fill: var(--ka-muted)">按段落切开，嵌成向量</text>
<text class="ka-fsmall" x="58" y="322" style="fill: var(--ka-muted)">块与块之间不留关系</text>
<text class="ka-fsmall" x="58" y="348" style="fill: var(--ka-onfill)">答得了：措辞对得上的原文</text>
<text class="ka-fsmall" x="58" y="368" style="fill: var(--ka-onfill)">答得了：能指到页码的出处</text>
<text class="ka-fsmall" x="58" y="392" style="fill: var(--ka-onfill)">答不了：计数、多跳、精确条件</text>
<rect class="ka-fblock" x="320" y="252" width="270" height="152" rx="8"/><rect class="ka-fbar ka-fbar-green" x="321" y="264" width="4" height="128" rx="2"/>
<text class="ka-ftitle" x="338" y="278">抽成记录</text>
<text class="ka-fsmall" x="338" y="302" style="fill: var(--ka-muted)">抽实体与字段，建表或图</text>
<text class="ka-fsmall" x="338" y="322" style="fill: var(--ka-muted)">关系写成边的类型</text>
<text class="ka-fsmall" x="338" y="348" style="fill: var(--ka-onfill)">答得了：按条件筛、求和计数</text>
<text class="ka-fsmall" x="338" y="368" style="fill: var(--ka-onfill)">答得了：实体之间谁连谁</text>
<text class="ka-fsmall" x="338" y="392" style="fill: var(--ka-onfill)">答不了：没被抽到的散段落</text>
<rect class="ka-fblock" x="600" y="252" width="270" height="152" rx="8"/><rect class="ka-fbar ka-fbar-green" x="601" y="264" width="4" height="128" rx="2"/>
<text class="ka-ftitle" x="618" y="278">整篇进窗口</text>
<text class="ka-fsmall" x="618" y="302" style="fill: var(--ka-muted)">不切不抽，原文直接读</text>
<text class="ka-fsmall" x="618" y="322" style="fill: var(--ka-muted)">每次重读，按 token 计价</text>
<text class="ka-fsmall" x="618" y="348" style="fill: var(--ka-onfill)">答得了：通篇总结、跨章对照</text>
<text class="ka-fsmall" x="618" y="368" style="fill: var(--ka-onfill)">答得了：措辞不确定的问题</text>
<text class="ka-fsmall" x="618" y="392" style="fill: var(--ka-onfill)">答不了：目录太大、只看一部分</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="432" width="860" height="146" rx="12"/>
<text class="ka-fnum" x="40" y="462" style="fill: var(--ka-amber)">03 消费端谁发起取数</text>
<rect class="ka-fblock" x="40" y="474" width="396" height="88" rx="8"/><rect class="ka-fbar ka-fbar-amber" x="41" y="486" width="4" height="64" rx="2"/>
<text class="ka-ftitle" x="58" y="502">应用先取（检索式）</text>
<text class="ka-fsmall" x="58" y="526" style="fill: var(--ka-muted)">取一次就定稿，拿不到中间结果</text>
<text class="ka-fsmall" x="58" y="546" style="fill: var(--ka-muted)">便宜、可缓存，答不了两跳与计数</text>
<rect class="ka-fblock" x="456" y="474" width="396" height="88" rx="8"/><rect class="ka-fbar ka-fbar-amber" x="457" y="486" width="4" height="64" rx="2"/>
<text class="ka-ftitle" x="474" y="502">模型自取（工具式）</text>
<text class="ka-fsmall" x="474" y="526" style="fill: var(--ka-muted)">按需多轮查，能顺着上一步再问</text>
<text class="ka-fsmall" x="474" y="546" style="fill: var(--ka-muted)">要求工具描述与 schema 写得准</text>
<text class="ka-fsmall" x="40" y="572" style="fill: var(--ka-onfill)">混合：把检索本身包成一个工具，两条路就并成一条</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="594" width="860" height="112" rx="12"/>
<text class="ka-fnum" x="40" y="624" style="fill: var(--ka-violet)">04 三组误读</text>
<text class="ka-fsmall" x="40" y="650" style="fill: var(--ka-onfill)">清洗不等于加工——去掉噪声，关系仍然不存在</text>
<text class="ka-fsmall" x="40" y="672" style="fill: var(--ka-onfill)">检索不准常是加工错了——换更大的模型也救不回没切进去的信息</text>
<text class="ka-fsmall" x="40" y="694" style="fill: var(--ka-onfill)">加工越重越好不对——字段与图都要维护，过期的结构比缺结构更坏</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="722" width="860" height="34" rx="10"/>
<text class="ka-ftitle" x="44" y="745">先定要答哪类问题，再定切成什么样</text>
</svg>
    <div class="ka-fcap">图注：01 是链上四格与各自产物，02 是同批资料的三种形态各自的能力边界，03 是消费端两条取数路径，04 是常被混起来的三组说法；整幅是一条链加一张形态对照，不是四步操作说明。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>四格各有产物，产物就是天花板</h2>
  <p class="ka-art-note">四格里最容易被跳过的是第三格。清洗只去掉格式噪声，切分只决定最小可比单位，建索引只是让前面几步可被查——三者都不产生新的判断力。只有结构化会造出一批有名字的东西：字段、实体、关系。跳过它，后面再好的检索也只能按字面相似度去猜，而模型手上永远只有被切好的那几块。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三种形态，锁死三类问题</h2>
  <p class="ka-art-note">切块回答的是「哪一段和这句话像」，所以它能给出处，却算不了几件、也走不了两步。抽成记录回答的是「哪些满足条件」，代价是没被抽到的散段落从此不可见。整篇进窗口省掉全部加工，能通篇总结，但目录一大就付不起，也做不了按权限只看一部分。三种不是优劣，是各自锁死一类问题。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>差别不在算法，在谁发起</h2>
  <p class="ka-art-note">检索式是应用在模型看到问题之前就把块取好，一次买卖、可缓存、可审计，但模型拿不到中间结果，两跳问题就断在半路。工具式把取数交给模型自己，它能顺着上一次查到的型号再查价格，代价是工具描述与参数结构必须写准——那份 schema 实际就是提示词，写松一点，模型就会把空值当成过滤条件。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>三组最常被混起来的说法</h2>
  <p class="ka-art-note">清洗像加工，但它只让资料变干净，不新增任何关系。检索不好常被归到模型不行，可多数时候要用的那句话压根没被切进去或没被抽出来。反过来，加工也不是越重越好：字段与图都要人维护，一条过期的关系比缺一条关系更坏，因为它会被当真。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://arxiv.org/abs/2005.11401" target="_blank" rel="noopener">RAG 原始论文</a>（检索到的文档作为生成条件、取数先于生成）；<a href="https://www.anthropic.com/news/contextual-retrieval" target="_blank" rel="noopener">Anthropic：Contextual Retrieval</a>（块被切碎后语义缺失、需补上下文再索引）；<a href="https://arxiv.org/abs/2404.16130" target="_blank" rel="noopener">GraphRAG 论文</a>（实体与关系成图后回答全局与多跳问题）；<a href="https://modelcontextprotocol.io/docs/learn/architecture" target="_blank" rel="noopener">MCP 架构文档</a>（工具由模型在对话中决定何时调用）。均于 2026-12-08 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d2/knowledge-pipeline/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">知识加工与消费链路</div></a>
    <a class="next" href="learn/" data-no-popover="true"><div class="kn">回到总览 →</div><div class="kt">知识星图</div></a>
  </nav>
</div>
