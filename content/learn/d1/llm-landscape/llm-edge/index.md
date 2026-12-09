---
title: 端侧路线：哪一段推理值得装进设备
publish: true
description: 一张图看懂端侧路线：它不是云模型的小号版本，买的是断网可用、延迟不抖、数据不出设备三件事。分界线画在「缺不缺外部信息」上，由此分出全端侧、端云分流、端侧只做前置三种分工，上限由激活参数、内存带宽与几瓦功耗共同决定。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>大模型全景</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-01 · 大模型全景</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-09</span>
    </div>
    <h1>端侧路线：哪一段推理值得装进设备</h1>
    <p class="ka-art-lede">端侧不是把云模型按比例缩小。它买的是云端给不了的三件事：断网还能用、延迟不随网络抖、数据不出设备。所以第一个问题不是「多大的模型塞得进手机」，而是「哪一段任务断网也能做完」。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 端侧的分界线与三种分工<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 760" role="img" aria-label="端侧路线总览：01 一条分界线区分断网也能做完与必须联网取事实的任务；02 三种分工——全端侧、端云分流、端侧只做前置及各自代价；03 三道上限——激活参数、内存带宽、功耗与发热；04 四组误读；底部结论是先问断网时做完没做完，再问模型多大">
<defs><marker id="kba-1209" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto"><path d="M0 0L10 5L0 10Z" style="fill: var(--ka-cyan)"/></marker></defs>
<text class="ka-fsmall" x="880" y="34" text-anchor="end" style="fill: var(--ka-muted)">任务 → 放哪</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="158" rx="12"/>
<text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 一条分界线：缺不缺外部信息</text>
<rect class="ka-fblock" x="38" y="88" width="392" height="80" rx="8"/><rect class="ka-fbar ka-fbar-cyan" x="39" y="100" width="4" height="56" rx="2"/>
<text class="ka-ftitle" x="56" y="118">断网也能做完</text>
<text class="ka-fsmall" x="56" y="142" style="fill: var(--ka-muted)">输入法补全·语音转写·图片去噪</text>
<text class="ka-fsmall" x="56" y="160" style="fill: var(--ka-muted)">会后摘要·草稿初稿·文本分类</text>
<path d="M450 96V160" style="stroke: var(--ka-cyan); stroke-width: 1.5; stroke-dasharray: 4 5; fill: none"/>
<rect class="ka-fblock" x="470" y="88" width="392" height="80" rx="8"/><rect class="ka-fbar ka-fbar-cyan" x="471" y="100" width="4" height="56" rx="2"/>
<text class="ka-ftitle" x="488" y="118">必须联网取事实</text>
<text class="ka-fsmall" x="488" y="142" style="fill: var(--ka-muted)">实时行情·最新文档·工单状态</text>
<text class="ka-fsmall" x="488" y="160" style="fill: var(--ka-muted)">跨系统查询·多跳推理</text>
<text class="ka-fsmall" x="40" y="192" style="fill: var(--ka-onfill)">线划在缺不缺外部信息上，不划在参数规模上</text>
<rect class="ka-fblock ka-fz-green" x="20" y="216" width="860" height="196" rx="12"/>
<text class="ka-fnum" x="40" y="246" style="fill: var(--ka-green)">02 三种分工，代价各不相同</text>
<rect class="ka-fblock" x="38" y="250" width="824" height="46" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="260" width="4" height="28" rx="2"/>
<text class="ka-ftitle" x="56" y="279">全端侧</text>
<text class="ka-fsmall" x="200" y="279" style="fill: var(--ka-muted)">模型与权重全在设备上，全程离线</text>
<text class="ka-fsmall" x="590" y="279" style="fill: var(--ka-onfill)">能力封顶，装不下就换机</text>
<rect class="ka-fblock" x="38" y="304" width="824" height="46" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="312" width="4" height="28" rx="2"/>
<text class="ka-ftitle" x="56" y="333">端云分流</text>
<text class="ka-fsmall" x="200" y="333" style="fill: var(--ka-muted)">端侧做意图与召回，云侧做长推理</text>
<text class="ka-fsmall" x="590" y="333" style="fill: var(--ka-onfill)">两套模型一起评测、一起发版</text>
<rect class="ka-fblock" x="38" y="358" width="824" height="46" rx="8"/><rect class="ka-fbar ka-fbar-green" x="39" y="364" width="4" height="28" rx="2"/>
<text class="ka-ftitle" x="56" y="387">只做前置</text>
<text class="ka-fsmall" x="200" y="387" style="fill: var(--ka-muted)">转写、脱敏、过滤留本地，后面照样上云</text>
<text class="ka-fsmall" x="590" y="387" style="fill: var(--ka-onfill)">省隐私风险，不省延迟</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="422" width="860" height="152" rx="12"/>
<text class="ka-fnum" x="40" y="452" style="fill: var(--ka-amber)">03 三道上限，一起把能力压住</text>
<rect class="ka-fblock" x="38" y="464" width="262" height="96" rx="8"/><rect class="ka-fbar ka-fbar-amber" x="39" y="476" width="4" height="72" rx="2"/>
<text class="ka-ftitle" x="56" y="492">激活参数</text>
<text class="ka-fsmall" x="56" y="516" style="fill: var(--ka-muted)">每 token 搬多少权重</text>
<text class="ka-fsmall" x="56" y="538" style="fill: var(--ka-onfill)">现役 NPU 跑 300 亿 MoE</text>
<rect class="ka-fblock" x="316" y="464" width="262" height="96" rx="8"/><rect class="ka-fbar ka-fbar-amber" x="317" y="476" width="4" height="72" rx="2"/>
<text class="ka-ftitle" x="334" y="492">内存带宽</text>
<text class="ka-fsmall" x="334" y="516" style="fill: var(--ka-muted)">每 token 过多少字节</text>
<text class="ka-fsmall" x="334" y="538" style="fill: var(--ka-onfill)">iPhone 18 Pro 14B 封顶</text>
<rect class="ka-fblock" x="594" y="464" width="262" height="96" rx="8"/><rect class="ka-fbar ka-fbar-amber" x="595" y="476" width="4" height="72" rx="2"/>
<text class="ka-ftitle" x="612" y="492">功耗与发热</text>
<text class="ka-fsmall" x="612" y="516" style="fill: var(--ka-muted)">几瓦能撑多久</text>
<text class="ka-fsmall" x="612" y="538" style="fill: var(--ka-onfill)">1000 亿要等 2028 能效</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="590" width="860" height="124" rx="12"/>
<text class="ka-fnum" x="40" y="620" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="40" y="646" style="fill: var(--ka-onfill)">端侧不等于小模型——同参数量，端上要的是稀疏激活与低比特</text>
<text class="ka-fsmall" x="40" y="666" style="fill: var(--ka-onfill)">能跑不等于能用——首 token 慢、窗口短，长任务仍要上云</text>
<text class="ka-fsmall" x="40" y="686" style="fill: var(--ka-onfill)">隐私不是自动的——端侧照样写日志、照样回传特征</text>
<text class="ka-fsmall" x="40" y="706" style="fill: var(--ka-onfill)">分流不等于降级——切错位置，两端都只做了一半</text>
<rect class="ka-fblock ka-fz-cyan" x="20" y="722" width="860" height="34" rx="10"/>
<text class="ka-ftitle" x="44" y="745">先问断网时做完没做完，再问模型多大</text>
</svg>
    <div class="ka-fcap">图注：01 是一条分界线两侧的任务对照，02 是同一件事的三种切法，03 是压住端的三个物理量，04 是常被混起来的几种说法；整幅是「一条线＋三条带＋三张卡」，不是端侧部署的操作清单。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>先划任务，再谈模型</h2>
  <p class="ka-art-note">端侧的三种好处只在任务自足时才兑现：输入法补全、语音转写、图片去噪都不需要外部事实，断网照做，延迟也不随网络抖。一旦答案取决于别处的一条记录，端侧只剩下一跳额外往返，多做的那次推理不产生信息。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三种切法，代价落在不同地方</h2>
  <p class="ka-art-note">分流真正的难点不在推理框架，而在两端的接口要能对接：端侧交出去的那一段必须窄到云端模型能直接吃，宽一点就成了在云端重做一遍。只做前置最省事，也最容易被当成问题已经解决——隐私省下了，延迟与成本一分没省。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>带宽比容量更早成为天花板</h2>
  <p class="ka-art-note">权重加载一次就位，之后每个 token 反复搬家的是激活值与前缀缓存，所以端侧进度更多来自低比特量化与稀疏激活，而不是把内存堆大。瓦数又是另一层约束：长对话先触发降频，用户感到的是越聊越慢；千亿目标等的是能效。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组最常被混起来的说法</h2>
  <p class="ka-art-note">端侧被当成小模型，选型时只比参数量，忽略了量化与稀疏激活才是端上的主要手段。「能跑」通常只说明 demo 通了，说不清首 token 延迟与窗口长度。隐私也容易被高估：模型在本地，日志与特征回传仍在。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://t.cj.sina.com.cn/articles/view/4062110281/f21ee249072031krp" target="_blank" rel="noopener">新浪财经：手机本地跑千亿参数与续航</a>（高通 CEO 12-05 称多家前沿 AI 企业要求 2028 年手机本地跑千亿参数并保持全天续航，现役平台端侧最高 300 亿）；<a href="https://cj.sina.com.cn/articles/view/4062110281/f21ee249072031kn4" target="_blank" rel="noopener">新浪财经：没有网络时本地模型能否替代云端</a>（离线可用与云端能力的边界）；<a href="https://machinelearning.apple.com/research/introducing-apple-foundation-models" target="_blank" rel="noopener">Apple：端侧基础模型技术报告</a>（端侧按设备内存分档部署）。均于 2026-12-09 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d1/llm-landscape/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">大模型全景</div></a>
    <a class="next" href="learn/d1/llm-landscape/llm-selfhost/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">开源权重自部署：门槛算在显存与吞吐上</div></a>
  </nav>
</div>
