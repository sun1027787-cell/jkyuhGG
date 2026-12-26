<h1>技术方案评审模板：背景、方案、取舍与风险</h1>
<p>技术方案评审最怕两种场面。一种是人到齐了，材料只有几张架构图，大家从“这个服务要不要拆”开始吵，两小时没结论。另一种是文档写得很厚，背景、目标、方案、风险全都有，读完还是不知道要决定什么。模板解决不了所有问题，能把讨论按到事实、边界和代价上，已经值回票价。</p>
<p>这份模板不追求字段齐全。它更像一张检查表，逼着方案负责人把“为什么做、做到哪、怎么做、放弃什么、坏了怎么办”写清楚。评审会围着这几件事问，别让 PPT 动画和名词堆砌抢走注意力。架构决策记录强调保存决策时的上下文和约束，不是事后补项目流水账。<a href="https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions">Documenting Architecture Decisions</a></p>
<h2>模板骨架</h2>
<p>先把骨架放出来。字段可以按团队情况删减，下面这些尽量保留。删掉“风险”或“取舍”的模板，评审很容易变成方案宣讲。</p>
<pre><code class="language-markdown"># 技术方案评审：&lt;标题&gt;

- 状态：草稿 / 评审中 / 已批准 / 已拒绝 / 已废弃
- 决策人：
- 方案负责人：
- 评审人：
- 评审日期：
- 关联需求 / 工单：
- 关联 ADR：

 1. 背景

 1.1 现状
 1.2 触发事件
 1.3 数据与证据
 1.4 影响范围
 1.5 不解决会怎样

 2. 目标与非目标

 2.1 目标
 2.2 非目标
 2.3 成功标准
 2.4 约束

 3. 方案

 3.1 方案摘要
 3.2 请求链路与数据流
 3.3 系统边界与依赖
 3.4 接口与数据模型
 3.5 失败处理
 3.6 可观测性
 3.7 容量与成本
 3.8 发布、迁移与回滚

 4. 备选方案

 4.1 方案 A
 4.2 方案 B
 4.3 方案 C

 5. 取舍

| 维度 | 方案 A | 方案 B | 方案 C |
| --- | --- | --- | --- |
| 开发成本 |  |  |  |
| 运维复杂度 |  |  |  |
| 延迟 |  |  |  |
| 一致性 |  |  |  |
| 回滚难度 |  |  |  |
| 团队熟悉度 |  |  |  |
| 长期成本 |  |  |  |

 6. 风险

| 风险 | 概率 | 影响 | 触发条件 | 缓解措施 | 负责人 | 残余风险 |
| --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |

 7. 安全与合规

 8. 开放问题

 9. 评审结论

