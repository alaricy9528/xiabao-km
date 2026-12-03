---
title: Harness 工程：模型之外那层，决定它能不能干活
publish: true
description: 一张图看懂 Harness：它夹在模型和真实环境之间，装配上下文、执行工具、写回结果、管权限与重试。模型只会预测下一个 token，把它变成能干活的智能体靠这一层。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D3 智能体工程</span> / <span>智能体架构与执行循环</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D3-01 · 智能体架构与执行循环</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-03</span>
    </div>
    <h1>Harness 工程：模型之外那层，决定它能不能干活</h1>
    <p class="ka-art-lede">Agent = 模型 + Harness。一句话记住了，真正要判断的是：外面这层该造多厚。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 四个点位<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 580" role="img" aria-label="Harness 一图总览：01 定位，模型、Harness、真实环境三层依次排列；02 三次搬家，从提示词工程到上下文工程再到 Harness 工程；03 三条造法，薄壳、分层编排、模型内生，外挂层越来越薄；04 三组误读，以为它是框架、以为是提示词高级版、以为会被模型吃掉；结论是 Agent 等于模型加 Harness">
      <text class="ka-fnum" x="20" y="30" style="fill: var(--ka-cyan)">01 定位</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="42" width="272" height="64" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="21" y="50" width="4" height="48" rx="2"/>
      <text class="ka-ftitle" x="34" y="74">模型</text>
      <text class="ka-ftext" x="34" y="98" style="fill: var(--ka-onfill)">只会预测下一个 token</text>
      <path d="M150 110l6 9 6-9z" style="fill: var(--ka-cyan)" opacity="0.55"/>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="124" width="272" height="94" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="21" y="132" width="4" height="78" rx="2"/>
      <text class="ka-ftitle" x="34" y="158" style="fill: var(--ka-cyan)">Harness</text>
      <text class="ka-ftext" x="34" y="184" style="fill: var(--ka-text)">装配上下文 · 执行工具</text>
      <text class="ka-ftext" x="34" y="207" style="fill: var(--ka-onfill)">写回结果 · 管权限与重试</text>
      <path d="M150 222l6 9 6-9z" style="fill: var(--ka-cyan)" opacity="0.55"/>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="236" width="272" height="64" rx="9"/><rect class="ka-fbar ka-fbar-cyan" x="21" y="244" width="4" height="48" rx="2"/>
      <text class="ka-ftitle" x="34" y="268">真实环境</text>
      <text class="ka-ftext" x="34" y="292" style="fill: var(--ka-onfill)">文件 · 终端 · 接口 · 数据库</text>
      <text class="ka-fnum" x="316" y="30" style="fill: var(--ka-green)">02 三次搬家</text>
      <rect class="ka-fblock ka-fz-green" x="316" y="42" width="268" height="76" rx="9"/><rect class="ka-fbar ka-fbar-green" x="317" y="50" width="4" height="60" rx="2"/>
      <text class="ka-ftitle" x="332" y="74">提示词工程</text>
      <text class="ka-ftext" x="332" y="100" style="fill: var(--ka-onfill)">管这次该怎么说</text>
      <path d="M443 122l6 8 6-8z" style="fill: var(--ka-green)" opacity="0.5"/>
      <rect class="ka-fblock ka-fz-green" x="316" y="134" width="268" height="76" rx="9"/><rect class="ka-fbar ka-fbar-green" x="317" y="142" width="4" height="60" rx="2"/>
      <text class="ka-ftitle" x="332" y="166">上下文工程</text>
      <text class="ka-ftext" x="332" y="192" style="fill: var(--ka-onfill)">管每一步该看到什么</text>
      <path d="M443 214l6 8 6-8z" style="fill: var(--ka-green)" opacity="0.5"/>
      <rect class="ka-fblock ka-fz-green" x="316" y="226" width="268" height="74" rx="9"/><rect class="ka-fbar ka-fbar-green" x="317" y="234" width="4" height="58" rx="2"/>
      <text class="ka-ftitle" x="332" y="258">Harness 工程</text>
      <text class="ka-ftext" x="332" y="284" style="fill: var(--ka-onfill)">管整套系统怎么运转</text>
      <text class="ka-fnum" x="608" y="30" style="fill: var(--ka-amber)">03 三条造法</text>
      <rect class="ka-fblock ka-fz-amber" x="608" y="42" width="272" height="84" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="609" y="50" width="4" height="68" rx="2"/>
      <text class="ka-ftitle" x="622" y="74">薄壳</text>
      <text class="ka-ftext" x="622" y="100" style="fill: var(--ka-onfill)">一个循环加几个工具</text>
      <text class="ka-fsmall" x="622" y="120" style="fill: var(--ka-onfill)">好调试，长任务易走偏</text>
      <rect class="ka-fblock ka-fz-amber" x="608" y="134" width="272" height="84" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="609" y="142" width="4" height="68" rx="2"/>
      <text class="ka-ftitle" x="622" y="166">分层编排</text>
      <text class="ka-ftext" x="622" y="192" style="fill: var(--ka-onfill)">启动 · 主循环 · 工具运行时</text>
      <text class="ka-fsmall" x="622" y="212" style="fill: var(--ka-onfill)">稳，层间规则要维护</text>
      <rect class="ka-fblock ka-fz-amber" x="608" y="226" width="272" height="74" rx="9"/><rect class="ka-fbar ka-fbar-amber" x="609" y="234" width="4" height="58" rx="2"/>
      <text class="ka-ftitle" x="622" y="258">模型内生</text>
      <text class="ka-ftext" x="622" y="284" style="fill: var(--ka-onfill)">循环控制训进权重</text>
      <text class="ka-fnum" x="20" y="330" style="fill: var(--ka-violet)">04 三组误读</text>
      <rect class="ka-fblock ka-fz-violet" x="20" y="342" width="272" height="100" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="21" y="350" width="4" height="84" rx="2"/>
      <text class="ka-ftext" x="36" y="372" style="fill: var(--ka-onfill)">以为是框架</text>
      <text class="ka-fsmall" x="36" y="400" style="fill: var(--ka-text)">其实框架帮你搭起来，</text>
      <text class="ka-fsmall" x="36" y="422" style="fill: var(--ka-text)">它才是搭好之后跑的那套</text>
      <rect class="ka-fblock ka-fz-violet" x="314" y="342" width="272" height="100" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="315" y="350" width="4" height="84" rx="2"/>
      <text class="ka-ftext" x="330" y="372" style="fill: var(--ka-onfill)">以为是提示词的高级版</text>
      <text class="ka-fsmall" x="330" y="400" style="fill: var(--ka-text)">其实提示词只是它装配</text>
      <text class="ka-fsmall" x="330" y="422" style="fill: var(--ka-text)">上下文时最小的一个动作</text>
      <rect class="ka-fblock ka-fz-violet" x="608" y="342" width="272" height="100" rx="9"/><rect class="ka-fbar ka-fbar-violet" x="609" y="350" width="4" height="84" rx="2"/>
      <text class="ka-ftext" x="624" y="372" style="fill: var(--ka-onfill)">以为会被模型吃掉</text>
      <text class="ka-fsmall" x="624" y="400" style="fill: var(--ka-text)">其实靠流程、权限、审计</text>
      <text class="ka-fsmall" x="624" y="422" style="fill: var(--ka-text)">的那层，短期搬不进去</text>
      <rect class="ka-fblock ka-fz-cyan" x="20" y="470" width="860" height="84" rx="12" style="stroke: var(--ka-cyan); stroke-width: 2"/>
      <text class="ka-fbig" x="44" y="508" style="fill: var(--ka-text)">Agent = 模型 + Harness</text>
      <text class="ka-ftext" x="44" y="534" style="fill: var(--ka-onfill)">模型只占一小半；值不值得加厚，看任务有多长、错一次有多贵</text>
    </svg>
    <div class="ka-fcap">图注：01 到 03 依次讲位置、演进与造法，04 是常被混起来的三对说法；底部一句是整篇的骨架 —— 模型之外那层的厚薄，本身就是一道取舍题。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>它补的是模型做不到的那一段</h2>
  <p class="ka-art-note">模型只会读输入、预测输出。它打不开文件、跑不了命令，也不知道上一步到底成没成。Harness 夹在中间：把这一步该看的装配进去，把意图变成一次真实动作，再把结果写回，失败时决定重试还是停。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三次搬家：要解决的问题一直在往上挪</h2>
  <p class="ka-art-note">先是提示词工程，管这次该怎么说；再是上下文工程，管每一步该看到什么；到 harness 工程，问题变成整套系统怎么运转 —— 工具怎么接、权限谁批、结果怎么验。搬一次，答案就从「一句话」挪到「一套机制」。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>三条造法，厚薄是取舍不是高下</h2>
  <p class="ka-art-note">薄壳好调试，长任务容易走偏；分层编排稳，代价是层与层之间的规则要维护；模型内生把循环控制训进权重，外挂层最薄，但换代得跟着模型走。三种都在用，选哪种看任务有多长、错一次多贵。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>三组最常被混起来的说法</h2>
  <p class="ka-art-note">它不是框架：框架帮你搭起来，它是搭好之后真正跑起来的那套控制。它也不是提示词工程的高级版：提示词只是它装配上下文时最小的一个动作。它确实在往模型里搬，但挨着业务流程、权限与审计的那层，短期搬不进去。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.kepuchina.cn/article/articleinfo?ar_id=761511&amp;business_type=100" target="_blank" rel="noopener">科普中国 · 智能体运行框架</a>（定义与职责边界）；<a href="https://www.anthropic.com/engineering" target="_blank" rel="noopener">Anthropic Engineering</a>（规划与执行分离的实践）；<a href="https://blog.langchain.com" target="_blank" rel="noopener">LangChain Blog</a>（不改模型只改 harness 的对照实践）。均于 2026-12-03 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/harness/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">智能体架构与执行循环</div></a>
    <a class="next" href="learn/d3/agent-modes/" data-no-popover="true"><div class="kn">相关 →</div><div class="kt">智能体运行时：控制权的旋钮</div></a>
  </nav>
</div>
