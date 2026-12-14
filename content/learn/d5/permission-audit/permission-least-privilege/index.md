---
title: 最小权限：agent 的权限按任务开，也按任务收
publish: true
description: 一张图看懂最小权限怎么落到 agent 身份上：权限对象不是人而是这一次任务，从身份归属、资源范围到时效转授三层同心收窄；固定窄角色与按任务临时签发两条路线各有代价，四组误读都出在把边界放错了层。
---

<div class="ai-learn ka-view ka-view--article">
  <div class="ka-kp-crumb"><span>知识星图</span> / <span>D5 AI 治理与安全</span> / <span>权限、人工审批与动作审计</span> / <span>知识文章</span></div>
  <div class="ka-art-head">
    <div class="tagrow">
      <span class="ka-tag" style="--ka-dc: var(--ka-rot)">D5-03 · 权限、人工审批与动作审计</span>
      <span class="ka-tag plain">知识文章</span>
      <span class="ka-tag plain">更新 2026-12-15</span>
    </div>
    <h1>最小权限：agent 的权限按任务开，也按任务收</h1>
    <p class="ka-art-lede">给 agent 配权限时，最常见的省事做法是直接借一个人的账号，或者给它一个权限很大的服务账号。两种做法都把「权限属于账号」当成了默认，但 agent 要的其实是「这一次任务需要的那一点」，任务结束就该收回。最小权限因此不是把权限调小一号，而是换一个发放对象——任务专属身份，再按三层逐层收窄。</p>
  </div>
  <div class="ka-figcard ka-figcard--zoom" data-zoom="1">
    <div class="fhead"><i class="sig"></i>一图总览 · 从身份到范围再到时效，三层同心收窄<span class="zhint">点图放大</span></div>
    <svg class="ka-ov" viewBox="0 0 900 890" role="img" aria-label="最小权限总览：01 借用户账号与任务专属身份对照；02 身份归属、资源范围、时效转授三层同心嵌套框；03 静态最小角色与按任务临时签发两条路线及代价；04 四组误读；底部结论是权限不是开一次管到底，是每次任务重新开一次">
