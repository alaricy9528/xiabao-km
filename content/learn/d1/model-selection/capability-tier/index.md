---
title: 模型选型：把任务对到能力分层上
publish: true
description: 一张图看懂选型该比什么：总分是各档加权出来的平均数，同一档里价格能差近九倍；四档任务的实测分数落在 98.2%、89.5%、54.8% 与 3%，先判自己的任务在哪一档，再在档位内比每任务成本与返工。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D1 AI 认知基础</span> / <span>模型选型与能力边界</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-cyan)">D1-05 · 模型选型与能力边界</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-12</span>
    </div>
    <h1>模型选型：把任务对到能力分层上</h1>
    <p class="ka-art-lede">选型最常见的错，是拿一张综合榜的排名去下单。分数是各档题目加权出来的平均数，其中没有价格，也没有你的任务落在哪一格。真正要做的第一件事不是挑模型，而是把自己的任务对到能力分层上——档位错了，后面比价、比参数都是白忙。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 先判任务在哪一档，再在档位内比价格<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 810" role="img" aria-label="模型选型总览：01 总分是各档加权平均、同分不同价；02 一张三列核对表，四档任务各自的分数与选型动作；03 三条证据说明选型是持续动作；04 四组误读；底部结论是先把任务对到档位上，再在档位内比价格">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="146" rx="12"/>
