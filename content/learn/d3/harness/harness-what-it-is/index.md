---
title: Harness 工程：模型之外那层，决定它能不能干活
publish: true
description: Harness 是夹在模型和真实环境之间的那层软件：装配上下文、执行工具、写回结果、管权限与重试。模型只会预测下一个 token，把它变成能干活的智能体，靠的是这一层。判断要不要投入，看任务有多长、错一次多贵。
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
    <p class="ka-art-lede">Agent = 模型 + Harness，模型只占一小半。剩下那半是什么、能造多厚，决定它能不能把活干完。</p>
  </div>
  <h2 class="ka-art-h2">01 它补的是模型做不到的那一段</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 1 · 它站在模型和真实环境之间</div>
    <svg class="fig-w" viewBox="0 0 640 376" role="img" aria-label="Harness 的位置：模型只会读输入预测输出；Harness 负责装配上下文、执行工具、把结果写回，并管权限与重试；真实环境是文件、终端、接口与数据库。结论是 Agent 等于模型加 Harness">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">定位：模型和真实环境之间</text>
      <rect class="ka-fblock" x="16" y="40" width="608" height="72" rx="9"/>
      <text class="ka-ftitle" x="36" y="70">模型</text>
      <text class="ka-ftext" x="150" y="70">读输入、预测输出；会推理，不会执行</text>
      <text class="ka-fsmall" x="36" y="96">它只看得见这一次被喂进来的东西</text>
      <rect class="ka-fblock" x="16" y="124" width="608" height="96" rx="9"/>
      <text class="ka-ftitle" x="36" y="154" style="fill: var(--ka-cyan)">Harness</text>
      <text class="ka-ftext" x="150" y="154">装配上下文 · 执行工具 · 把结果写回</text>
      <text class="ka-fsmall" x="36" y="182">权限、重试、中断、记录，全在这一层</text>
      <text class="ka-fsmall" x="36" y="206">它决定模型每一步能看见什么、能做什么</text>
      <rect class="ka-fblock" x="16" y="232" width="608" height="76" rx="9"/>
      <text class="ka-ftitle" x="36" y="262">真实环境</text>
      <text class="ka-ftext" x="150" y="262">文件 · 终端 · 接口 · 数据库</text>
      <text class="ka-fsmall" x="36" y="290">动作落在这里，结果原路回到上面</text>
      <rect class="ka-fblock" x="16" y="320" width="608" height="48" rx="10"/>
      <text class="ka-fsay" x="36" y="350">Agent = 模型 + Harness</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 512" role="img" aria-label="Harness 的位置：模型只会读输入预测输出；Harness 负责装配上下文、执行工具、写回结果并管权限与重试；真实环境是文件、终端与接口。结论是 Agent 等于模型加 Harness">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">定位：模型和真实环境之间</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="104" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">01 模型</text>
      <text class="ka-ftitle" x="32" y="104">会推理，不会执行</text>
      <text class="ka-ftext" x="32" y="130">只看得见被喂进来的东西</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="132" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-amber)">02 Harness</text>
      <text class="ka-ftitle" x="32" y="232">装配 · 执行 · 写回</text>
      <text class="ka-ftext" x="32" y="258">权限与重试也在这层</text>
      <text class="ka-ftext" x="32" y="284">失败由它决定下一步</text>
      <path d="M169 304l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="320" width="332" height="104" rx="9"/>
      <text class="ka-fnum" x="32" y="348" style="fill: var(--ka-cyan)">03 真实环境</text>
      <text class="ka-ftitle" x="32" y="384">文件 · 终端 · 接口</text>
      <text class="ka-ftext" x="32" y="410">动作落地，结果回传</text>
      <rect class="ka-fblock" x="14" y="444" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="472">Agent = 模型 + Harness</text>
      <text class="ka-ftext" x="32" y="494">外面那层决定它能不能干活</text>
    </svg>
    <div class="ka-fcap">图注：模型、Harness、真实环境依次排列；中间那层负责把意图翻译成动作，再把动作的结果翻译回输入，顺带留住权限、重试与记录。</div>
  </div>
  <div class="ka-art-note">
    <p>模型只会做一件事：读一段输入，预测下一段输出。它打不开文件、跑不了命令，也不知道上一步成没成。Harness 夹在中间：装配这一步该看的输入，把意图变成动作，再把结果写回，失败时决定重试还是停。</p>
    <p>同一个模型，换一套外面的架子，表现能差出一大截。</p>
  </div>
  <h2 class="ka-art-h2">02 三件事，被拆成三次搬家</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 2 · 从一句话，搬到一个窗口，再搬到一整套机制</div>
    <svg class="fig-w" viewBox="0 0 640 272" role="img" aria-label="三段演进：提示词工程管单轮输入怎么写；上下文工程管每一步该看到哪些信息；Harness 工程管整套系统怎么运转。问题从一句话长成一整套机制">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">三次搬家：问题一层层变大</text>
      <rect class="ka-fblock" x="16" y="40" width="176" height="156" rx="9"/>
      <text class="ka-fnum" x="32" y="70" style="fill: var(--ka-cyan)">01 提示词</text>
      <text class="ka-ftitle" x="32" y="106">怎么说</text>
      <text class="ka-fsmall" x="32" y="140">把一句话写清楚</text>
      <text class="ka-fsmall" x="32" y="162">单轮的输入优化</text>
      <path d="M198 114h18" stroke="var(--ka-cyan)" stroke-width="2" opacity="0.45"/>
      <path d="M216 108l12 6-12 6z" fill="var(--ka-cyan)" opacity="0.7"/>
      <rect class="ka-fblock" x="232" y="40" width="176" height="156" rx="9"/>
      <text class="ka-fnum" x="248" y="70" style="fill: var(--ka-cyan)">02 上下文</text>
      <text class="ka-ftitle" x="248" y="106">看到什么</text>
      <text class="ka-fsmall" x="248" y="140">每步筛、压、排序</text>
      <text class="ka-fsmall" x="248" y="162">窗口装不下怎么办</text>
      <path d="M414 114h18" stroke="var(--ka-cyan)" stroke-width="2" opacity="0.45"/>
      <path d="M432 108l12 6-12 6z" fill="var(--ka-cyan)" opacity="0.7"/>
      <rect class="ka-fblock" x="448" y="40" width="176" height="156" rx="9"/>
      <text class="ka-fnum" x="464" y="70" style="fill: var(--ka-amber)">03 Harness</text>
      <text class="ka-ftitle" x="464" y="106">怎么运转</text>
      <text class="ka-fsmall" x="464" y="140">工具、权限、验证</text>
      <text class="ka-fsmall" x="464" y="162">失败与恢复谁管</text>
      <rect class="ka-fblock" x="16" y="212" width="608" height="48" rx="10"/>
      <text class="ka-fsay" x="36" y="242">问题从一句话，长到一整套机制</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 484" role="img" aria-label="三段演进：提示词工程管单轮输入怎么写；上下文工程管每一步该看到哪些信息；Harness 工程管整套系统怎么运转。问题从一句话长成一整套机制">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">三次搬家</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="104" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">01 提示词</text>
      <text class="ka-ftitle" x="32" y="104">这次该怎么说</text>
      <text class="ka-ftext" x="32" y="130">单轮的输入优化</text>
      <path d="M169 154l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="168" width="332" height="104" rx="9"/>
      <text class="ka-fnum" x="32" y="196" style="fill: var(--ka-cyan)">02 上下文</text>
      <text class="ka-ftitle" x="32" y="232">这一步看到什么</text>
      <text class="ka-ftext" x="32" y="258">筛选、压缩、排序</text>
      <path d="M169 282l6 12 6-12z" fill="var(--ka-cyan)" opacity="0.6"/>
      <rect class="ka-fblock" x="14" y="296" width="332" height="104" rx="9"/>
      <text class="ka-fnum" x="32" y="324" style="fill: var(--ka-amber)">03 Harness</text>
      <text class="ka-ftitle" x="32" y="360">整套怎么运转</text>
      <text class="ka-ftext" x="32" y="386">工具、权限、验证</text>
      <rect class="ka-fblock" x="14" y="412" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="440">问题从一句话</text>
      <text class="ka-ftext" x="32" y="462">长到一整套机制</text>
    </svg>
    <div class="ka-fcap">图注：提示词、上下文、Harness 依次接管更大的范围；名字一直在换，被搬走的东西很稳定。</div>
  </div>
  <div class="ka-art-note">
    <p>先是提示词工程，管「这次该怎么说」；再是上下文工程，管「每一步该看到什么」；到 harness 工程，问题变成「整套系统怎么运转」——工具怎么接、权限谁批、结果怎么验。</p>
  </div>
  <h2 class="ka-art-h2">03 三条造法，厚薄不同</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 3 · 三种厚薄，对应三种任务</div>
    <svg class="fig-w" viewBox="0 0 640 372" role="img" aria-label="三条造法：薄壳是一个循环加几个工具，规划交给模型；分层编排把启动、主循环、工具运行时分开；模型内生把循环控制训练进模型。厚薄没有优劣，看任务多长、错一次多贵">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">三条造法：从薄到厚</text>
      <rect class="ka-fblock" x="16" y="40" width="608" height="80" rx="9"/>
      <text class="ka-fnum" x="36" y="68" style="fill: var(--ka-cyan)">路线 01 · 薄壳</text>
      <text class="ka-ftext" x="36" y="98">一个循环加几个工具，规划全交给模型；好调试，长任务容易走偏</text>
      <rect class="ka-fblock" x="16" y="128" width="608" height="80" rx="9"/>
      <text class="ka-fnum" x="36" y="156" style="fill: var(--ka-cyan)">路线 02 · 分层编排</text>
      <text class="ka-ftext" x="36" y="186">启动、主循环、工具运行时各管一段；稳，但要维护层与层之间的规则</text>
      <rect class="ka-fblock" x="16" y="216" width="608" height="80" rx="9"/>
      <text class="ka-fnum" x="36" y="244" style="fill: var(--ka-cyan)">路线 03 · 模型内生</text>
      <text class="ka-ftext" x="36" y="274">把循环控制训进模型；外挂层越用越薄，权限与记录仍在外面</text>
      <rect class="ka-fblock" x="16" y="312" width="608" height="48" rx="10"/>
      <text class="ka-fsay" x="36" y="342">厚薄没有优劣，看任务多长、错一次多贵</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 484" role="img" aria-label="三条造法：薄壳是一个循环加几个工具；分层编排把启动、主循环、工具运行时分开；模型内生把循环控制训练进模型。厚薄没有优劣，看任务多长、错一次多贵">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">三条造法</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="104" rx="9"/>
      <text class="ka-fnum" x="32" y="68" style="fill: var(--ka-cyan)">路线 01 · 薄壳</text>
      <text class="ka-ftitle" x="32" y="104">一个循环加几个工具</text>
      <text class="ka-ftext" x="32" y="130">长任务容易走偏</text>
      <rect class="ka-fblock" x="14" y="156" width="332" height="104" rx="9"/>
      <text class="ka-fnum" x="32" y="184" style="fill: var(--ka-cyan)">路线 02 · 分层编排</text>
      <text class="ka-ftitle" x="32" y="220">启动、循环、工具分开</text>
      <text class="ka-ftext" x="32" y="246">稳，但要维护层间规则</text>
      <rect class="ka-fblock" x="14" y="272" width="332" height="104" rx="9"/>
      <text class="ka-fnum" x="32" y="300" style="fill: var(--ka-cyan)">路线 03 · 模型内生</text>
      <text class="ka-ftitle" x="32" y="336">循环控制训进模型</text>
      <text class="ka-ftext" x="32" y="362">外挂层越用越薄</text>
      <rect class="ka-fblock" x="14" y="388" width="332" height="60" rx="10"/>
      <text class="ka-fsay" x="32" y="416">厚薄没有优劣</text>
      <text class="ka-ftext" x="32" y="438">看任务多长、错一次多贵</text>
    </svg>
    <div class="ka-fcap">图注：薄壳、分层编排、模型内生依次排开；越往后系统越重、也越稳，代价是维护面变大。</div>
  </div>
  <div class="ka-art-note">
    <p>薄壳是一个循环加几个工具，好调试，长任务容易走偏。分层编排让启动、主循环、工具运行时各管一段，稳，但要维护层间规则。模型内生把循环控制训进模型，外挂层越用越薄。</p>
  </div>
  <h2 class="ka-art-h2">04 边界与三组误读</h2>
  <div class="ka-figcard">
    <div class="fhead"><i class="sig"></i>图 4 · 三组误读与实际</div>
    <svg class="fig-w" viewBox="0 0 640 356" role="img" aria-label="三组误读：以为换更大模型就够了，实际同一模型换掉外面那层榜单位置能挪一大截；以为工具越多越强，实际可选动作越多选错机会越多；以为这层会一直是外挂，实际一部分正被训进模型但权限与审计仍在外面">
      <text class="ka-fnum" x="16" y="26" style="fill: var(--ka-amber)">三组误读</text>
      <rect class="ka-fblock" x="16" y="40" width="608" height="76" rx="9"/>
      <text class="ka-fsmall" x="36" y="66" style="fill: var(--ka-rose)">以为：换更大的模型就够了</text>
      <text class="ka-ftext" x="36" y="96">实际：同一个模型换掉外面那层，榜单位置能挪一大截</text>
      <rect class="ka-fblock" x="16" y="124" width="608" height="76" rx="9"/>
      <text class="ka-fsmall" x="36" y="150" style="fill: var(--ka-rose)">以为：工具越多越强</text>
      <text class="ka-ftext" x="36" y="180">实际：可选动作越多，选错的机会也跟着涨</text>
      <rect class="ka-fblock" x="16" y="208" width="608" height="76" rx="9"/>
      <text class="ka-fsmall" x="36" y="234" style="fill: var(--ka-rose)">以为：这层会一直是外挂</text>
      <text class="ka-ftext" x="36" y="264">实际：一部分正被训进模型，权限与审计短期搬不进去</text>
      <rect class="ka-fblock" x="16" y="300" width="608" height="44" rx="10"/>
      <text class="ka-fsay" x="36" y="328">三个误读的共同点：把系统问题当成模型问题</text>
    </svg>
    <svg class="fig-n" viewBox="0 0 360 484" role="img" aria-label="三组误读：以为换更大模型就够了，实际同一模型换掉外面那层榜单位置能挪一大截；以为工具越多越强，实际可选动作越多选错机会越多；以为这层会一直是外挂，实际一部分正被训进模型但权限与审计仍在外面">
      <text class="ka-fnum" x="14" y="28" style="fill: var(--ka-amber)">三组误读</text>
      <rect class="ka-fblock" x="14" y="40" width="332" height="104" rx="9"/>
      <text class="ka-fsmall" x="32" y="70" style="fill: var(--ka-rose)">以为：换更大模型就够了</text>
      <text class="ka-ftitle" x="32" y="104">同一模型换外面那层</text>
      <text class="ka-ftext" x="32" y="130">榜单位置能挪一大截</text>
      <rect class="ka-fblock" x="14" y="156" width="332" height="104" rx="9"/>
      <text class="ka-fsmall" x="32" y="186" style="fill: var(--ka-rose)">以为：工具越多越强</text>
      <text class="ka-ftitle" x="32" y="220">可选动作越多</text>
      <text class="ka-ftext" x="32" y="246">选错的机会也跟着涨</text>
      <rect class="ka-fblock" x="14" y="272" width="332" height="104" rx="9"/>
      <text class="ka-fsmall" x="32" y="302" style="fill: var(--ka-rose)">以为：这层一直是外挂</text>
      <text class="ka-ftitle" x="32" y="336">一部分正被训进模型</text>
      <text class="ka-ftext" x="32" y="362">权限与审计仍在外面</text>
      <rect class="ka-fblock" x="14" y="388" width="332" height="72" rx="10"/>
      <text class="ka-fsay" x="32" y="416">共同点：把系统问题</text>
      <text class="ka-ftext" x="32" y="440">当成模型问题</text>
    </svg>
    <div class="ka-fcap">图注：三组误读依次排开，每一组的实际都在同一侧——问题出在系统层，不在参数规模。</div>
  </div>
  <div class="ka-art-note">
    <p>它也不是框架：框架帮你搭起来，harness 是搭好之后真正跑起来的那套控制。提示词只是它装配上下文时最小的一个动作。</p>
    <p>它还在往模型里搬。今天的规划与纠错，明天可能一半进了权重；但靠近业务流程、权限与审计的那层，短期搬不进去。</p>
  </div>
  <div class="ka-art-src">
    <p>来源：<a href="https://www.kepuchina.cn/article/articleinfo?ar_id=761511&amp;business_type=100" target="_blank" rel="noopener">科普中国 · 智能体运行框架</a>（定义与职责边界）；<a href="https://www.anthropic.com/engineering" target="_blank" rel="noopener">Anthropic Engineering</a>（规划与执行分离的实践）；<a href="https://blog.langchain.com" target="_blank" rel="noopener">LangChain Blog</a>（不改模型只改 harness 的对照实践）。均于 2026-12-03 核验可访问。</p>
  </div>
  <nav class="ka-kp-nav">
    <a class="prev" href="learn/d3/harness/" data-no-popover="true"><div class="kn">← 返回主题</div><div class="kt">智能体架构与执行循环</div></a>
    <a class="next" href="learn/d3/agent-modes/" data-no-popover="true"><div class="kn">相关 →</div><div class="kt">智能体运行时：控制权的旋钮</div></a>
  </nav>
</div>