- 结论：批准 / 有条件批准 / 退回 / 需要补充材料
- 决策：
- 条件：
- 待办：
- 复查日期：
</code></pre>
<p>骨架看着普通，作用很直接。评审前，负责人按字段填。评审中，大家按字段追问。评审后，结论和待办落回文档。模板不是给领导看的装饰，是给下一次决策留证据。</p>
<h2>背景：别写编年史</h2>
<p>背景部分最容易写成项目编年史。 “2023 年系统上线，2024 年业务增长，2025 年要做重构。”这种句子没有信息量。评审人想知道的是当前状态哪里不对，谁受影响，证据是什么，为什么现在处理。</p>
<p>背景要写现状，不要写愿景。现状包括系统当前承担的业务量、调用链路、数据量、关键依赖、已知故障、人工操作、监控缺口。触发事件可以是故障、增长、合规要求、成本压力、客户投诉，也可以是一次容量评估。触发事件要和目标连起来，别把“老板说要做”单独当背景。</p>
<br><a href="https://2p2.4xieoy.cn/" target="_blank">https://2p2.4xieoy.cn/</a>
<br><a href="https://h78.7gzpoy.cn/" target="_blank">https://h78.7gzpoy.cn/</a>
<br><a href="https://24r.9zoytm.cn/" target="_blank">https://24r.9zoytm.cn/</a>
<br><a href="https://3x6.7gzpoy.cn/" target="_blank">https://3x6.7gzpoy.cn/</a>
<br><a href="https://3nv.9zoytm.cn/" target="_blank">https://3nv.9zoytm.cn/</a>
<br><a href="https://3it.4xieoy.cn/" target="_blank">https://3it.4xieoy.cn/</a>
<br><a href="https://2ps.7gzpoy.cn/" target="_blank">https://2ps.7gzpoy.cn/</a>
<br><a href="https://276.9zoytm.cn/" target="_blank">https://276.9zoytm.cn/</a>
<br><a href="https://3br.4xieoy.cn/" target="_blank">https://3br.4xieoy.cn/</a>
<br><a href="https://3i4.7gzpoy.cn/" target="_blank">https://3i4.7gzpoy.cn/</a>
<br><a href="https://3rg.9zoytm.cn/" target="_blank">https://3rg.9zoytm.cn/</a>
<br><a href="https://1l4.4xieoy.cn/" target="_blank">https://1l4.4xieoy.cn/</a>
<br><a href="https://4hu.7gzpoy.cn/" target="_blank">https://4hu.7gzpoy.cn/</a>
<br><a href="https://25f.9zoytm.cn/" target="_blank">https://25f.9zoytm.cn/</a>
<br><a href="https://2im.4xieoy.cn/" target="_blank">https://2im.4xieoy.cn/</a>
<br><a href="https://28d.7gzpoy.cn/" target="_blank">https://28d.7gzpoy.cn/</a>
<br><a href="https://3fn.9zoytm.cn/" target="_blank">https://3fn.9zoytm.cn/</a>
<br><a href="https://2ja.7gzpoy.cn/" target="_blank">https://2ja.7gzpoy.cn/</a>
<br><a href="https://2xp.9zoytm.cn/" target="_blank">https://2xp.9zoytm.cn/</a>
<br><a href="https://02u.9zoytm.cn/" target="_blank">https://02u.9zoytm.cn/</a>
<br><a href="https://2zq.4xieoy.cn/" target="_blank">https://2zq.4xieoy.cn/</a>
<br><a href="https://26n.7gzpoy.cn/" target="_blank">https://26n.7gzpoy.cn/</a>
<br><a href="https://0it.9zoytm.cn/" target="_blank">https://0it.9zoytm.cn/</a>
<br><a href="https://14r.4xieoy.cn/" target="_blank">https://14r.4xieoy.cn/</a>
<br><a href="https://273.9zoytm.cn/" target="_blank">https://273.9zoytm.cn/</a>
<br><a href="https://279.9zoytm.cn/" target="_blank">https://279.9zoytm.cn/</a>
<br><a href="https://3bg.7gzpoy.cn/" target="_blank">https://3bg.7gzpoy.cn/</a>
<br><a href="https://3gp.9zoytm.cn/" target="_blank">https://3gp.9zoytm.cn/</a>
<br><a href="https://0bo.4xieoy.cn/" target="_blank">https://0bo.4xieoy.cn/</a>
<br><a href="https://334.9zoytm.cn/" target="_blank">https://334.9zoytm.cn/</a>
<br><a href="https://2qu.4xieoy.cn/" target="_blank">https://2qu.4xieoy.cn/</a>
<br><a href="https://3cz.9zoytm.cn/" target="_blank">https://3cz.9zoytm.cn/</a>
<br><a href="https://3xb.9zoytm.cn/" target="_blank">https://3xb.9zoytm.cn/</a>
<br><a href="https://4ar.4xieoy.cn/" target="_blank">https://4ar.4xieoy.cn/</a>
<br><a href="https://3tt.9zoytm.cn/" target="_blank">https://3tt.9zoytm.cn/</a>
<br><a href="https://2xn.4xieoy.cn/" target="_blank">https://2xn.4xieoy.cn/</a>
<br><a href="https://38x.7gzpoy.cn/" target="_blank">https://38x.7gzpoy.cn/</a>
<br><a href="https://3s9.9zoytm.cn/" target="_blank">https://3s9.9zoytm.cn/</a>
<br><a href="https://2k8.4xieoy.cn/" target="_blank">https://2k8.4xieoy.cn/</a>
<br><a href="https://24e.9zoytm.cn/" target="_blank">https://24e.9zoytm.cn/</a>
<br><a href="https://2ah.4xieoy.cn/" target="_blank">https://2ah.4xieoy.cn/</a>
<br><a href="https://3ru.9zoytm.cn/" target="_blank">https://3ru.9zoytm.cn/</a>
<br><a href="https://2dt.4xieoy.cn/" target="_blank">https://2dt.4xieoy.cn/</a>
<br><a href="https://3go.4xieoy.cn/" target="_blank">https://3go.4xieoy.cn/</a>
<br><a href="https://2ur.9zoytm.cn/" target="_blank">https://2ur.9zoytm.cn/</a>
<br><a href="https://3a6.4xieoy.cn/" target="_blank">https://3a6.4xieoy.cn/</a>
<br><a href="https://25r.4xieoy.cn/" target="_blank">https://25r.4xieoy.cn/</a>
<br><a href="https://1l9.3oynmd.cn/" target="_blank">https://1l9.3oynmd.cn/</a>
<br><a href="https://293.9zoytm.cn/" target="_blank">https://293.9zoytm.cn/</a>
<br><a href="https://3kn.4xieoy.cn/" target="_blank">https://3kn.4xieoy.cn/</a>
<br><a href="https://36i.9zoytm.cn/" target="_blank">https://36i.9zoytm.cn/</a>
<br><a href="https://48p.4xieoy.cn/" target="_blank">https://48p.4xieoy.cn/</a>
<br><a href="https://070.3oynmd.cn/" target="_blank">https://070.3oynmd.cn/</a>
<br><a href="https://2qk.4xieoy.cn/" target="_blank">https://2qk.4xieoy.cn/</a>
<br><a href="https://3tq.4xieoy.cn/" target="_blank">https://3tq.4xieoy.cn/</a>
<br><a href="https://2ub.7gzpoy.cn/" target="_blank">https://2ub.7gzpoy.cn/</a>
<br><a href="https://2as.3oynmd.cn/" target="_blank">https://2as.3oynmd.cn/</a>
<br><a href="https://2w9.4xieoy.cn/" target="_blank">https://2w9.4xieoy.cn/</a>
<br><a href="https://38g.7gzpoy.cn/" target="_blank">https://38g.7gzpoy.cn/</a>
<br><a href="https://2gl.3oynmd.cn/" target="_blank">https://2gl.3oynmd.cn/</a>
<br><a href="https://27b.9oyxpb.cn/" target="_blank">https://27b.9oyxpb.cn/</a>
<br><a href="https://3jb.4xieoy.cn/" target="_blank">https://3jb.4xieoy.cn/</a>
<br><a href="https://1u1.3oynmd.cn/" target="_blank">https://1u1.3oynmd.cn/</a>
<br><a href="https://0s2.9oyxpb.cn/" target="_blank">https://0s2.9oyxpb.cn/</a>
<br><a href="https://29a.4xieoy.cn/" target="_blank">https://29a.4xieoy.cn/</a>
<br><a href="https://07r.3oynmd.cn/" target="_blank">https://07r.3oynmd.cn/</a>
<br><a href="https://2w1.9oyxpb.cn/" target="_blank">https://2w1.9oyxpb.cn/</a>
<br><a href="https://2w7.3oynmd.cn/" target="_blank">https://2w7.3oynmd.cn/</a>
<br><a href="https://0dt.9oyxpb.cn/" target="_blank">https://0dt.9oyxpb.cn/</a>
<br><a href="https://2ja.4xieoy.cn/" target="_blank">https://2ja.4xieoy.cn/</a>
<br><a href="https://2ag.9zoytm.cn/" target="_blank">https://2ag.9zoytm.cn/</a>
<br><a href="https://3ie.4xieoy.cn/" target="_blank">https://3ie.4xieoy.cn/</a>
<br><a href="https://0ag.3oynmd.cn/" target="_blank">https://0ag.3oynmd.cn/</a>
<br><a href="https://09j.9oyxpb.cn/" target="_blank">https://09j.9oyxpb.cn/</a>
<br><a href="https://2j6.4xieoy.cn/" target="_blank">https://2j6.4xieoy.cn/</a>
<br><a href="https://0zx.3oynmd.cn/" target="_blank">https://0zx.3oynmd.cn/</a>
<br><a href="https://3nm.4xieoy.cn/" target="_blank">https://3nm.4xieoy.cn/</a>
<br><a href="https://15c.3oynmd.cn/" target="_blank">https://15c.3oynmd.cn/</a>
<br><a href="https://11n.9oyxpb.cn/" target="_blank">https://11n.9oyxpb.cn/</a>
<br><a href="https://36t.3oynmd.cn/" target="_blank">https://36t.3oynmd.cn/</a>
<br><a href="https://0w2.9oyxpb.cn/" target="_blank">https://0w2.9oyxpb.cn/</a>
<br><a href="https://26q.9oyxpb.cn/" target="_blank">https://26q.9oyxpb.cn/</a>
<br><a href="https://2nw.9oyxpb.cn/" target="_blank">https://2nw.9oyxpb.cn/</a>
<br><a href="https://2au.3oynmd.cn/" target="_blank">https://2au.3oynmd.cn/</a>
<br><a href="https://369.9oyxpb.cn/" target="_blank">https://369.9oyxpb.cn/</a>
<br><a href="https://2xn.3oynmd.cn/" target="_blank">https://2xn.3oynmd.cn/</a>
<br><a href="https://2rs.9oyxpb.cn/" target="_blank">https://2rs.9oyxpb.cn/</a>
<br><a href="https://3ug.3oynmd.cn/" target="_blank">https://3ug.3oynmd.cn/</a>
<br><a href="https://2id.9oyxpb.cn/" target="_blank">https://2id.9oyxpb.cn/</a>
<br><a href="https://2dh.9oyxpb.cn/" target="_blank">https://2dh.9oyxpb.cn/</a>
<br><a href="https://www.4xieoy.cn/" target="_blank">https://www.4xieoy.cn/</a>
<br><a href="https://4kd.3oynmd.cn/" target="_blank">https://4kd.3oynmd.cn/</a>
<br><a href="https://4r.9oyxpb.cn/" target="_blank">https://4r.9oyxpb.cn/</a>
<br><a href="https://dy.3oynmd.cn/" target="_blank">https://dy.3oynmd.cn/</a>
<br><a href="https://go6.9zoytm.cn/" target="_blank">https://go6.9zoytm.cn/</a>
<br><a href="https://3cs.7gzpoy.cn/" target="_blank">https://3cs.7gzpoy.cn/</a>
<br><a href="https://3dx.4xieoy.cn/" target="_blank">https://3dx.4xieoy.cn/</a>
<br><a href="https://1vc.9zoytm.cn/" target="_blank">https://1vc.9zoytm.cn/</a>
<br><a href="https://w2o.4xieoy.cn/" target="_blank">https://w2o.4xieoy.cn/</a>
<br><a href="https://0zx.3oynmd.cn/" target="_blank">https://0zx.3oynmd.cn/</a>
<br><a href="https://28d.3oynmd.cn/" target="_blank">https://28d.3oynmd.cn/</a>
<br><a href="https://0rb.9oyxpb.cn/" target="_blank">https://0rb.9oyxpb.cn/</a>
<br><a href="https://2xq.9oyxpb.cn/" target="_blank">https://2xq.9oyxpb.cn/</a>
<br><a href="https://267.9oyxpb.cn/" target="_blank">https://267.9oyxpb.cn/</a>
<br><a href="https://24a.3oynmd.cn/" target="_blank">https://24a.3oynmd.cn/</a>
<br><a href="https://1i0.3oynmd.cn/" target="_blank">https://1i0.3oynmd.cn/</a>
<br><a href="https://www.3oynmd.cn/" target="_blank">https://www.3oynmd.cn/</a>
<br><a href="https://30j.9oyxpb.cn/" target="_blank">https://30j.9oyxpb.cn/</a>
<br><a href="https://9tb.9zoytm.cn/" target="_blank">https://9tb.9zoytm.cn/</a>
<br><a href="https://2hx.9zoytm.cn/" target="_blank">https://2hx.9zoytm.cn/</a>
<br><a href="https://1qo.9oyxpb.cn/" target="_blank">https://1qo.9oyxpb.cn/</a>
<br><a href="https://2he.9zoytm.cn/" target="_blank">https://2he.9zoytm.cn/</a>
<br><a href="https://0w2.9oyxpb.cn/" target="_blank">https://0w2.9oyxpb.cn/</a>
<br><a href="https://r84.9zoytm.cn/" target="_blank">https://r84.9zoytm.cn/</a>
<br><a href="https://2p2.4xieoy.cn/" target="_blank">https://2p2.4xieoy.cn/</a>
<br><a href="https://27b.9oyxpb.cn/" target="_blank">https://27b.9oyxpb.cn/</a>
<br><a href="https://4d6.3oynmd.cn/" target="_blank">https://4d6.3oynmd.cn/</a>
<br><a href="https://24z.3oynmd.cn/" target="_blank">https://24z.3oynmd.cn/</a>
<br><a href="https://2aw.9zoytm.cn/" target="_blank">https://2aw.9zoytm.cn/</a>
<br><a href="https://2nq.3oynmd.cn/" target="_blank">https://2nq.3oynmd.cn/</a>
<br><a href="https://2uy.9oyxpb.cn/" target="_blank">https://2uy.9oyxpb.cn/</a>
<br><a href="https://3dm.9zoytm.cn/" target="_blank">https://3dm.9zoytm.cn/</a>
<br><a href="https://3c5.9zoytm.cn/" target="_blank">https://3c5.9zoytm.cn/</a>
<br><a href="https://2yf.9zoytm.cn/" target="_blank">https://2yf.9zoytm.cn/</a>
<br><a href="https://km.9zoytm.cn/" target="_blank">https://km.9zoytm.cn/</a>
<br><a href="https://2ah.3oynmd.cn/" target="_blank">https://2ah.3oynmd.cn/</a>
<br><a href="https://2ie.9oyxpb.cn/" target="_blank">https://2ie.9oyxpb.cn/</a>
<br><a href="https://3h8.3oynmd.cn/" target="_blank">https://3h8.3oynmd.cn/</a>
<br><a href="https://2y9.9oyxpb.cn/" target="_blank">https://2y9.9oyxpb.cn/</a>
<br><a href="https://329.3oynmd.cn/" target="_blank">https://329.3oynmd.cn/</a>
<br><a href="https://2ei.9oyxpb.cn/" target="_blank">https://2ei.9oyxpb.cn/</a>
<br><a href="https://0si.9oyxpb.cn/" target="_blank">https://0si.9oyxpb.cn/</a>
<br><a href="https://2sk.4xieoy.cn/" target="_blank">https://2sk.4xieoy.cn/</a>
<br><a href="https://2y5.3oynmd.cn/" target="_blank">https://2y5.3oynmd.cn/</a>
<br><a href="https://269.9oyxpb.cn/" target="_blank">https://269.9oyxpb.cn/</a>
<br><a href="https://3dm.9zoytm.cn/" target="_blank">https://3dm.9zoytm.cn/</a>
<br><a href="https://39u.9oyxpb.cn/" target="_blank">https://39u.9oyxpb.cn/</a>
<br><a href="https://2rf.3oynmd.cn/" target="_blank">https://2rf.3oynmd.cn/</a>
<br><a href="https://35k.3oynmd.cn/" target="_blank">https://35k.3oynmd.cn/</a>
<br><a href="https://26x.9zoytm.cn/" target="_blank">https://26x.9zoytm.cn/</a>
<br><a href="https://2g3.3oynmd.cn/" target="_blank">https://2g3.3oynmd.cn/</a>
<br><a href="https://2ig.3oynmd.cn/" target="_blank">https://2ig.3oynmd.cn/</a>
<br><a href="https://3ie.9oyxpb.cn/" target="_blank">https://3ie.9oyxpb.cn/</a>
<br><a href="https://0f2.4xieoy.cn/" target="_blank">https://0f2.4xieoy.cn/</a>
<br><a href="https://2cz.3oynmd.cn/" target="_blank">https://2cz.3oynmd.cn/</a>
<br><a href="https://0ko.3oynmd.cn/" target="_blank">https://0ko.3oynmd.cn/</a>
<br><a href="https://2uv.9oyxpb.cn/" target="_blank">https://2uv.9oyxpb.cn/</a>
<br><a href="https://253.7gzpoy.cn/" target="_blank">https://253.7gzpoy.cn/</a>
<br><a href="https://2yu.3oynmd.cn/" target="_blank">https://2yu.3oynmd.cn/</a>
<br><a href="https://37j.9oyxpb.cn/" target="_blank">https://37j.9oyxpb.cn/</a>
<br><a href="https://2yc.9oyxpb.cn/" target="_blank">https://2yc.9oyxpb.cn/</a>
<br><a href="https://2x2.4xieoy.cn/" target="_blank">https://2x2.4xieoy.cn/</a>
<br><a href="https://2us.3oynmd.cn/" target="_blank">https://2us.3oynmd.cn/</a>
<br><a href="https://267.9oyxpb.cn/" target="_blank">https://267.9oyxpb.cn/</a>
<br><a href="https://dr8.4xieoy.cn/" target="_blank">https://dr8.4xieoy.cn/</a>
<br><a href="https://2ms.7gzpoy.cn/" target="_blank">https://2ms.7gzpoy.cn/</a>
<br><a href="https://3yf.3oynmd.cn/" target="_blank">https://3yf.3oynmd.cn/</a>
<br><a href="https://299.9oyxpb.cn/" target="_blank">https://299.9oyxpb.cn/</a>
<br><a href="https://25t.9oyxpb.cn/" target="_blank">https://25t.9oyxpb.cn/</a>
<br><a href="https://2xq.9oyxpb.cn/" target="_blank">https://2xq.9oyxpb.cn/</a>
<br><a href="https://6kb.7gzpoy.cn/" target="_blank">https://6kb.7gzpoy.cn/</a>
<br><a href="https://2gp.9oyxpb.cn/" target="_blank">https://2gp.9oyxpb.cn/</a>
<br><a href="https://42j.3oynmd.cn/" target="_blank">https://42j.3oynmd.cn/</a>
<br><a href="https://4bh.3oynmd.cn/" target="_blank">https://4bh.3oynmd.cn/</a>
<br><a href="https://2ia.9oyxpb.cn/" target="_blank">https://2ia.9oyxpb.cn/</a>
<br><a href="https://d95.3oynmd.cn/" target="_blank">https://d95.3oynmd.cn/</a>
<br><a href="https://00z.9oyxpb.cn/" target="_blank">https://00z.9oyxpb.cn/</a>
<br><a href="https://4c7.3oynmd.cn/" target="_blank">https://4c7.3oynmd.cn/</a>
<br><a href="https://2r8.9oyxpb.cn/" target="_blank">https://2r8.9oyxpb.cn/</a>
<br><a href="https://274.3oynmd.cn/" target="_blank">https://274.3oynmd.cn/</a>
<br><a href="https://5yk.9oyxpb.cn/" target="_blank">https://5yk.9oyxpb.cn/</a>
<br><a href="https://2md.9oyxpb.cn/" target="_blank">https://2md.9oyxpb.cn/</a>
<br><a href="https://28a.3oynmd.cn/" target="_blank">https://28a.3oynmd.cn/</a>
<br><a href="https://2xj.9oyxpb.cn/" target="_blank">https://2xj.9oyxpb.cn/</a>
<br><a href="https://37m.7gzpoy.cn/" target="_blank">https://37m.7gzpoy.cn/</a>
<br><a href="https://3qh.3oynmd.cn/" target="_blank">https://3qh.3oynmd.cn/</a>
<br><a href="https://28z.7gzpoy.cn/" target="_blank">https://28z.7gzpoy.cn/</a>
<br><a href="https://2p3.3oynmd.cn/" target="_blank">https://2p3.3oynmd.cn/</a>
<br><a href="https://2o3.9oyxpb.cn/" target="_blank">https://2o3.9oyxpb.cn/</a>
<br><a href="https://3v3.7gzpoy.cn/" target="_blank">https://3v3.7gzpoy.cn/</a>
<br><a href="https://23z.3oynmd.cn/" target="_blank">https://23z.3oynmd.cn/</a>
<br><a href="https://16m.9oyxpb.cn/" target="_blank">https://16m.9oyxpb.cn/</a>
<br><a href="https://3ep.7gzpoy.cn/" target="_blank">https://3ep.7gzpoy.cn/</a>
<br><a href="https://2ns.3oynmd.cn/" target="_blank">https://2ns.3oynmd.cn/</a>
<br><a href="https://3ha.9oyxpb.cn/" target="_blank">https://3ha.9oyxpb.cn/</a>
<br><a href="https://28h.7gzpoy.cn/" target="_blank">https://28h.7gzpoy.cn/</a>
<br><a href="https://2gm.9oyxpb.cn/" target="_blank">https://2gm.9oyxpb.cn/</a>
<br><a href="https://236.7gzpoy.cn/" target="_blank">https://236.7gzpoy.cn/</a>
<br><a href="https://2v7.9oyxpb.cn/" target="_blank">https://2v7.9oyxpb.cn/</a>
<br><a href="https://2gu.7gzpoy.cn/" target="_blank">https://2gu.7gzpoy.cn/</a>
<br><a href="https://2h5.7gzpoy.cn/" target="_blank">https://2h5.7gzpoy.cn/</a>
<br><a href="https://4ma.7gzpoy.cn/" target="_blank">https://4ma.7gzpoy.cn/</a>
<br><a href="https://2s6.7gzpoy.cn/" target="_blank">https://2s6.7gzpoy.cn/</a>
<br><a href="https://qqjw.9zoytm.cn/" target="_blank">https://qqjw.9zoytm.cn/</a>
<br><a href="https://3bc.9zoytm.cn/" target="_blank">https://3bc.9zoytm.cn/</a>
<br><a href="https://2i5.7gzpoy.cn/" target="_blank">https://2i5.7gzpoy.cn/</a>
<br><a href="https://2fu.9zoytm.cn/" target="_blank">https://2fu.9zoytm.cn/</a>
<br><a href="https://3jz.7gzpoy.cn/" target="_blank">https://3jz.7gzpoy.cn/</a>
<br><a href="https://23c.3oynmd.cn/" target="_blank">https://23c.3oynmd.cn/</a>
<br><a href="https://2dv.9oyxpb.cn/" target="_blank">https://2dv.9oyxpb.cn/</a><br>
<p>数据证据比形容词有用。“接口慢”不如写“订单查询接口 p99 从 180ms 涨到 1.2s，最近两周超时率 0.8%”。“人工对账多”不如写“每天 3 人花 4 小时处理 2.1 万笔异常”。没有数据也能写，写清楚数据缺口和补数据的方法。评审人不怕数据少，怕拍脑袋。</p>
<p>背景示例可以写成这样：</p>
<pre><code class="language-markdown"> 背景

 现状