<text class="ka-fnum" x="40" y="76" style="fill: var(--ka-cyan)">01 总分是一把混起来的尺子</text>
<rect class="ka-fblock" x="40" y="86" width="390" height="80" rx="8"/>
<text class="ka-ftitle" x="56" y="112">总分＝各档加权平均</text>
<text class="ka-fsmall" x="56" y="136" style="fill: var(--ka-muted)">题库里各档配比不同，名次就会翻</text>
<text class="ka-fsmall" x="56" y="158" style="fill: var(--ka-muted)">同一批题，换个权重换一次名次</text>
<rect class="ka-fblock" x="470" y="86" width="400" height="80" rx="8"/>
<text class="ka-ftitle" x="486" y="112">同分不同价</text>
<text class="ka-fsmall" x="486" y="136" style="fill: var(--ka-muted)">普通一档输出 $0.35 / 百万 token</text>
<text class="ka-fsmall" x="486" y="158" style="fill: var(--ka-muted)">旗舰一档 $3.10，差近九倍</text>
<text class="ka-fsmall" x="40" y="184" style="fill: var(--ka-onfill)">分数可比，成本不可比：榜单里没有价格列，也没有返工次数</text>
<rect class="ka-fblock ka-fz-green" x="20" y="206" width="860" height="300" rx="12"/>
<text class="ka-fnum" x="40" y="238" style="fill: var(--ka-green)">02 核对表：任务落哪一档，就怎么选</text>
<rect class="ka-fblock" x="40" y="250" width="820" height="30" rx="6"/>
<text class="ka-fsmall" x="56" y="270" style="fill: var(--ka-onfill)">任务档位</text>
<text class="ka-fsmall" x="320" y="270" style="fill: var(--ka-onfill)">榜上还剩多少分</text>
<text class="ka-fsmall" x="600" y="270" style="fill: var(--ka-onfill)">选型动作</text>
<text class="ka-ftext" x="56" y="310">基础课（中小学、大学）</text>
<text class="ka-ftext" x="320" y="310" style="fill: var(--ka-onfill)">98.2%　已饱和</text>
<text class="ka-fsmall" x="600" y="310" style="fill: var(--ka-onfill)">拼每任务成本与延迟，不拼分</text>
<line x1="40" y1="330" x2="860" y2="330" stroke="var(--ka-green)" stroke-width="1" opacity="0.35"/>
<text class="ka-ftext" x="56" y="360">高阶（奥赛、博士级）</text>
<text class="ka-ftext" x="320" y="360" style="fill: var(--ka-onfill)">89.5%　可用</text>
<text class="ka-fsmall" x="600" y="360" style="fill: var(--ka-onfill)">选强模型，算上重试的账</text>
<line x1="40" y1="380" x2="860" y2="380" stroke="var(--ka-green)" stroke-width="1" opacity="0.35"/>
<text class="ka-ftext" x="56" y="410">科研级（证明、机理推导）</text>
<text class="ka-ftext" x="320" y="410" style="fill: var(--ka-onfill)">54.8%　瓶颈</text>
<text class="ka-fsmall" x="600" y="410" style="fill: var(--ka-onfill)">留人工复核位，不当自动交付</text>
<line x1="40" y1="430" x2="860" y2="430" stroke="var(--ka-green)" stroke-width="1" opacity="0.35"/>
<text class="ka-ftext" x="56" y="460">前沿探索（原创理论）</text>
<text class="ka-ftext" x="320" y="460" style="fill: var(--ka-onfill)">3%　基本不行</text>
<text class="ka-fsmall" x="600" y="460" style="fill: var(--ka-onfill)">只当线索，不排进流程</text>
<line x1="300" y1="250" x2="300" y2="480" stroke="var(--ka-green)" stroke-width="1" opacity="0.3" stroke-dasharray="4 4"/>
<line x1="580" y1="250" x2="580" y2="480" stroke="var(--ka-green)" stroke-width="1" opacity="0.3" stroke-dasharray="4 4"/>
<text class="ka-fsmall" x="40" y="500" style="fill: var(--ka-onfill)">同一套题，越往下越空：分层的意义是知道自己站在哪一格</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="522" width="860" height="132" rx="12"/>
<text class="ka-fnum" x="40" y="554" style="fill: var(--ka-amber)">03 选型是持续动作，不是一次性下单</text>
<rect x="40" y="576" width="6" height="6" rx="2" fill="var(--ka-amber)"/>
<text class="ka-fsmall" x="58" y="584" style="fill: var(--ka-onfill)">开放权重拿 78% 的 token，近 3/4 花费仍归闭源——换型不按份额走</text>
<rect x="40" y="602" width="6" height="6" rx="2" fill="var(--ka-amber)"/>
<text class="ka-fsmall" x="58" y="610" style="fill: var(--ka-onfill)">最老的活跃团队里，只有 1/20 仍以最初选的模型为主力</text>
<rect x="40" y="628" width="6" height="6" rx="2" fill="var(--ka-amber)"/>
<text class="ka-fsmall" x="58" y="636" style="fill: var(--ka-onfill)">开放权重与闭源前沿差 4—7 个月：今天的第一名只是快照</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="670" width="860" height="100" rx="12"/>
<text class="ka-fnum" x="40" y="700" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="726" style="fill: var(--ka-onfill)">拿总分下单 → 在饱和档继续为分付钱</text>
<text class="ka-fsmall" x="470" y="726" style="fill: var(--ka-onfill)">榜单通用 → 看不见自己落在瓶颈档</text>
<text class="ka-fsmall" x="56" y="754" style="fill: var(--ka-onfill)">一次选终身 → 同分更便宜时没有退路</text>
<text class="ka-fsmall" x="470" y="754" style="fill: var(--ka-onfill)">开源即便宜 → 漏算运维与峰值排队</text>
<text class="ka-ftext" x="40" y="796" style="fill: var(--ka-muted)">先把任务对到档位上，再在档位内比价格</text>
    </svg>
    <div class="ka-fcap">图注：01 说明榜单这个尺子混了哪些东西，02 是四档任务各自的分数与选型动作，03 是「选完还要换」的三条证据，04 是常被混起来的四种说法；整幅讲的是「先对档位再比价」，不是模型清单。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>总分回答不了「我这一档够不够」</h2>
  <p class="ka-art-note">总分是各档加权出来的平均数，题库配比一变名次就翻；它测的是「平均而言」，而你的任务只落在某一档。同一档里价格能差近九倍，说明分数表里根本没有成本这一列，也没有返工次数。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>四档的动作差别，来自剩下的分怎么花</h2>
  <p class="ka-art-note">饱和档拼的是每任务成本，可用档拼的是少返工，瓶颈档要留人工复核位，基本不行档只当线索。判断自己在哪档，用二三十道真实任务跑一遍，比看总分准得多；同一批题反复答错的位置，才是选型的依据。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>换型不按份额走</h2>
  <p class="ka-art-note">份额涨的是调用量，支出仍压在闭源；团队越多、任务越专，一个系统里同时用几个档位会成为常态。四到七个月的能力差意味着今天的第一名只是快照，所以提示词与评测集要和厂商解耦，换回来才有路。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读的代价</h2>
  <p class="ka-art-note">拿总分下单，会在已经饱和的档位继续为分数付钱；以为榜单通用，就看不见自己的任务其实落在瓶颈档；一次选终身，半年后同分更便宜时没有退路；以为开源即便宜，常漏算运维与峰值时的排队。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.cnr.cn/jrpd/mxdj/20261209/t20261209_527898543.shtml" target="_blank" rel="noopener">央广网 2026-12-09</a>（中国信通院「方升」12 月评测：30 余模型、132 次评估、分档成绩）；<a href="https://news.qq.com/rain/a/20261210A07J0K00" target="_blank" rel="noopener">腾讯新闻 2026-12-10</a>（方升综合榜分数与代码能力专项，聚合转述）；<a href="https://www.secrss.com/articles/96390" target="_blank" rel="noopener">安全内参 2026-12-08</a>（英国 AISI：开放权重与闭源前沿的 4—7 个月差距）；<a href="https://news.integuide.com/releases" target="_blank" rel="noopener">AI releases 价目页</a>（公开发布当日的每百万 token 价格）。Vercel《The State of Production AI in 2026》的份额与支出数字为聚合转述，原文未直接核验。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d1/model-selection/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">模型选型与能力边界</div></a>
    <a class="next" href="learn/d1/llm-landscape/llm-what-it-is/" data-no-popover="true"><div class="kn">先看全景 →</div><div class="kt">大模型在应用里占哪一格</div></a>
  </nav>
</div>