<rect class="ka-fblock ka-fz-cyan" x="20" y="44" width="860" height="146" rx="12"/>
<text class="ka-fnum" x="40" y="74" style="fill: var(--ka-cyan)">01 为什么权限不能借人的账号</text>
<rect class="ka-fblock" x="40" y="88" width="400" height="68" rx="8"/>
<rect x="41" y="98" width="4" height="48" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="58" y="112">借用户的账号</text>
<text class="ka-fsmall" x="58" y="140" style="fill: var(--ka-onfill)">权限=这个人能做的一切，动作分不清是谁做的</text>
<rect class="ka-fblock" x="460" y="88" width="400" height="68" rx="8"/>
<rect x="461" y="98" width="4" height="48" rx="2" fill="var(--ka-cyan)"/>
<text class="ka-ftext" x="478" y="112">给 agent 一个任务专属身份</text>
<text class="ka-fsmall" x="478" y="140" style="fill: var(--ka-onfill)">只开这次要用的口子，用完即收、每条动作有名字</text>
<text class="ka-fsmall" x="40" y="176" style="fill: var(--ka-onfill)">借账号省事，但出事后分不清是谁做的；专属身份，才谈得上按动作追责</text>
<rect class="ka-fblock ka-fz-green" x="20" y="204" width="860" height="306" rx="12"/>
<text class="ka-fnum" x="40" y="234" style="fill: var(--ka-green)">02 三层收窄：身份归属、资源范围、时效转授</text>
<rect class="ka-fblock" x="44" y="248" width="812" height="236" rx="12"/>
<text class="ka-ftitle" x="64" y="278">外层 · 身份归属：谁在做</text>
<text class="ka-fsmall" x="64" y="302" style="fill: var(--ka-onfill)">用自己的 agent 身份，不借人的账号，也不共用一个大服务账号</text>
<rect class="ka-fblock" x="88" y="316" width="724" height="150" rx="10"/>
<text class="ka-ftitle" x="108" y="346">中层 · 资源范围：能碰什么</text>
<text class="ka-fsmall" x="108" y="370" style="fill: var(--ka-onfill)">限定到这次任务的文件、字段与动作：先只读或副本，写入单开</text>
<rect class="ka-fblock" x="136" y="384" width="628" height="68" rx="8"/>
<text class="ka-ftitle" x="156" y="412">内层 · 时效与转授：用多久</text>
<text class="ka-fsmall" x="156" y="436" style="fill: var(--ka-onfill)">单次任务或短时令牌，到期自动收回，不再转授给别的工具</text>
<text class="ka-fsmall" x="40" y="502" style="fill: var(--ka-onfill)">每收窄一层，出事的半径就少一圈：只沾这一层真正能碰到的东西</text>
<rect class="ka-fblock ka-fz-amber" x="20" y="526" width="860" height="160" rx="12"/>
<text class="ka-fnum" x="40" y="556" style="fill: var(--ka-amber)">03 两条发法：固定窄角色，还是按任务签发</text>
<rect class="ka-fblock" x="40" y="568" width="400" height="86" rx="8"/>
<rect x="41" y="578" width="4" height="66" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftitle" x="58" y="596">① 静态最小角色</text>
<text class="ka-fsmall" x="58" y="622" style="fill: var(--ka-onfill)">固定一套窄角色，加权限要走变更</text>
<text class="ka-fsmall" x="58" y="642" style="fill: var(--ka-onfill)">弱点：任务一杂就慢慢加宽成大户</text>
<rect class="ka-fblock" x="460" y="568" width="400" height="86" rx="8"/>
<rect x="461" y="578" width="4" height="66" rx="2" fill="var(--ka-amber)"/>
<text class="ka-ftitle" x="478" y="596">② 按任务临时签发</text>
<text class="ka-fsmall" x="478" y="622" style="fill: var(--ka-onfill)">一次任务一张短时凭证，做完即收</text>
<text class="ka-fsmall" x="478" y="642" style="fill: var(--ka-onfill)">弱点：签发、回收与对账都要有人兜底</text>
<text class="ka-fsmall" x="40" y="676" style="fill: var(--ka-onfill)">两条常叠用：一套固定窄底座，再接按任务签发的临时权限</text>
<rect class="ka-fblock ka-fz-violet" x="20" y="702" width="860" height="136" rx="12"/>
<text class="ka-fnum" x="40" y="732" style="fill: var(--ka-violet)">04 四组误读</text>
<text class="ka-fsmall" x="56" y="758" style="fill: var(--ka-onfill)">最小权限就是只读 → 只读也能泄密、能外发数据</text>
<text class="ka-fsmall" x="470" y="758" style="fill: var(--ka-onfill)">用户点头就够了 → 还得应用与数据方放行</text>
<text class="ka-fsmall" x="56" y="790" style="fill: var(--ka-onfill)">给一个服务账号 → 动作分不清是谁做的</text>
<text class="ka-fsmall" x="470" y="790" style="fill: var(--ka-onfill)">权限写进提示词就行 → 提示词不是边界，网关才是</text>
<text class="ka-ftext" x="40" y="868" style="fill: var(--ka-muted)">权限不是开一次管到底，是每次任务重新开一次</text>
    </svg>
    <div class="ka-fcap">图注：01 是权限发放对象的两种做法，02 是从身份到范围再到时效的三层同心收窄，03 是固定窄角色与按任务签发两条路线的取舍，04 是常被混起来的四种说法；整幅讲的是「权限按任务开、也按任务收」，不是要不要开只读。</div>
  </div>
  <h2 class="ka-art-h2"><span class="pk">01</span>权限借谁的，决定出了事能不能追到人</h2>
  <p class="ka-art-note">借人的账号，agent 的每一步都记在这个人名下，出事分不清是员工还是它做的，收回还得动人。共享服务账号更省事，却让所有任务挤在同一个名字下，连是谁做的都答不出。先给任务一个自己的身份，再谈收窄。</p>
  <h2 class="ka-art-h2"><span class="pk">02</span>三个维度是嵌套的：身份、范围、时效</h2>
  <p class="ka-art-note">只收窄范围不收时效，权限会沉淀成永久钥匙；只收时效不收范围，一次会话里照样碰得到不该碰的。身份不独立时，范围与时效收得再紧也挂不到责任人头上。三层是包含关系：外层不绑定，里层的窄框就只是摆设。</p>
  <h2 class="ka-art-h2"><span class="pk">03</span>两条发法：固定窄角色，按任务临时签发</h2>
  <p class="ka-art-note">固定窄角色好审计、好交接，但任务种类一多就有人不断申请加宽，半年后成了大户；按任务临时签发范围跟着任务走，代价是签发、到期回收与对账都要有人兜底，旧令牌没人清一样是敞口。</p>
  <h2 class="ka-art-h2"><span class="pk">04</span>四组误读，都把边界放错了层</h2>
  <p class="ka-art-note">只读不等于安全，读本身就能把数据带走；用户点头也不等于通行证，应用与数据方还有拒绝权；服务账号省事却让动作没了归属；权限写进提示词，模型被说服就失效。边界得落在 harness 或网关的强制层里。</p>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.cls.cn/detail/2561216" target="_blank" rel="noopener">科创板日报 2026-12-14</a>（豆包手机助手 12-14 22 时下线系统级智能体服务，涉努比亚 M153 与 NaviX Ultra；SAEP 协议 10-14 公示结束后公布 155 款拒绝操作应用：腾讯系 66、阿里系 23、快手系 14、美团系 11；10-21 主动限制金融类应用操作）；<a href="https://www.nfnews.com/content/0oxwL51k6L.html" target="_blank" rel="noopener">南方+ 2026-12-14</a>（下线公告与用户补偿方案）；澎湃新闻与时代财经 12-14 报道（应用方顾虑、责任划分未厘清，原文反爬未直接核验）；EY《Trust in Agentic AI》调查与印度 RBI《模型风险管理监管原则指引 2026》数字沿用 2026-12-06 / 12-14 已核对记录，均于 2026-12-15 复核链接可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d5/permission-audit/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">权限、人工审批与动作审计</div></a>
    <a class="next" href="learn/d3/skills/skill-sandbox/" data-no-popover="true"><div class="kn">对照 →</div><div class="kt">能力沙箱：把权限边界装进封装</div></a>
  </nav>
</div>
