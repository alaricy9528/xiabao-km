---
title: 开源权重自部署：把模型搬进自己机房
publish: true
description: 一张图看懂开放权重自部署：先过两道可算的门槛——装得下（显存账）、算得过（吞吐账），过了才谈换到什么。自部署卖的不是更低的单价，是版本、数据与延迟三条能自己签字的条款。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>大模型全景</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-01 · 大模型全景</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-05</span>
    </div>
    <h1>开源权重自部署：把模型搬进自己机房</h1>
    <p class="ka-art-lede">决定自部署的不是模型够不够好，是这台机器装不装得下、这笔账算不算得过。两道门槛过了，才轮到谈控制权。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 四道关<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 724" role="img" aria-label="开放权重自部署一图总览：01 第一道门槛装得下，权重按激活参数估、缓存随窗口长度涨、还要留余量；02 第二道门槛算得过，托管按 token 从零起、自部署按卡时带高基底，交点就是盈亏点；03 换到的是版本锁死、数据不出门、延迟自己定三条条款；04 四组误读；底部结论是门槛不过谈不到控制权">
<text class="ka-fnum" x="20" y="30" style="fill: var(--ka-cyan)">01 第一道门槛：装得下</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="270" height="90" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="21" y="54" width="4" height="70" rx="2"/>
<text class="ka-ftitle" x="38" y="78">权重</text>
<text class="ka-ftext" x="38" y="102" style="fill: var(--ka-onfill)">按激活参数估</text>
<text class="ka-fsmall" x="38" y="122" style="fill: var(--ka-onfill)">35B 总参不参与</text>
<rect class="ka-fblock ka-fz-cyan" x="315" y="44" width="270" height="90" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="316" y="54" width="4" height="70" rx="2"/>
<text class="ka-ftitle" x="333" y="78">缓存</text>
<text class="ka-ftext" x="333" y="102" style="fill: var(--ka-onfill)">随窗口长度涨</text>
<text class="ka-fsmall" x="333" y="122" style="fill: var(--ka-onfill)">1M 窗口挤掉并发</text>
<rect class="ka-fblock ka-fz-cyan" x="610" y="44" width="270" height="90" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="611" y="54" width="4" height="70" rx="2"/>
<text class="ka-ftitle" x="628" y="78">余量</text>
<text class="ka-ftext" x="628" y="102" style="fill: var(--ka-onfill)">框架、分页、碎片</text>
<text class="ka-fsmall" x="628" y="122" style="fill: var(--ka-onfill)">先留两成再压测</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="146" width="860" height="62" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="21" y="155" width="4" height="44" rx="2"/>
<text class="ka-ftext" x="38" y="172" style="fill: var(--ka-onfill)">3B 激活 → 18GB 可跑 1M 上下文</text>
<text class="ka-ftext" x="38" y="196" style="fill: var(--ka-onfill)">2.5B 激活 → 3GB 手机 30 tokens/s</text>
<text class="ka-fsmall" x="640" y="172" style="fill: var(--ka-onfill)">两个实例，同一张账</text>
<text class="ka-fsmall" x="640" y="196" style="fill: var(--ka-onfill)">放开激活参数才谈得上本地</text>
<text class="ka-fsmall" x="20" y="234" style="fill: var(--ka-muted)">先问装不装得下，再问答得准不准</text>
<text class="ka-fnum" x="20" y="264" style="fill: var(--ka-green)">02 第二道门槛：算得过</text>
<rect class="ka-fblock ka-fzline-green" x="20" y="276" width="430" height="204" rx="9"/>
<path d="M60 436h350" style="stroke: var(--ka-muted); stroke-width: 1.5; fill: none"/>
<path d="M60 436V294" style="stroke: var(--ka-muted); stroke-width: 1.5; fill: none"/>
<polyline points="60,435 400,313" style="stroke: var(--ka-muted); stroke-width: 2; fill: none; stroke-dasharray: 6 5"/>
<polyline points="60,376 400,352" style="stroke: var(--ka-green); stroke-width: 2.5; fill: none"/>
<path d="M264 362V436" style="stroke: var(--ka-green); stroke-width: 1.5; fill: none; stroke-dasharray: 4 4"/>
<circle cx="264" cy="362" r="5" style="fill: var(--ka-green)"/>
<path d="M72 331h18" style="stroke: var(--ka-muted); stroke-width: 2; fill: none; stroke-dasharray: 6 5"/>
<text class="ka-fsmall" x="98" y="336" style="fill: var(--ka-text)">托管：用多少付多少</text>
<path d="M72 355h18" style="stroke: var(--ka-green); stroke-width: 2.5; fill: none"/>
<text class="ka-fsmall" x="98" y="360" style="fill: var(--ka-text)">自部署：开机就付</text>
<text class="ka-fsmall" x="272" y="386" style="fill: var(--ka-green)">盈亏点</text>
<text class="ka-fsmall" x="62" y="302" style="fill: var(--ka-muted)">花费</text>
<text class="ka-fsmall" x="410" y="460" style="fill: var(--ka-muted)" text-anchor="end">日均用量</text>
<text class="ka-fnum" x="480" y="264" style="fill: var(--ka-amber)">03 换到的是什么</text>
<rect class="ka-fblock ka-fz-amber" x="480" y="276" width="400" height="60" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="481" y="286" width="4" height="40" rx="2"/>
<text class="ka-ftitle" x="498" y="300">版本锁死</text>
<text class="ka-ftext" x="498" y="322" style="fill: var(--ka-onfill)">某个快照不再变，上游升级不关你事</text>
<rect class="ka-fblock ka-fz-amber" x="480" y="348" width="400" height="60" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="481" y="358" width="4" height="40" rx="2"/>
<text class="ka-ftitle" x="498" y="372">数据不出门</text>
<text class="ka-ftext" x="498" y="394" style="fill: var(--ka-onfill)">推理全程在内网，日志不出机房</text>
<rect class="ka-fblock ka-fz-amber" x="480" y="420" width="400" height="60" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="481" y="430" width="4" height="40" rx="2"/>
<text class="ka-ftitle" x="498" y="444">延迟自己定</text>
<text class="ka-ftext" x="498" y="466" style="fill: var(--ka-onfill)">首字与并发上限由你的卡决定</text>
<text class="ka-fsmall" x="20" y="506" style="fill: var(--ka-muted)">两道门槛是硬约束，控制权是过了门槛之后的奖赏</text>
<text class="ka-fnum" x="20" y="536" style="fill: var(--ka-violet)">04 四组误读</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="548" width="200" height="92" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="21" y="558" width="4" height="72" rx="2"/>
<text class="ka-ftext" x="38" y="576" style="fill: var(--ka-onfill)">权重开源 ≠ 免费</text>
<text class="ka-fsmall" x="38" y="598" style="fill: var(--ka-onfill)">卡、机房、人都要钱</text>
<text class="ka-fsmall" x="38" y="619" style="fill: var(--ka-onfill)">免费的是那堆数字</text>
<rect class="ka-fblock ka-fz-violet" x="240" y="548" width="200" height="92" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="241" y="558" width="4" height="72" rx="2"/>
<text class="ka-ftext" x="258" y="576" style="fill: var(--ka-onfill)">跑得起来 ≠ 扛得住</text>
<text class="ka-fsmall" x="258" y="598" style="fill: var(--ka-onfill)">压测和跑通两件事</text>
<text class="ka-fsmall" x="258" y="619" style="fill: var(--ka-onfill)">单请求通不等于并发通</text>
<rect class="ka-fblock ka-fz-violet" x="460" y="548" width="200" height="92" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="461" y="558" width="4" height="72" rx="2"/>
<text class="ka-ftext" x="478" y="576" style="fill: var(--ka-onfill)">自部署 ≠ 更安全</text>
<text class="ka-fsmall" x="478" y="598" style="fill: var(--ka-onfill)">补丁与端口在你手上</text>
<text class="ka-fsmall" x="478" y="619" style="fill: var(--ka-onfill)">门关得住，锁也得自己换</text>
<rect class="ka-fblock ka-fz-violet" x="680" y="548" width="200" height="92" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="681" y="558" width="4" height="72" rx="2"/>
<text class="ka-ftext" x="698" y="576" style="fill: var(--ka-onfill)">搬回家 ≠ 免运维</text>
<text class="ka-fsmall" x="698" y="598" style="fill: var(--ka-onfill)">运维只是换了本账</text>
<text class="ka-fsmall" x="698" y="619" style="fill: var(--ka-onfill)">从服务商账单挪到你头上</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="654" width="860" height="52" rx="12" style="stroke: var(--ka-cyan); stroke-width: 2"/>
<text class="ka-fbig" x="44" y="686" style="fill: var(--ka-text)">门槛不过，谈不到控制权</text>
</svg>
    <div class="ka-fcap">图注：01 与 02 依次是装得下、算得过两道门槛，03 是过了门槛才换得到的三条条款，04 是常被混起来的四对说法；底部一句是整篇的骨架 —— 先算门槛，再谈取舍。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>装得下：权重一项不算完</h2>
  <p class="ka-art-note">权重按激活参数估，缓存按窗口长度乘并发估，再留一两成给框架与碎片。厂商那句「18GB 可跑」通常指单请求、短窗口、不加并发；把窗口拉到百万级再并发十路，先撞的是缓存墙。装不下就不用往下谈。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>算得过：卡时和 token 是两套计价</h2>
  <p class="ka-art-note">托管按 token 计费、用多少付多少；自部署按卡时计费，开机就付、闲置照付。交点只看日均用量离满载有多远：天天跑满的批量任务容易过线，一天几千次问答的客服通常过不了。想不清这条线，自部署就是给自己添一笔固定成本。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>换到的是三条条款，不是低单价</h2>
  <p class="ka-art-note">版本能锁在某个快照上，不用某天早上发现上游静默换了模型；数据不出内网，日志留在自己机房；首字延迟与并发上限由自己的卡决定。代价同在这三件事上：锁版本意味着漏洞自己跟，数据不出门意味着审计责任全在自己。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组最常被混起来的说法</h2>
  <p class="ka-art-note">权重开源不等于免费，卡、机房、人都不开源。能在一台机器上跑起来不等于扛得住并发，压测和跑通是两件事。自己部署也不自动更安全，补丁、配置、暴露的端口都在你手上。搬回家不是免运维，是把运维挪到自己账上。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://docs.vllm.ai/en/latest/" target="_blank" rel="noopener">vLLM 官方文档</a>（显存占用比例与分页 KV 缓存管理）；<a href="https://arxiv.org/abs/2309.06180" target="_blank" rel="noopener">arXiv 2309.06180 · PagedAttention</a>（缓存随序列长度线性增长、分页减少碎片）；<a href="https://ollama.com/library" target="_blank" rel="noopener">Ollama 模型库</a>（量化权重本地拉起）；面壁 MiniCPM5-15B-A2.5B 发布实测（2.5B 激活、约 3GB 内存下 30 tokens/s、524K 上下文）。均于 2026-12-05 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d1/llm-landscape/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">大模型全景</div></a>
    <a class="next" href="learn/d1/llm-landscape/llm-api-route/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">托管 API：买的是运维，付的是计价器</div></a>
  </nav>
</div>