订单中心当前单库单表，订单主表 3.2 亿行，日增 120 万行。
查询接口 p99 为 1.1s，超时率 0.6%。每月有一次大促，峰值 QPS 为日常 6 倍。

 触发事件
2025-03 大促期间，订单查询接口超时触发熔断，持续 18 分钟。
客服侧收到 240 条投诉，影响支付后订单状态展示。

 数据与证据
- 慢查询日志：最近 30 天 top 10 查询均命中订单主表。
- 监控：数据库 CPU 峰值 92%，连接池等待 300ms。
- 业务：订单查询占订单中心总流量 71%。

 影响范围
C 端订单列表、客服订单查询、财务对账导出。

 不解决会怎样
下一次大促预计峰值增长 40%，查询超时会影响支付后展示和客服处理。
</code></pre>
<p>背景段落引用 ADR 的 Context 写法时，链接放段尾。ADR 的 Context 记录的是决策时的约束和力量，不是项目介绍。<a href="https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions">ADR 的 Context 记录</a></p>
<p>背景还要写“不做什么”。订单查询慢，不代表要重做订单中心。非目标写清楚，评审会少跑一半题。比如“本次不改支付链路”“本次不引入新的消息队列”“本次只解决查询链路，不同步改对账”。非目标不是免责声明，是范围边界。</p>
<h2>目标、非目标与约束</h2>
<p>目标要能被验证。 “提升系统性能”不算目标。“订单查询 p99 降到 300ms 以下，峰值 QPS 支撑 8000，超时率低于 0.1%”才算。目标最好带数字、时间窗口、观察口径。没有口径的目标，上线后没法验收。</p>
<p>非目标要具体。 “不做过度设计”太虚。“本次不拆分订单写链路”“不改变订单状态机”“不引入跨机房多活”更清楚。非目标写多了，方案范围会变窄，评审更容易聚焦。</p>
<p>约束分硬约束和软约束。硬约束包括合规、预算、上线时间、现有技术栈、团队人数、数据库版本、第三方接口限制。软约束包括偏好、历史习惯、团队熟悉度。硬约束不能拿来讨价还价，软约束可以讨论。评审时把两者混在一起，容易把“我不想改”说成“不能改”。</p>
<p>需求词别乱用。RFC 2119 对 MUST、SHOULD、MAY 的约束强度有明确定义。写“必须支持幂等”和“建议支持幂等”，后续排期、验收、风险完全不一样。<a href="https://www.rfc-editor.org/rfc/rfc2119">RFC 2119</a></p>
<h2>方案：让评审人看见数据怎么走</h2>
<p>方案部分只放最终架构图，评审人只能猜。图要能回答几个问题：请求从哪来，经过哪些服务，数据落在哪，依赖哪些外部系统，失败后走哪条路，哪里是信任边界，哪里可能成为瓶颈。图不一定要漂亮，链路要完整。</p>
<p>C4 模型把上下文、容器、组件、代码分层表达，适合避免一张图塞进所有细节。<a href="https://c4model.com/">C4 模型的分层</a> 评审材料里可以放上下文图和容器图，组件图按需放。别把类图当架构图，评审人看不出部署边界和故障传播。</p>
<p>方案摘要要短。三到五句话讲清楚核心变化。示例：</p>
<pre><code class="language-markdown"> 方案摘要

