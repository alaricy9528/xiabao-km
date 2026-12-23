---
title: 上下文、推理成本与延迟：输入贵在长度，输出贵在逐字
publish: true
description: 一张图看懂模型调用的成本与延迟：输入与输出两笔单价、首字延迟与逐 token 间隔两段延迟、前缀缓存与批处理与限输出三条降账路线，以及四组常见误读。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>上下文、推理成本与延迟</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-04 · 上下文、推理成本与延迟</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-24</span>
    </div>
    <h1>上下文、推理成本与延迟：输入贵在长度，输出贵在逐字</h1>
    <p class="ka-art-lede">同一个模型，输入和输出是两笔单价、两种涨法，延迟也分成首字和后面每一个字两段。这张图把一次调用拆成两栏账、一条时间轴和三条降账路线，再看四组把窗口当账单的误读。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 输入按长度预填充、输出逐字生成：两笔单价、两段延迟、三条降账路线<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 1090" role="img" aria-label="上下文、推理成本与延迟总览：01 一次调用两笔账，输入按长度预填充、输出逐字解码；02 延迟分两段，首字返回与逐 token 间隔；03 三条降账路线前缀缓存、批处理与流式、路由与限输出；04 四组误读；底部结论是同一个模型输入贵在长度、输出贵在逐字，两笔账分开算">
      <text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">一次调用，两笔账两段延迟</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="296" rx="12"/>
      <text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 一次调用两笔账：输入按长度预填，输出逐字生成</text>
      <rect class="ka-fblock" x="44" y="92" width="396" height="196" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="45" y="102" width="4" height="28" rx="2"/>
      <text class="ka-ftext" x="60" y="124">输入 prefill（上下文）</text>
      <text class="ka-fsmall" x="60" y="154" style="fill: var(--ka-muted)">按输入 token 计费，单价低</text>
      <text class="ka-fsmall" x="60" y="180" style="fill: var(--ka-muted)">把整段上下文算进 KV 缓存</text>
      <text class="ka-fsmall" x="60" y="206" style="fill: var(--ka-muted)">越长越贵，重复前缀可缓存</text>
      <text class="ka-fsmall" x="60" y="248" style="fill: var(--ka-onfill)">长输入抬高首字等待</text>
      <rect class="ka-fblock" x="460" y="92" width="396" height="196" rx="10"/>
      <rect class="ka-fbar ka-fbar-cyan" x="461" y="102" width="4" height="28" rx="2"/>
      <text class="ka-ftext" x="476" y="124">输出 decode（回复）</text>
      <text class="ka-fsmall" x="476" y="154" style="fill: var(--ka-muted)">按输出 token 计费，单价高</text>
      <text class="ka-fsmall" x="476" y="180" style="fill: var(--ka-muted)">每吐一个字跑一遍前向</text>
      <text class="ka-fsmall" x="476" y="206" style="fill: var(--ka-muted)">受显存带宽限制，难并行</text>
      <text class="ka-fsmall" x="476" y="248" style="fill: var(--ka-onfill)">长输出线性拉长总时长</text>
      <text class="ka-fsmall" x="40" y="326" style="fill: var(--ka-onfill)">同一个模型两笔单价：示例每百万 token 输入 $2、输出 $8；输出常是输入的四倍</text>
      <rect class="ka-fblock ka-fz-green" x="20" y="356" width="860" height="240" rx="12"/>
      <text class="ka-fnum" x="40" y="388" style="fill: var(--ka-green)">02 延迟分两段：首字等多久，和后面每个字隔多久</text>
      <rect class="ka-fblock" x="44" y="410" width="252" height="52" rx="8"/>
      <text class="ka-fsmall" x="60" y="442" style="fill: var(--ka-onfill)">预填充：算完整段上下文</text>
      <line x1="300" y1="436" x2="326" y2="436" stroke="var(--ka-cyan)" stroke-width="3"/>
      <polygon points="336,436 324,429 324,443" fill="var(--ka-cyan)"/>
      <rect class="ka-fblock" x="340" y="410" width="204" height="52" rx="8"/>
      <text class="ka-fsmall" x="356" y="442" style="fill: var(--ka-onfill)">首字返回（TTFT）</text>
      <line x1="548" y1="436" x2="574" y2="436" stroke="var(--ka-cyan)" stroke-width="3"/>
      <polygon points="584,436 572,429 572,443" fill="var(--ka-cyan)"/>
      <rect class="ka-fblock" x="588" y="410" width="268" height="52" rx="8"/>
      <text class="ka-fsmall" x="604" y="442" style="fill: var(--ka-onfill)">逐 token 解码（TPOT）</text>
      <text class="ka-fsmall" x="44" y="490" style="fill: var(--ka-muted)">随输入长度与模型规模增长</text>
      <text class="ka-fsmall" x="44" y="514" style="fill: var(--ka-muted)">命中缓存可跳过重算</text>
      <text class="ka-fsmall" x="340" y="490" style="fill: var(--ka-muted)">用户感受到的第一下等待</text>
      <text class="ka-fsmall" x="340" y="514" style="fill: var(--ka-muted)">长输入直接把它推后</text>
      <text class="ka-fsmall" x="588" y="490" style="fill: var(--ka-muted)">每 token 一次前向</text>
      <text class="ka-fsmall" x="588" y="514" style="fill: var(--ka-muted)">间隔决定总时长</text>
      <text class="ka-fsmall" x="40" y="566" style="fill: var(--ka-onfill)">优化首字靠减输入或命中缓存，优化总时长靠少输出或提吞吐——两段分开治</text>
      <rect class="ka-fblock ka-fz-amber" x="20" y="612" width="860" height="264" rx="12"/>
      <text class="ka-fnum" x="40" y="644" style="fill: var(--ka-amber)">03 三条降账路线：各自省哪一笔，代价是什么</text>
      <rect class="ka-fblock" x="38" y="658" width="824" height="52" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="39" y="666" width="4" height="36" rx="2"/>
      <text class="ka-ftext" x="56" y="690">① 前缀缓存</text>
      <text class="ka-fsmall" x="210" y="690" style="fill: var(--ka-onfill)">重复的系统提示与长文档不重算</text>
      <text class="ka-fsmall" x="470" y="690" style="fill: var(--ka-onfill)">省输入与首字等待 · 代价：前缀须一致、有有效期</text>
      <rect class="ka-fblock" x="38" y="718" width="824" height="52" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="39" y="726" width="4" height="36" rx="2"/>
      <text class="ka-ftext" x="56" y="750">② 批处理与流式</text>
      <text class="ka-fsmall" x="210" y="750" style="fill: var(--ka-onfill)">并发摊薄单次成本，流式先给首字</text>
      <text class="ka-fsmall" x="470" y="750" style="fill: var(--ka-onfill)">省成本与等待感 · 代价：高并发首字抖</text>
      <rect class="ka-fblock" x="38" y="778" width="824" height="52" rx="8"/>
      <rect class="ka-fbar ka-fbar-amber" x="39" y="786" width="4" height="36" rx="2"/>
      <text class="ka-ftext" x="56" y="810">③ 路由与限输出</text>
      <text class="ka-fsmall" x="210" y="810" style="fill: var(--ka-onfill)">短任务换小模型，限输出长度与档位</text>
      <text class="ka-fsmall" x="470" y="810" style="fill: var(--ka-onfill)">省输出与算力 · 代价：降档可能掉分</text>
      <text class="ka-fsmall" x="40" y="852" style="fill: var(--ka-onfill)">缓存输入示例每百万 $0.006 对 $2（便宜 98%）；同一模型低档每任务 $1.42 对高档 $12.22</text>
      <rect class="ka-fblock ka-fz-violet" x="20" y="892" width="860" height="120" rx="12"/>
      <text class="ka-fnum" x="40" y="924" style="fill: var(--ka-violet)">04 四组误读</text>
      <text class="ka-fsmall" x="40" y="952" style="fill: var(--ka-onfill)">窗口多大就能装多少——窗口是容量上限，不是成本上限</text>
      <text class="ka-fsmall" x="458" y="952" style="fill: var(--ka-onfill)">输入输出同价——输出单价常是输入的四倍</text>
      <text class="ka-fsmall" x="40" y="984" style="fill: var(--ka-onfill)">流式让生成更快——只提前首字，不缩短总时长</text>
      <text class="ka-fsmall" x="458" y="984" style="fill: var(--ka-onfill)">长上下文只是贵一点——等待、显存与并发一起涨</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="1028" width="860" height="44" rx="10"/>
      <text class="ka-ftitle" x="44" y="1057">同一个模型，输入贵在长度，输出贵在逐字——两笔账分开算</text>
    </svg>
    <div class="ka-fcap">图注：01 是输入与输出两笔单价与各自的涨法；02 是首字延迟与逐 token 间隔两段；03 是缓存、批处理、限输出三条路线各自省哪一笔、代价是什么；04 是把上下文窗口当成账单的几组误读；整幅讲一次调用的成本与延迟结构，不是某个厂商的价目表。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>一次调用两笔账：输入按长度预填，输出逐字生成</h2>
  <p class="ka-art-note">同一个模型，输入和输出是两笔分开的账：输入单价低，但随上下文长度线性上涨，还要一次性算进 KV 缓存；输出单价常是输入的四倍，每吐一个 token 都要跑一遍前向。两笔账的涨法不同，省钱的动作也不同。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>延迟分两段：首字等多久，和后面每个字隔多久</h2>
  <p class="ka-art-note">延迟拆成首字延迟和每 token 间隔两个数看：首字之前是预填充，随输入长度与模型规模增长，命中缓存可跳过重算；首字之后是逐 token 解码，间隔较稳，总时长随输出字数线性拉长。两段分开治。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>三条降账路线：各自省哪一笔，代价是什么</h2>
  <p class="ka-art-note">缓存复用省的是重复前缀的预填充，命中要求前缀一致且有有效期；批处理与流式省的是单次成本与等待感，高并发时首字会抖；路由与限输出省的是输出与算力，档位下调可能掉分。三条路线各有一笔要还的代价，按任务复测再上。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读：窗口是容量上限，不是成本上限</h2>
  <p class="ka-art-note">四组误读都来自把窗口当成账单：窗口多大就以为能便宜装多少；以为输入输出同价；以为流式让生成更快；以为长上下文只是贵一点。窗口是容量上限，成本、等待、显存占用与并发能力会跟着上下文一起涨。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching" target="_blank" rel="noopener">Anthropic Prompt caching 文档</a>（前缀缓存与写入/命中计价）；<a href="https://platform.openai.com/docs/guides/prompt-caching" target="_blank" rel="noopener">OpenAI Prompt caching 文档</a>；<a href="https://arxiv.org/abs/2309.06180" target="_blank" rel="noopener">vLLM PagedAttention（arXiv:2309.06180）</a>（KV 缓存与显存占用）；<a href="https://arxiv.org/abs/2401.09670" target="_blank" rel="noopener">DistServe（arXiv:2401.09670）</a>（预填充与解码的延迟分离）；月之暗面 Kimi K3.2 Flash 价目（2026-12-22，The Decoder / 爱范儿转述）；Claude Opus 5.6 effort 档位成本（Artificial Analysis / Latent Space，2026-12-22）。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d1/context-cost/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">上下文、推理成本与延迟</div></a>
    <a class="next" href="learn/d1/" data-no-popover="true"><div class="kn">回到域页 →</div><div class="kt">D1 AI 认知基础</div></a>
  </nav>
</div>