订单查询链路增加读库路由。写链路继续写主库，查询按用户维度路由到只读库。
读库延迟通过 binlog 订阅同步，目标延迟小于 500ms。
查询接口保留主库回退开关，读库不可用时 30 秒内切回主库。
本次不改变订单写入模型，不拆分订单主表。
</code></pre>
<p>方案要写请求链路。同步调用、异步消息、缓存读写、数据库访问、第三方调用，按顺序写。每一步写超时、重试、降级。评审人关心“失败时发生什么”，不关心“正常时多优雅”。</p>
<p>数据流要写清楚。哪些数据是源数据，哪些是派生数据，谁是唯一事实来源，缓存和索引什么时候失效。订单状态在支付服务、订单服务、搜索索引、数仓各有一份，评审必须说明以谁为准。说不清数据所有权，后面一定出现“两边状态不一致”。</p>
<p>系统边界和依赖要单独写。新增一个服务，依赖哪些中间件，调用哪些上游，谁调用它，部署在哪个集群，是否跨可用区。依赖外部团队时，写接口人、SLA、限流、故障预案。 “依赖支付网关”不够，支付网关超时 3 秒和超时 30 秒是两套方案。</p>
<p>失败处理是方案的核心。超时、重试、幂等、熔断、降级、补偿、死信、人工介入，逐项写。重试要有上限，退避要有策略，幂等键要落到数据模型。异步消息要写消费失败怎么办，重复消费怎么办，消息积压怎么告警。别把“重新消费”当万能答案。</p>
<p>方案里还要放发布、迁移和回滚。灰度比例、开关、双写、回填、切读、旧逻辑下线，按阶段写。回滚不是“回滚代码”四个字。数据库字段加了、消息格式变了、缓存 key 改了，代码回滚未必能回滚数据。回滚方案要写数据怎么处理，开关能不能关，旧版本能不能读新数据。</p>
<h2>接口与数据模型</h2>
<p>接口部分写契约，不写愿望。请求字段、响应字段、错误码、幂等键、分页方式、版本策略、鉴权方式、限流策略。字段类型和可空性要明确。评审时最容易漏的是错误语义和幂等语义。</p>
<p>示例接口契约：</p>
<pre><code class="language-json">{
  &quot;requestId&quot;: &quot;req_20250318_001&quot;,
  &quot;userId&quot;: &quot;u_10086&quot;,
  &quot;orderId&quot;: &quot;o_90001&quot;,
  &quot;idempotencyKey&quot;: &quot;pay_90001_20250318&quot;,
  &quot;amount&quot;: 19900,
  &quot;currency&quot;: &quot;CNY&quot;
}
</code></pre>
<p>错误码别只写“失败”。参数错误、库存不足、重复请求、风控拒绝、下游超时、系统繁忙，调用方处理方式不同。幂等键要说明生成规则、过期时间、冲突返回。分页接口要说明排序稳定性和最大页数。版本策略要说明兼容窗口。SemVer 对版本号语义有约定，内部 API 不一定照搬，兼容规则要写清楚。<a href="https://semver.org/">Semantic Versioning</a></p>
<p>数据模型要写新增表、新增字段、索引、唯一约束、状态机变化、数据保留周期。字段加索引前评估写放大和锁表风险。大表加字段、改类型、加索引，要写执行方式、预计耗时、锁级别、回滚方式。数据模型评审不是 DBA 一个人的事，查询模式、写入频率、一致性要求都要一起看。</p>
<h2>迁移与兼容</h2>
<p>迁移方案按阶段写。扩展、双写、回填、切读、收缩，每一步有进入条件、退出条件、观察指标、回滚动作。示例 SQL 只表达思路，生产环境要按数据库版本和表规模评估。</p>
<pre><code class="language-sql">-- 阶段 1：扩展
ALTER TABLE orders ADD COLUMN payment_status_v2 varchar(32);

-- 阶段 2：双写
-- 应用同时写 payment_status 和 payment_status_v2
-- 校验差异，记录不一致样本

-- 阶段 3：回填
UPDATE orders
SET payment_status_v2 = payment_status
WHERE payment_status_v2 IS NULL
  AND id BETWEEN ? AND ?;

-- 阶段 4：切读
-- 读路径切到 payment_status_v2
-- 保留旧字段回退开关

-- 阶段 5：收缩
-- 确认无读取后删除旧字段
</code></pre>
<p>数据库变更要评估锁和重写。PostgreSQL 的 <code>ALTER TABLE</code> 在不同操作下锁行为不同，大表加默认值、改类型、加约束都可能影响写入。<a href="https://www.postgresql.org/docs/current/sql-altertable.html">PostgreSQL ALTER TABLE</a> 迁移方案写“执行很快”没用，写清楚在什么表规模、什么版本、什么锁模式下执行。</p>
<p>兼容要写旧客户端、旧服务、旧消息格式。新字段对旧消费者是否可忽略，新枚举旧代码是否报错，消息格式变更是否需要双版本，缓存结构变更是否要换 key。兼容窗口写日期和清理条件。 “长期兼容”等于没人敢删。</p>
<h2>可观测性与容量</h2>
<p>可观测性不是“加日志”。指标、日志、链路追踪各自回答不同问题。指标看趋势和告警，日志看现场，追踪看跨服务耗时。OpenTelemetry 把 traces、metrics、logs 作为可观测性信号，方案里按信号写采集点和采样策略。<a href="https://opentelemetry.io/docs/concepts/signals/">OpenTelemetry Signals</a></p>
<p>示例配置：</p>
<pre><code class="language-yaml">observability:
  metrics:
    - order_query_duration_ms
    - order_query_fail_total
    - read_replica_lag_seconds
  logs:
    trace_id: true
    user_id_hash: true
  traces:
    sample_ratio: 0.1
    error_sample_ratio: 1.0
alerts:
  - name: order_query_p99_high
    condition: p99 &gt; 500ms for 5m
    severity: warning
  - name: read_replica_lag_high
    condition: lag &gt; 5s for 2m
    severity: critical
</code></pre>
<p>告警要可行动。每条告警写触发条件、影响、处理手册、升级路径。没有处理手册的告警会变成噪音。SLO 和错误预算能把“系统稳不稳”变成可讨论的数字，Google SRE 的错误预算实践适合拿来定发布和回滚阈值。<a href="https://sre.google/workbook/error-budget-policy/">Google SRE 错误预算</a></p>
<p>容量要写峰值 QPS、平均 QPS、数据增长、连接数、缓存命中率、存储成本、网络带宽。压测方案写场景、数据分布、目标指标、通过标准。只写“支持高并发”不构成容量方案。容量评估要包含降级后的容量，主链路和旁路链路分开算。</p>
<h2>取舍：把代价摆上桌</h2>
<p>取舍不是优缺点列表。 “方案 A 性能好，方案 B 成本低”这种写法没有决策价值。取舍要比较同一组维度：开发成本、运维复杂度、延迟、一致性、回滚难度、团队熟悉度、长期成本、合规风险。每个维度写事实，不写形容词。</p>
<p>取舍矩阵示例：</p>
<table>
<thead>
<tr>
<th>维度</th>
<th>方案 A：读库路由</th>
<th>方案 B：分库分表</th>
<th>方案 C：查询服务缓存</th>
</tr>
</thead>
<tbody>
<tr>
<td>开发成本</td>
<td>中</td>
<td>高</td>
<td>低</td>
</tr>
<tr>
<td>运维复杂度</td>
<td>中</td>
<td>高</td>
<td>低</td>
</tr>
<tr>
<td>查询延迟</td>
<td>低</td>
<td>低</td>
<td>极低</td>
</tr>
<tr>
<td>数据一致性</td>
<td>最终一致</td>
<td>强一致</td>
<td>最终一致</td>
</tr>
<tr>
<td>回滚难度</td>
<td>低</td>
<td>高</td>
<td>低</td>
</tr>
<tr>
<td>团队熟悉度</td>
<td>高</td>
<td>低</td>
<td>高</td>
</tr>
<tr>
<td>长期成本</td>
<td>中</td>
<td>高</td>
<td>中</td>
</tr>
<tr>
<td>主要风险</td>
<td>复制延迟</td>
<td>迁移复杂</td>
<td>缓存穿透</td>
</tr>
</tbody>
</table>
<p>AWS Well-Architected 框架把可靠性、安全性、成本、性能、可持续性等作为架构权衡维度，评审时可以借用这些维度检查有没有漏项。<a href="https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html">AWS Well-Architected Framework</a> 维度不是越多越好，跟本次决策相关的留下，不相关的删掉。</p>
<p>取舍要写“为什么不做另一个”。评审人不怕方案有缺点，怕负责人不知道缺点。选读库路由，就要承认复制延迟和读库故障回退成本。选分库分表，就要承认迁移周期、跨分片查询、运维复杂度。选缓存，就要承认一致性和穿透风险。把代价写出来，评审会才能做真实决策。</p>
<p>不可逆决策慢一点。数据模型、公共接口、消息格式、权限模型，改起来牵扯多。可逆决策快一点，开关、灰度、配置、缓存策略，先上线观察再调整。评审模板里可以把决策标成“可逆/不可逆”，帮助控制评审深度。</p>
<h2>风险：写触发条件，不写“可能有问题”</h2>
<p>风险部分最容易写成许愿池。 “可能存在性能风险”“可能有数据不一致风险”“需要关注安全风险”。这种句子没有 owner，没有触发条件，没有缓解动作，评审完就消失。</p>
<p>风险登记表示例：</p>
<pre><code class="language-yaml">risks:
  - id: R-001
    description: 读库复制延迟导致支付后订单状态短时间不可见
    probability: medium
    impact: high
    trigger: read_replica_lag_seconds &gt; 2 for 1m
    mitigation: 支付成功后的首次查询强制走主库；读库延迟超阈值自动回退
    owner: order-platform
    review_date: 2025-04-01
    residual_risk: 主库回退期间查询压力上升 30%
  - id: R-002
    description: 双写期间新旧字段不一致
    probability: medium
    impact: medium
    trigger: daily_diff_count &gt; 100
    mitigation: 差异任务告警；按订单 ID 重放修复；超过阈值暂停切读
    owner: order-data
    review_date: 2025-03-25
    residual_risk: 修复延迟导致客服查询展示旧状态
</code></pre>
<p>风险要有概率、影响、触发条件、缓解措施、负责人、复查日期、残余风险。概率和影响可以用高/中/低，但要有判断依据。触发条件要能监控，不能写“感觉不对”。缓解措施要能执行，不能写“加强测试”。负责人要具体到团队或人，不能写“相关方”。</p>
<p>NIST 的风险管理框架强调风险识别、评估、响应和持续监控，评审模板里的风险登记表就是轻量落地。<a href="https://csrc.nist.gov/pubs/sp/800/39/r2/final">NIST SP 800-39</a> 评审不是把风险列完就结束，残余风险要有人接受。接受人写名字，别写“团队”。</p>
<p>安全风险单独过一遍。认证、授权、输入校验、敏感数据、密钥管理、审计日志、依赖漏洞、越权访问、重放攻击。OWASP ASVS 提供应用安全验证要求，适合作为评审检查表的一部分。<a href="https://owasp.org/www-project-application-security-verification-standard/">OWASP ASVS</a> 安全评审别放在最后十分钟，权限模型和数据分类在方案阶段就要定。</p>
<h2>评审会：不是点头会</h2>
<p>评审会前发材料。材料至少提前一天，最好两天。评审人提前看，现场直接问阻塞问题。现场第一次读文档，会议时间会被浪费在补背景上。材料里标出需要决策的问题，别让评审人猜今天要批什么。</p>
<p>评审会角色要清楚。方案负责人讲方案和取舍，决策人拍板，评审人提风险和约束，记录人记结论和待办。没有决策人的评审会容易变成意见收集会。决策人不在，结论写成“下次再议”，项目节奏就断了。</p>
<p>会议议程可以很短：背景和目标 5 分钟，方案 10 分钟，取舍和风险 15 分钟，开放问题 20 分钟，结论 5 分钟。时间盒不是形式，防止有人从数据库选型讲到团队文化。跑题时记录人把问题放进“开放问题”，会后单独拉会。</p>
<p>评审问题分阻塞和非阻塞。阻塞问题影响方案成立、数据安全、上线时间、成本预算，必须解决才能批准。非阻塞问题可以带条件批准，写进待办。 “有条件批准”要写条件和复查日期，不能只写“同意，后续优化”。后续没人跟，条件就是空话。</p>
<p>评审记录示例：</p>
<pre><code class="language-markdown"> 评审记录

- 时间：2025-03-18 14:00
- 参与人：订单平台、支付平台、DBA、SRE、安全
- 结论：有条件批准
- 决策：采用方案 A，读库路由先行，分库分表暂缓
- 条件：
  1. 支付成功后的首次订单查询强制走主库
  2. 读库延迟告警接入值班，阈值 2 秒
  3. 双写差异任务上线后再切读
- 待办：
  - [ ] order-platform 补充回滚演练记录，2025-03-21
  - [ ] SRE 增加读库延迟告警，2025-03-20
  - [ ] DBA 评估大表加索引锁表风险，2025-03-19
- 复查日期：2025-04-01
</code></pre>
<p>评审会不是让所有人满意。有人反对很正常，反对要落到具体风险、成本或约束上。 “我觉得不好”不是评审意见。方案负责人也不需要现场说服所有人，把分歧写清楚，决策人按目标和约束拍板。</p>
<h2>决策记录：评审后的证据</h2>
<p>评审结束不是文档归档。批准之后，方案变更是常态，下一次评审要知道上一次为什么这么选。ADR 适合记录这种决策。状态、背景、决策、后果、替代方案、关联文档，几段话就够。ADR 的价值在“当时为什么”，不是“现在看起来对不对”。</p>
<p>ADR 示例：</p>
<pre><code class="language-markdown"># ADR-012：订单查询引入只读库路由

- 状态：已批准
- 日期：2025-03-18
- 决策人：订单平台负责人
- 关联评审：REV-2025-0318

 背景
订单主表查询压力在大促期间接近数据库上限，查询超时影响支付后展示。

 决策
订单查询按用户维度路由到只读库。支付成功后的首次查询强制走主库。
读库延迟超过 2 秒时自动回退主库。写链路不变。

 后果
查询延迟下降，主库读取压力下降。引入复制延迟和回退逻辑。
需要维护读库延迟告警和回退开关。分库分表方案暂缓，三个月后复查容量。

 替代方案
- 分库分表：开发与迁移成本高，本次不选。
- 查询缓存：一致性风险高，本次不选。
</code></pre>
<p>决策记录要能搜到。放在代码仓库、文档平台、工单系统都行，关键是关联需求、评审记录、上线变更。搜索不到的历史决策，等于没有决策。ADR 的状态要更新，已废弃的写清楚被哪条 ADR 取代。别让新人读三年前的文档做今天的决策。</p>
<h2>常见坑</h2>
<p>模板字段越多越好，是第一个坑。字段太多，负责人开始填空话，评审人开始跳着看。模板要按团队决策类型裁剪。小改动用轻量模板，跨团队、不可逆、涉及数据迁移的方案用完整模板。</p>
<p>背景写成项目介绍，是第二个坑。评审人不需要知道公司发展史，需要知道当前约束和触发事件。背景里放数据、故障、成本、合规要求，别放形容词。</p>
<p>方案只有 A，是第三个坑。没有备选方案，取舍部分会变成自我辩护。备选方案不需要都可行，至少要说明为什么排除。排除理由写成本、风险、时间、约束，别写“感觉不合适”。</p>
<p>取舍写成优缺点清单，是第四个坑。优缺点不对应同一维度，没法比较。把代价、收益、回滚、运维、长期成本放到同一张表，决策会清楚很多。</p>
<p>风险没有 owner，是第五个坑。风险登记表不是许愿池，每条风险要有负责人、触发条件、缓解动作、复查日期。残余风险要有人接受，接受人写名字。</p>
<p>评审会开成答辩会，是第六个坑。评审人不是来难为方案负责人，是来补盲区。方案负责人也别把反对意见当攻击。把问题分成事实、假设、偏好，事实去验证，假设写验证计划，偏好留到决策。</p>
<p>评审后没有跟踪，是第七个坑。有条件批准的条件、待办、复查日期要进任务系统。下次评审先看上次待办。没有跟踪的评审，只会产生更多文档。</p>
<h2>收尾</h2>
<p>技术方案评审模板的价值，不是让文档看起来规范。它把背景、方案、取舍、风险放在同一张桌上，让决策人看到代价，让评审人看到边界，让后来的人看到当时为什么这么选。模板可以短，字段可以删，四件事别丢：为什么做，怎么做，放弃什么，坏了怎么办。把这四件事写清楚，评审会就少一点表演，多一点决策。</p>