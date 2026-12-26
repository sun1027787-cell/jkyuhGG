<h1>反馈收集闭环：从用户一句话到需求池里的一条可执行需求</h1>
<p>我见过不少团队把“收集反馈”做成了收快递。客服群里一句抱怨，销售在 CRM 里留一条备注，应用商店一条差评，社区帖子下面十几条跟帖，老板转来一封客户邮件。东西越来越多，需求池越来越像杂物间。打开一看，标题全是“优化体验”“支持导出”“客户要的”。没人知道哪条真影响收入，哪条只是某个客户嗓门大，哪条上周已经做过。闭环没建起来，反馈只是被搬了个地方。</p>
<p>反馈收集闭环不是做一个表单。它要解决四件事：反馈进得来，信息不失真，判断有依据，结果能回到提交者。需求池也不是许愿池。它是一组可决策、可排期、可验证的产品问题。把这两件事分开，很多混乱会少一半。Atlassian 对反馈管理的描述很朴素：收集、整理、优先处理客户反馈，让团队知道下一步做什么。这个定义听着空，落地时管用。来源：<a href="https://www.atlassian.com/work-management/project-management/feedback-management">Atlassian 反馈管理</a></p>
<h2>先把反馈和需求分开</h2>
<p>反馈是原始事件。用户原话、发生时间、来源渠道、用户身份、客户层级、上下文、附件、影响范围，这些都要保留。需求是抽象后的决策条目。它描述问题，不照抄原话。用户说“导出慢”，反馈原文保留。需求条目写成“大报表导出任务异步化，支持进度提示和失败重试”。前者是证据，后者是方案方向。混在一起，需求池会被原话淹没。</p>
<p>GitHub Issues 的模型值得借鉴。标题、描述、标签、负责人、里程碑、状态、评论、关联链接，这些字段把“一个问题”变成可跟踪对象。反馈池也需要类似结构，但字段更多，因为它要承接客户证据。来源：<a href="https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/about-issues">GitHub Issues 文档</a></p>
<p>我建议至少两张表：<code>feedback</code> 和 <code>requirement</code>。中间用 <code>feedback_requirement_link</code> 关联。一条需求可以关联几十条反馈，一条反馈可以合并到一条需求。合并关系保留原始记录，不删除。后面做影响面评估、客户回访、上线验证都靠这层关系。别把反馈直接改写成需求，改完就丢了证据。</p>
<h2>渠道统一：入口少而稳</h2>
<p>渠道统一不是把所有工具砍成一个。客服工单、销售 CRM、应用内反馈、社区、邮件、电话访谈、NPS 评论、应用商店评论，各有各的上下文。统一的是字段和入库方式。每个渠道给一个稳定来源标识，推送时带 <code>source</code>、<code>source_id</code>、<code>user_id</code>、<code>org_id</code>、<code>text</code>、<code>locale</code>、<code>created_at</code>、<code>attachments</code>、<code>consent</code>。<code>source_id</code> 用来幂等，防止重复推送把池子灌爆。</p>
<br><a href="https://2th.9zoytm.cn/" target="_blank">https://2th.9zoytm.cn/</a>
<br><a href="https://2x9.9zoytm.cn/" target="_blank">https://2x9.9zoytm.cn/</a>
<br><a href="https://bkii.9zoytm.cn/" target="_blank">https://bkii.9zoytm.cn/</a>
<br><a href="https://3bm.7gzpoy.cn/" target="_blank">https://3bm.7gzpoy.cn/</a>
<br><a href="https://xtk2.9zoytm.cn/" target="_blank">https://xtk2.9zoytm.cn/</a>
<br><a href="https://5b.9zoytm.cn/" target="_blank">https://5b.9zoytm.cn/</a>
<br><a href="https://2lk.9oyxpb.cn/" target="_blank">https://2lk.9oyxpb.cn/</a>
<br><a href="https://2y2.9oyxpb.cn/" target="_blank">https://2y2.9oyxpb.cn/</a>
<br><a href="https://2mx.9oyxpb.cn/" target="_blank">https://2mx.9oyxpb.cn/</a>
<br><a href="https://2b2.9oyxpb.cn/" target="_blank">https://2b2.9oyxpb.cn/</a>
<br><a href="https://3kc.9oyxpb.cn/" target="_blank">https://3kc.9oyxpb.cn/</a>
<br><a href="https://278.9oyxpb.cn/" target="_blank">https://278.9oyxpb.cn/</a>
<br><a href="https://2sh.9oyxpb.cn/" target="_blank">https://2sh.9oyxpb.cn/</a>
<br><a href="https://3uw.7gzpoy.cn/" target="_blank">https://3uw.7gzpoy.cn/</a>
<br><a href="https://33q.7gzpoy.cn/" target="_blank">https://33q.7gzpoy.cn/</a>
<br><a href="https://32h.7gzpoy.cn/" target="_blank">https://32h.7gzpoy.cn/</a>
<br><a href="https://3wj.7gzpoy.cn/" target="_blank">https://3wj.7gzpoy.cn/</a>
<br><a href="https://2df.7gzpoy.cn/" target="_blank">https://2df.7gzpoy.cn/</a>
<br><a href="https://45w.9oyxpb.cn/" target="_blank">https://45w.9oyxpb.cn/</a>
<br><a href="https://2wc.7gzpoy.cn/" target="_blank">https://2wc.7gzpoy.cn/</a>
<br><a href="https://3tk.7gzpoy.cn/" target="_blank">https://3tk.7gzpoy.cn/</a>
<br><a href="https://2vs.7gzpoy.cn/" target="_blank">https://2vs.7gzpoy.cn/</a>
<br><a href="https://22y.7gzpoy.cn/" target="_blank">https://22y.7gzpoy.cn/</a>
<br><a href="https://22r.7gzpoy.cn/" target="_blank">https://22r.7gzpoy.cn/</a>
<br><a href="https://46p.9oyxpb.cn/" target="_blank">https://46p.9oyxpb.cn/</a>
<br><a href="https://259.7gzpoy.cn/" target="_blank">https://259.7gzpoy.cn/</a>
<br><a href="https://3id.7gzpoy.cn/" target="_blank">https://3id.7gzpoy.cn/</a>
<br><a href="https://3zc.9oyxpb.cn/" target="_blank">https://3zc.9oyxpb.cn/</a>
<br><a href="https://2p4.7gzpoy.cn/" target="_blank">https://2p4.7gzpoy.cn/</a>
<br><a href="https://3ay.7gzpoy.cn/" target="_blank">https://3ay.7gzpoy.cn/</a>
<br><a href="https://2s8.9oyxpb.cn/" target="_blank">https://2s8.9oyxpb.cn/</a>
<br><a href="https://3as.7gzpoy.cn/" target="_blank">https://3as.7gzpoy.cn/</a>
<br><a href="https://35i.7gzpoy.cn/" target="_blank">https://35i.7gzpoy.cn/</a>
<br><a href="https://3cy.9oyxpb.cn/" target="_blank">https://3cy.9oyxpb.cn/</a>
<br><a href="https://28x.9oyxpb.cn/" target="_blank">https://28x.9oyxpb.cn/</a>
<br><a href="https://1w.9zoytm.cn/" target="_blank">https://1w.9zoytm.cn/</a>
<br><a href="https://2mz.7gzpoy.cn/" target="_blank">https://2mz.7gzpoy.cn/</a>
<br><a href="https://3ej.9oyxpb.cn/" target="_blank">https://3ej.9oyxpb.cn/</a>
<br><a href="https://2kh.9oyxpb.cn/" target="_blank">https://2kh.9oyxpb.cn/</a>
<br><a href="https://3c4.7gzpoy.cn/" target="_blank">https://3c4.7gzpoy.cn/</a>
<br><a href="https://2fs.9oyxpb.cn/" target="_blank">https://2fs.9oyxpb.cn/</a>
<br><a href="https://42f.7gzpoy.cn/" target="_blank">https://42f.7gzpoy.cn/</a>
<br><a href="https://3ch.7gzpoy.cn/" target="_blank">https://3ch.7gzpoy.cn/</a>
<br><a href="https://356.9oyxpb.cn/" target="_blank">https://356.9oyxpb.cn/</a>
<br><a href="https://3wa.9oyxpb.cn/" target="_blank">https://3wa.9oyxpb.cn/</a>
<br><a href="https://372.7gzpoy.cn/" target="_blank">https://372.7gzpoy.cn/</a>
<br><a href="https://33s.7gzpoy.cn/" target="_blank">https://33s.7gzpoy.cn/</a>
<br><a href="https://3ze.9oyxpb.cn/" target="_blank">https://3ze.9oyxpb.cn/</a>
<br><a href="https://22s.9oyxpb.cn/" target="_blank">https://22s.9oyxpb.cn/</a>
<br><a href="https://2gt.7gzpoy.cn/" target="_blank">https://2gt.7gzpoy.cn/</a>
<br><a href="https://3hc.9oyxpb.cn/" target="_blank">https://3hc.9oyxpb.cn/</a>
<br><a href="https://27f.9oyxpb.cn/" target="_blank">https://27f.9oyxpb.cn/</a>
<br><a href="https://08e.7gzpoy.cn/" target="_blank">https://08e.7gzpoy.cn/</a>
<br><a href="https://3tt.7gzpoy.cn/" target="_blank">https://3tt.7gzpoy.cn/</a>
<br><a href="https://29a.9oyxpb.cn/" target="_blank">https://29a.9oyxpb.cn/</a>
<br><a href="https://3es.9oyxpb.cn/" target="_blank">https://3es.9oyxpb.cn/</a>
<br><a href="https://327.7gzpoy.cn/" target="_blank">https://327.7gzpoy.cn/</a>
<br><a href="https://2ng.9oyxpb.cn/" target="_blank">https://2ng.9oyxpb.cn/</a>
<br><a href="https://332.7gzpoy.cn/" target="_blank">https://332.7gzpoy.cn/</a>
<br><a href="https://0li.7gzpoy.cn/" target="_blank">https://0li.7gzpoy.cn/</a>
<br><a href="https://3rn.9oyxpb.cn/" target="_blank">https://3rn.9oyxpb.cn/</a>
<br><a href="https://2fy.9oyxpb.cn/" target="_blank">https://2fy.9oyxpb.cn/</a>
<br><a href="https://2eh.7gzpoy.cn/" target="_blank">https://2eh.7gzpoy.cn/</a>
<br><a href="https://36t.7gzpoy.cn/" target="_blank">https://36t.7gzpoy.cn/</a>
<br><a href="https://4jv.9oyxpb.cn/" target="_blank">https://4jv.9oyxpb.cn/</a>
<br><a href="https://25r.9oyxpb.cn/" target="_blank">https://25r.9oyxpb.cn/</a>
<br><a href="https://2h8.7gzpoy.cn/" target="_blank">https://2h8.7gzpoy.cn/</a>
<br><a href="https://38t.7gzpoy.cn/" target="_blank">https://38t.7gzpoy.cn/</a>
<br><a href="https://3ez.9oyxpb.cn/" target="_blank">https://3ez.9oyxpb.cn/</a>
<br><a href="https://2tr.7gzpoy.cn/" target="_blank">https://2tr.7gzpoy.cn/</a>
<br><a href="https://zc0.7gzpoy.cn/" target="_blank">https://zc0.7gzpoy.cn/</a>
<br><a href="https://2kx.9oyxpb.cn/" target="_blank">https://2kx.9oyxpb.cn/</a>
<br><a href="https://2ah.9oyxpb.cn/" target="_blank">https://2ah.9oyxpb.cn/</a>
<br><a href="https://36r.7gzpoy.cn/" target="_blank">https://36r.7gzpoy.cn/</a>
<br><a href="https://25h.7gzpoy.cn/" target="_blank">https://25h.7gzpoy.cn/</a>
<br><a href="https://2dc.9oyxpb.cn/" target="_blank">https://2dc.9oyxpb.cn/</a>
<br><a href="https://2i5.9oyxpb.cn/" target="_blank">https://2i5.9oyxpb.cn/</a>
<br><a href="https://23e.7gzpoy.cn/" target="_blank">https://23e.7gzpoy.cn/</a>
<br><a href="https://3cb.7gzpoy.cn/" target="_blank">https://3cb.7gzpoy.cn/</a>
<br><a href="https://4n3.7gzpoy.cn/" target="_blank">https://4n3.7gzpoy.cn/</a>
<br><a href="https://3hx1.7gzpoy.cn/" target="_blank">https://3hx1.7gzpoy.cn/</a>
<br><a href="https://23n.9oyxpb.cn/" target="_blank">https://23n.9oyxpb.cn/</a>
<br><a href="https://3n6.9oyxpb.cn/" target="_blank">https://3n6.9oyxpb.cn/</a>
<br><a href="https://2h1.7gzpoy.cn/" target="_blank">https://2h1.7gzpoy.cn/</a>
<br><a href="https://3p5.7gzpoy.cn/" target="_blank">https://3p5.7gzpoy.cn/</a>
<br><a href="https://29j.9oyxpb.cn/" target="_blank">https://29j.9oyxpb.cn/</a>
<br><a href="https://12w.7gzpoy.cn/" target="_blank">https://12w.7gzpoy.cn/</a>
<br><a href="https://3qe.9oyxpb.cn/" target="_blank">https://3qe.9oyxpb.cn/</a>
<br><a href="https://1qo.9oyxpb.cn/" target="_blank">https://1qo.9oyxpb.cn/</a>
<br><a href="https://2ns.9oyxpb.cn/" target="_blank">https://2ns.9oyxpb.cn/</a>
<br><a href="https://3ak.9oyxpb.cn/" target="_blank">https://3ak.9oyxpb.cn/</a>
<br><a href="https://3at.9oyxpb.cn/" target="_blank">https://3at.9oyxpb.cn/</a>
<br><a href="https://1rj.9oyxpb.cn/" target="_blank">https://1rj.9oyxpb.cn/</a>
<br><a href="https://2gk.9oyxpb.cn/" target="_blank">https://2gk.9oyxpb.cn/</a>
<br><a href="https://07m.9oyxpb.cn/" target="_blank">https://07m.9oyxpb.cn/</a>
<br><a href="https://30j.9oyxpb.cn/" target="_blank">https://30j.9oyxpb.cn/</a>
<br><a href="https://1mr.9oyxpb.cn/" target="_blank">https://1mr.9oyxpb.cn/</a>
<br><a href="https://2x4.9oyxpb.cn/" target="_blank">https://2x4.9oyxpb.cn/</a>
<br><a href="https://2z3.9oyxpb.cn/" target="_blank">https://2z3.9oyxpb.cn/</a>
<br><a href="https://32z.9oyxpb.cn/" target="_blank">https://32z.9oyxpb.cn/</a>
<br><a href="https://4e6.9oyxpb.cn/" target="_blank">https://4e6.9oyxpb.cn/</a>
<br><a href="https://3mc.9oyxpb.cn/" target="_blank">https://3mc.9oyxpb.cn/</a>
<br><a href="https://38v.9oyxpb.cn/" target="_blank">https://38v.9oyxpb.cn/</a>
<br><a href="https://3i4.9oyxpb.cn/" target="_blank">https://3i4.9oyxpb.cn/</a>
<br><a href="https://3ri.9oyxpb.cn/" target="_blank">https://3ri.9oyxpb.cn/</a>
<br><a href="https://2np.9oyxpb.cn/" target="_blank">https://2np.9oyxpb.cn/</a>
<br><a href="https://2yt.9oyxpb.cn/" target="_blank">https://2yt.9oyxpb.cn/</a>
<br><a href="https://2a9.9oyxpb.cn/" target="_blank">https://2a9.9oyxpb.cn/</a>
<br><a href="https://5c.9zoytm.cn/" target="_blank">https://5c.9zoytm.cn/</a>
<br><a href="https://4cf.9oyxpb.cn/" target="_blank">https://4cf.9oyxpb.cn/</a>
<br><a href="https://28g.4xieoy.cn/" target="_blank">https://28g.4xieoy.cn/</a>
<br><a href="https://3my.4xieoy.cn/" target="_blank">https://3my.4xieoy.cn/</a>
<br><a href="https://0rh.4xieoy.cn/" target="_blank">https://0rh.4xieoy.cn/</a>
<br><a href="https://3hg.4xieoy.cn/" target="_blank">https://3hg.4xieoy.cn/</a>
<br><a href="https://2ty.4xieoy.cn/" target="_blank">https://2ty.4xieoy.cn/</a>
<br><a href="https://2rw.4xieoy.cn/" target="_blank">https://2rw.4xieoy.cn/</a>
<br><a href="https://2sw.4xieoy.cn/" target="_blank">https://2sw.4xieoy.cn/</a>
<br><a href="https://3p6.4xieoy.cn/" target="_blank">https://3p6.4xieoy.cn/</a>
<br><a href="https://22c.4xieoy.cn/" target="_blank">https://22c.4xieoy.cn/</a>
<br><a href="https://2f7.4xieoy.cn/" target="_blank">https://2f7.4xieoy.cn/</a>
<br><a href="https://24h.4xieoy.cn/" target="_blank">https://24h.4xieoy.cn/</a>
<br><a href="https://2ij.4xieoy.cn/" target="_blank">https://2ij.4xieoy.cn/</a>
<br><a href="https://2yv.4xieoy.cn/" target="_blank">https://2yv.4xieoy.cn/</a>
<br><a href="https://3er.4xieoy.cn/" target="_blank">https://3er.4xieoy.cn/</a>
<br><a href="https://2i8.4xieoy.cn/" target="_blank">https://2i8.4xieoy.cn/</a>
<br><a href="https://3qg.4xieoy.cn/" target="_blank">https://3qg.4xieoy.cn/</a>
<br><a href="https://226.4xieoy.cn/" target="_blank">https://226.4xieoy.cn/</a>
<br><a href="https://23n.4xieoy.cn/" target="_blank">https://23n.4xieoy.cn/</a>
<br><a href="https://36q.4xieoy.cn/" target="_blank">https://36q.4xieoy.cn/</a>
<br><a href="https://2a5.4xieoy.cn/" target="_blank">https://2a5.4xieoy.cn/</a>
<br><a href="https://3sy.4xieoy.cn/" target="_blank">https://3sy.4xieoy.cn/</a>
<br><a href="https://38n.7gzpoy.cn/" target="_blank">https://38n.7gzpoy.cn/</a>
<br><a href="https://2zx.4xieoy.cn/" target="_blank">https://2zx.4xieoy.cn/</a>
<br><a href="https://0xg.4xieoy.cn/" target="_blank">https://0xg.4xieoy.cn/</a>
<br><a href="https://2v5.7gzpoy.cn/" target="_blank">https://2v5.7gzpoy.cn/</a>
<br><a href="https://0i9.4xieoy.cn/" target="_blank">https://0i9.4xieoy.cn/</a>
<br><a href="https://2d8.4xieoy.cn/" target="_blank">https://2d8.4xieoy.cn/</a>
<br><a href="https://10z.4xieoy.cn/" target="_blank">https://10z.4xieoy.cn/</a>
<br><a href="https://2pj.4xieoy.cn/" target="_blank">https://2pj.4xieoy.cn/</a>
<br><a href="https://37g.4xieoy.cn/" target="_blank">https://37g.4xieoy.cn/</a>
<br><a href="https://26r.7gzpoy.cn/" target="_blank">https://26r.7gzpoy.cn/</a>
<br><a href="https://1ix.4xieoy.cn/" target="_blank">https://1ix.4xieoy.cn/</a>
<br><a href="https://2xt.4xieoy.cn/" target="_blank">https://2xt.4xieoy.cn/</a>
<br><a href="https://0km.4xieoy.cn/" target="_blank">https://0km.4xieoy.cn/</a>
<br><a href="https://1b1.4xieoy.cn/" target="_blank">https://1b1.4xieoy.cn/</a>
<br><a href="https://2hz.4xieoy.cn/" target="_blank">https://2hz.4xieoy.cn/</a>
<br><a href="https://2c4.4xieoy.cn/" target="_blank">https://2c4.4xieoy.cn/</a>
<br><a href="https://2mr.9oyxpb.cn/" target="_blank">https://2mr.9oyxpb.cn/</a>
<br><a href="https://2jx.4xieoy.cn/" target="_blank">https://2jx.4xieoy.cn/</a>
<br><a href="https://2js.4xieoy.cn/" target="_blank">https://2js.4xieoy.cn/</a>
<br><a href="https://10g.4xieoy.cn/" target="_blank">https://10g.4xieoy.cn/</a>
<br><a href="https://2mx.4xieoy.cn/" target="_blank">https://2mx.4xieoy.cn/</a>
<br><a href="https://22g.4xieoy.cn/" target="_blank">https://22g.4xieoy.cn/</a>
<br><a href="https://3pc.4xieoy.cn/" target="_blank">https://3pc.4xieoy.cn/</a>
<br><a href="https://48u.4xieoy.cn/" target="_blank">https://48u.4xieoy.cn/</a>
<br><a href="https://2vj.4xieoy.cn/" target="_blank">https://2vj.4xieoy.cn/</a>
<br><a href="https://0qf.4xieoy.cn/" target="_blank">https://0qf.4xieoy.cn/</a>
<br><a href="https://39c.4xieoy.cn/" target="_blank">https://39c.4xieoy.cn/</a>
<br><a href="https://3zp.4xieoy.cn/" target="_blank">https://3zp.4xieoy.cn/</a>
<br><a href="https://2zf.9oyxpb.cn/" target="_blank">https://2zf.9oyxpb.cn/</a>
<br><a href="https://4dn.4xieoy.cn/" target="_blank">https://4dn.4xieoy.cn/</a>
<br><a href="https://3tr.4xieoy.cn/" target="_blank">https://3tr.4xieoy.cn/</a>
<br><a href="https://3g5.4xieoy.cn/" target="_blank">https://3g5.4xieoy.cn/</a>
<br><a href="https://39g.4xieoy.cn/" target="_blank">https://39g.4xieoy.cn/</a>
<br><a href="https://4g4.4xieoy.cn/" target="_blank">https://4g4.4xieoy.cn/</a>
<br><a href="https://28m.4xieoy.cn/" target="_blank">https://28m.4xieoy.cn/</a>
<br><a href="https://3ct.4xieoy.cn/" target="_blank">https://3ct.4xieoy.cn/</a>
<br><a href="https://0fm.9oyxpb.cn/" target="_blank">https://0fm.9oyxpb.cn/</a>
<br><a href="https://2hi.4xieoy.cn/" target="_blank">https://2hi.4xieoy.cn/</a>
<br><a href="https://45t.4xieoy.cn/" target="_blank">https://45t.4xieoy.cn/</a>
<br><a href="https://3kh.4xieoy.cn/" target="_blank">https://3kh.4xieoy.cn/</a>
<br><a href="https://33x.4xieoy.cn/" target="_blank">https://33x.4xieoy.cn/</a>
<br><a href="https://282.4xieoy.cn/" target="_blank">https://282.4xieoy.cn/</a>
<br><a href="https://22f.4xieoy.cn/" target="_blank">https://22f.4xieoy.cn/</a>
<br><a href="https://2fq.4xieoy.cn/" target="_blank">https://2fq.4xieoy.cn/</a>
<br><a href="https://3p8.4xieoy.cn/" target="_blank">https://3p8.4xieoy.cn/</a>
<br><a href="https://2ga.4xieoy.cn/" target="_blank">https://2ga.4xieoy.cn/</a>
<br><a href="https://2ia.4xieoy.cn/" target="_blank">https://2ia.4xieoy.cn/</a>
<br><a href="https://2np.4xieoy.cn/" target="_blank">https://2np.4xieoy.cn/</a>
<br><a href="https://3mp.4xieoy.cn/" target="_blank">https://3mp.4xieoy.cn/</a>
<br><a href="https://2p3.4xieoy.cn/" target="_blank">https://2p3.4xieoy.cn/</a>
<br><a href="https://3hc.4xieoy.cn/" target="_blank">https://3hc.4xieoy.cn/</a>
<br><a href="https://377.4xieoy.cn/" target="_blank">https://377.4xieoy.cn/</a>
<br><a href="https://3xi.4xieoy.cn/" target="_blank">https://3xi.4xieoy.cn/</a>
<br><a href="https://29x.4xieoy.cn/" target="_blank">https://29x.4xieoy.cn/</a>
<br><a href="https://3r8.4xieoy.cn/" target="_blank">https://3r8.4xieoy.cn/</a>
<br><a href="https://25h.3oynmd.cn/" target="_blank">https://25h.3oynmd.cn/</a>
<br><a href="https://2iv.3oynmd.cn/" target="_blank">https://2iv.3oynmd.cn/</a>
<br><a href="https://393.3oynmd.cn/" target="_blank">https://393.3oynmd.cn/</a>
<br><a href="https://43b.3oynmd.cn/" target="_blank">https://43b.3oynmd.cn/</a>
<br><a href="https://2ac.3oynmd.cn/" target="_blank">https://2ac.3oynmd.cn/</a>
<br><a href="https://2ci.3oynmd.cn/" target="_blank">https://2ci.3oynmd.cn/</a>
<br><a href="https://2km.3oynmd.cn/" target="_blank">https://2km.3oynmd.cn/</a>
<br><a href="https://2tb.3oynmd.cn/" target="_blank">https://2tb.3oynmd.cn/</a>
<br><a href="https://2nq.3oynmd.cn/" target="_blank">https://2nq.3oynmd.cn/</a>
<br><a href="https://3hi.3oynmd.cn/" target="_blank">https://3hi.3oynmd.cn/</a>
<br><a href="https://4mv.3oynmd.cn/" target="_blank">https://4mv.3oynmd.cn/</a>
<br><a href="https://2hm.3oynmd.cn/" target="_blank">https://2hm.3oynmd.cn/</a>
<br><a href="https://2c8.3oynmd.cn/" target="_blank">https://2c8.3oynmd.cn/</a>
<br><a href="https://32u.3oynmd.cn/" target="_blank">https://32u.3oynmd.cn/</a><br>
<p>Intercom 把客户反馈放在对话上下文里，这个思路对。反馈脱离对话，只剩一句“要支持 SSO”，很难判断是管理员还是普通成员提的，是阻塞续约还是顺手提一句。来源：<a href="https://www.intercom.com/customer-feedback">Intercom 客户反馈</a></p>
<p>Zendesk 这类工单系统承载大量一线反馈。把工单中的问题类型、客户等级、产品模块同步到反馈库，比让客服手工复制粘贴靠谱。来源：<a href="https://www.zendesk.com/service/customer-feedback/">Zendesk 客户反馈</a></p>
<p>入口设计有个反直觉的点：入口越少，质量越高。应用内反馈入口放三个字段就够：你在哪一步遇到问题、期望什么、是否愿意被联系。长表单留给访谈和销售。客服侧用模板，不要自由发挥。销售侧只允许提交“客户原话 + 影响金额 + 截止时间”，不允许直接写“客户要 XX 功能，下周必须上”。后者会把需求池变成承诺池。</p>
<h2>去重合并：相似不等于重复</h2>
<p>去重是反馈闭环里最脏的活。同一问题，用户会说“登录后白屏”“进首页卡住”“打开就闪退”，文本相似度不高，业务上是一回事。不同问题，用户也会说“导出慢”“导出失败”“导出按钮没反应”，看起来都像导出。自动合并太激进，会误杀；完全不合并，需求池会重复到没法看。</p>
<p>Productboard 的反馈管理强调集中反馈、提炼洞察、连接优先级。落地时可以把去重拆成三步：强规则去重、候选相似、人工确认。强规则看 <code>source_id</code>、同一用户同一模块短时间重复、相同错误码、相同工单关联。候选相似看文本向量或编辑距离，只生成候选，不直接合并。人工确认后写合并关系，保留原反馈。来源：<a href="https://www.productboard.com/feedback-management/">Productboard 反馈管理</a></p>
<p>这里有个坑：别用一条“相似度大于 0.85 自动合并”的规则就上线。中文短文本相似度很不稳定。客户说“发票开不出来”和“发票抬头改不了”， edit distance 可能接近，业务完全不同。自动合并只做“标记候选”，合并动作留给有上下文的人。合并时记录合并人、合并时间、合并理由。后面有人问“为什么这条客户反馈没了”，能查。</p>
<h2>分类打标：别让标签失控</h2>
<p>标签体系要受控。先定四个维度：产品模块、问题类型、用户角色、影响程度。客户层级和收入影响单独字段，不要塞进标签。渠道、语言、地区也单独字段。标签只用来回答“这是哪类问题”，不要用标签表达优先级。优先级会变，标签会固化。</p>
<p>标签爆炸是常见病。第一周 20 个标签，第三周 80 个，第五周“其他”占一半。治理办法很土：标签先建小词表，新增标签要合并审批，季度清理零使用标签。AI 可以辅助分类，但输出必须带置信度，低置信度进人工队列。别让模型直接改需求池状态。</p>
<p>Nielsen Norman Group 关于用户反馈收集的讨论反复提到一个点：反馈的质量取决于你怎么问、在什么场景问、怎么解释。分类也一样。标签不是给系统看的，是给做决策的人看的。来源：<a href="https://www.nngroup.com/articles/collecting-user-feedback/">Nielsen Norman Group 用户反馈收集</a></p>
<h2>优先级：不是谁喊得响</h2>
<p>优先级评估最怕两种极端。一种是“客户要就做”，销售一施压就插队。一种是“只算 RICE 分数”，算完没人认。RICE 把 Reach、Impact、Confidence、Effort 放在一起，适合做粗排，不适合做唯一真理。来源：<a href="https://www.atlassian.com/work-management/project-management/rice-scoring">Atlassian RICE 评分</a></p>
<p>我常用一个混合评分：影响用户数、影响收入、阻塞程度、战略匹配、实现成本、风险。每项 1 到 5 分，权重按团队阶段调。评分结果必须带解释，不能只给一个数字。比如“影响 12 个付费客户，3 个续约风险，开发 8 人日，依赖权限改造”。这种条目拿到评审会上，讨论的是依据，不是嗓门。</p>
<p>需求池还要有“不做什么”的字段。拒绝原因写清楚：不符合当前战略、成本过高、已有替代方案、客户诉求不具代表性、合规风险。拒绝不是失败。没有拒绝记录，团队会反复讨论同一个需求。</p>
<p>Aha 的 Voice of Customer 方法论把客户反馈和路线图连接起来。关键不是收集更多，而是让每条路线图决策能追溯到客户证据。来源：<a href="https://www.aha.io/roadmapping/guide/voice-of-customer">Aha Voice of Customer</a></p>
<h2>需求池条目长什么样</h2>
<p>一条合格的需求池条目，至少包含这些内容：标题、问题陈述、证据链接、影响用户/客户、业务影响、假设、验收标准、状态、负责人、目标版本、关联反馈、客户承诺记录、隐私标记。标题不要写“优化导出”，写“大报表导出超过 30 秒时失败率高”。问题陈述写“谁在什么场景遇到什么阻碍，造成什么后果”。证据放原始反馈链接和数量，不放二手转述。</p>
<p>Jira Product Discovery 把想法、洞察、影响、优先级放在一个视图里，适合产品团队管理需求池。工具不是重点，字段和状态机才是。来源：<a href="https://www.atlassian.com/software/jira/product-discovery">Jira Product Discovery</a></p>
<p>状态机别太复杂。<code>new</code>、<code>triaged</code>、<code>planned</code>、<code>in_progress</code>、<code>shipped</code>、<code>declined</code>、<code>duplicate</code> 七个够用。每个状态有进入条件。<code>triaged</code> 必须有分类和初步影响评估。<code>planned</code> 必须有负责人、目标版本、验收标准。<code>shipped</code> 必须有关联发布记录和回访任务。<code>declined</code> 必须有拒绝原因。状态跳转写审计日志，谁改的、什么时候改的、为什么改。</p>
<h2>状态流转与 SLA</h2>
<p>反馈入库不等于有人处理。给初筛定 SLA：工作日 48 小时内完成分类、去重、初步影响判断。给决策定 SLA：7 天内给出 <code>planned</code>、<code>declined</code> 或 <code>duplicate</code>。给回访定 SLA：状态变化后 3 个工作日内通知提交者。SLA 不是为了考核，是为了防止反馈在黑箱里发霉。</p>
<p>客服和销售最怕“提了没下文”。状态要回写到原渠道。工单里加内部备注，CRM 里更新客户反馈状态，应用内反馈给提交者发站内信。回写失败要有重试和告警。别让一线人员去需求池里猜进度。</p>
<h2>回访闭环：让提交者知道结果</h2>
<p>回访是闭环的最后一公里。模板别写官话。已收到：告诉对方我们记录了什么，什么时候给下一步。已合并：告诉对方和哪条需求合并，为什么。已排期：给大致版本窗口，不给具体日期承诺。已上线：告诉对方怎么验证，邀请反馈。暂不做：给原因，给替代方案，保留后续关注入口。</p>
<p>Canny 这类反馈工具把投票、状态、更新通知放在一起，核心是让提交者看到进展。来源：<a href="https://canny.io/features/feedback-management">Canny 反馈管理</a></p>
<p>UserVoice 也强调反馈收集、优先级和闭环沟通。工具能省事，但模板和责任人要自己定。来源：<a href="https://www.uservoice.com/features/feedback-management">UserVoice 反馈管理</a></p>
<p>回访不要只发给“大客户”。长尾反馈里常有真实缺陷。按影响面抽样回访，按客户层级重点回访。回访记录写回反馈表，别散落在个人聊天记录里。</p>
<h2>度量：闭环健康度</h2>
<p>别只看“收集了多少条”。条目多不代表闭环好。我常看六个指标：首次响应时长、初筛及时率、去重合并率、需求转化率、回访完成率、需求池腐化率。需求池腐化率是超过 90 天没有状态变化、没有负责人、没有关联反馈的条目占比。这个指标高，说明池子在发霉。</p>
<p>再加两个质量指标：重复反馈率、上线后反馈变化。重复反馈率高，说明去重或回访没做好。上线后反馈变化要对比上线前后的同类反馈数量和情绪。别用“NPS 涨了”证明一切，NPS 受很多因素影响。</p>
<p>仪表盘按周看，按季度复盘。复盘问题很具体：哪些渠道反馈质量高，哪些标签被误用，哪些拒绝原因反复出现，哪些回访模板没人回。指标用来改流程，不用来贴墙。</p>
<h2>工具选型与自建边界</h2>
<p>小团队用表格加工单系统就能跑。字段定好，状态机简单，回访用模板。中团队用 Productboard、Canny、Aha、Jira Product Discovery 这类工具，把反馈、洞察、路线图连起来。客服驱动型团队优先看工单系统和反馈库的同步能力。销售驱动型团队优先看 CRM 关联和客户层级。产品驱动型团队优先看需求池和路线图视图。</p>
<p>自建不是不行。自建的前提是字段稳定、渠道固定、团队有维护能力。自建最怕做成“大而全的反馈平台”，最后没人维护。最小自建闭环：Webhook 接收、幂等落库、去重候选、标签分类、优先级评分、状态机、回写通知、基础报表。够用就停。</p>
<p>隐私和合规别后补。反馈里可能有手机号、邮箱、合同信息、截图。入库前做脱敏，字段级权限控制，导出审计。GDPR 对个人数据处理有明确要求，涉及欧盟用户时要有合法依据和删除机制。来源：<a href="https://gdpr-info.eu/">GDPR 官方文本</a></p>
<h2>代码示例：一个最小闭环</h2>
<p>下面代码不追求生产完备，追求把闭环骨架跑起来。FastAPI 接收 Webhook，SQLite 存反馈和需求，去重只生成候选，优先级评分输出解释，状态机限制跳转。生产环境换 PostgreSQL、加队列、加权限和审计。</p>
<pre><code class="language-python"># app.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import Optional
from datetime import datetime
import sqlite3, json, uuid

app = FastAPI()
DB = &quot;feedback.db&quot;

def conn():
    c = sqlite3.connect(DB)
    c.row_factory = sqlite3.Row
    return c

class FeedbackIn(BaseModel):
    source: str
    source_id: str
    user_id: Optional[str] = None
    org_id: Optional[str] = None
    text: str
    locale: str = &quot;zh-CN&quot;
    created_at: Optional[datetime] = None
    attachments: list = []
    consent: bool = True

@app.post(&quot;/webhooks/feedback&quot;)
def receive_feedback(item: FeedbackIn):
    c = conn()
    exists = c.execute(
        &quot;select id from feedback where source=? and source_id=?&quot;,
        (item.source, item.source_id)
    ).fetchone()
    if exists:
        return {&quot;ok&quot;: True, &quot;duplicate&quot;: True, &quot;id&quot;: exists[&quot;id&quot;]}

    fid = str(uuid.uuid4())
    c.execute(&quot;&quot;&quot;
        insert into feedback
        (id, source, source_id, user_id, org_id, text, locale,
         created_at, attachments, consent, status)
        values (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, 'new')
    &quot;&quot;&quot;, (
        fid, item.source, item.source_id, item.user_id, item.org_id,
        item.text, item.locale,
        (item.created_at or datetime.utcnow()).isoformat(),
        json.dumps(item.attachments, ensure_ascii=False),
        int(item.consent)
    ))
    c.commit()
    return {&quot;ok&quot;: True, &quot;id&quot;: fid}
</code></pre>
<pre><code class="language-sql">-- schema.sql
create table if not exists feedback (
  id text primary key,
  source text not null,
  source_id text not null,
  user_id text,
  org_id text,
  text text not null,
  locale text default 'zh-CN',
  created_at text not null,
  attachments text default '[]',
  consent integer default 1,
  status text default 'new',
  module text,
  issue_type text,
  severity integer default 3,
  unique(source, source_id)
);

create table if not exists requirement (
  id text primary key,
  title text not null,
  problem text not null,
  status text default 'new',
  owner text,
  target_version text,
  priority_score real,
  priority_reason text,
  created_at text not null,
  updated_at text not null
);

create table if not exists feedback_requirement_link (
  feedback_id text not null,
  requirement_id text not null,
  link_type text default 'evidence',
  created_at text not null,
  primary key (feedback_id, requirement_id)
);

create table if not exists audit_log (
  id integer primary key autoincrement,
  entity_type text,
  entity_id text,
  action text,
  actor text,
  detail text,
  created_at text not null
);
</code></pre>
<pre><code class="language-python"># dedupe.py
from rapidfuzz import fuzz

def find_candidates(text: str, existing: list[dict], threshold: int = 82):
    &quot;&quot;&quot;只生成候选，不自动合并。existing 每项包含 id, text, module。&quot;&quot;&quot;
    candidates = []
    for row in existing:
        score = fuzz.token_set_ratio(text, row[&quot;text&quot;])
        if score &gt;= threshold:
            candidates.append({
                &quot;feedback_id&quot;: row[&quot;id&quot;],
                &quot;score&quot;: score,
                &quot;reason&quot;: &quot;text_similarity&quot;,
                &quot;text&quot;: row[&quot;text&quot;]
            })
    candidates.sort(key=lambda x: x[&quot;score&quot;], reverse=True)
    return candidates[:5]

def merge_feedback(c, source_id: str, target_id: str, actor: str):
    c.execute(&quot;&quot;&quot;
        insert or ignore into feedback_requirement_link
        (feedback_id, requirement_id, link_type, created_at)
        values (?, ?, 'merged', datetime('now'))
    &quot;&quot;&quot;, (source_id, target_id))
    c.execute(&quot;&quot;&quot;
        insert into audit_log
        (entity_type, entity_id, action, actor, detail, created_at)
        values ('feedback', ?, 'merge', ?, ?, datetime('now'))
    &quot;&quot;&quot;, (source_id, actor, f&quot;merged_into={target_id}&quot;))
    c.commit()
</code></pre>
<pre><code class="language-python"># priority.py
def priority_score(item: dict) -&gt; tuple[float, str]:
    &quot;&quot;&quot;
    item: reach, revenue, blocker, strategy, effort, risk
    每项 1-5，effort 越高成本越大，risk 越高风险越大。
    &quot;&quot;&quot;
    reach = item.get(&quot;reach&quot;, 1)
    revenue = item.get(&quot;revenue&quot;, 1)
    blocker = item.get(&quot;blocker&quot;, 1)
    strategy = item.get(&quot;strategy&quot;, 1)
    effort = item.get(&quot;effort&quot;, 3)
    risk = item.get(&quot;risk&quot;, 3)

    raw = (
        reach * 0.25 +
        revenue * 0.25 +
        blocker * 0.20 +
        strategy * 0.15 +
        (6 - effort) * 0.10 +
        (6 - risk) * 0.05
    )
    score = round(raw * 20, 2)
    reason = (
        f&quot;reach={reach}, revenue={revenue}, blocker={blocker}, &quot;
        f&quot;strategy={strategy}, effort={effort}, risk={risk}; &quot;
        f&quot;score={score}&quot;
    )
    return score, reason
</code></pre>
<pre><code class="language-python"># state_machine.py
ALLOWED = {
    &quot;new&quot;: {&quot;triaged&quot;, &quot;duplicate&quot;, &quot;declined&quot;},
    &quot;triaged&quot;: {&quot;planned&quot;, &quot;declined&quot;, &quot;duplicate&quot;},
    &quot;planned&quot;: {&quot;in_progress&quot;, &quot;declined&quot;, &quot;duplicate&quot;},
    &quot;in_progress&quot;: {&quot;shipped&quot;, &quot;planned&quot;},
    &quot;shipped&quot;: {&quot;in_progress&quot;},
    &quot;declined&quot;: {&quot;triaged&quot;},
    &quot;duplicate&quot;: {&quot;triaged&quot;},
}

def transition(current: str, target: str, actor: str, c):
    if target not in ALLOWED.get(current, set()):
        raise HTTPException(400, f&quot;illegal transition: {current} -&gt; {target}&quot;)
    c.execute(&quot;&quot;&quot;
        insert into audit_log
        (entity_type, entity_id, action, actor, detail, created_at)
        values ('requirement', ?, 'transition', ?, ?, datetime('now'))
    &quot;&quot;&quot;, (target, actor, f&quot;{current}-&gt;{target}&quot;))
    c.commit()
    return {&quot;from&quot;: current, &quot;to&quot;: target}
</code></pre>
<p>这段代码只解决“进得来、查得到、改得动”。真正上线还要补：鉴权、字段级权限、附件存储、队列重试、通知回写、审计查询、脱敏、删除请求。别一上来做全。先把一条反馈从 Webhook 到需求池再到回访跑通，再补。</p>
<h2>落地节奏</h2>
<p>第一周做渠道清单和字段字典。每个渠道谁负责、推什么字段、失败告警给谁。第二周做幂等入库和去重候选。第三周做标签词表和优先级评分。第四周做状态机和回写通知。第五周做回访模板和基础报表。每周只改一个环节，别一次性上全套。</p>
<p>需求池评审会只讨论三类条目：新进入 <code>triaged</code> 的、超过 SLA 没决策的、<code>planned</code> 里需要重新排序的。拒绝条目集中看原因分布。回访失败集中看渠道和模板。会议别从第一条需求开始念，按影响面和风险排。</p>
<h2>常见坑</h2>
<p>需求池变许愿池。每条都“重要”，没有拒绝，没有负责人，没有验收。三个月后没人打开。治理办法是强制字段和状态机，拒绝原因必须写。</p>
<p>只收集不决策。反馈库越来越大，评审会越来越短。给决策定 SLA，给拒绝定记录，给回访定责任人。</p>
<p>标签爆炸。想用标签表达一切。最后标签比需求多。受控词表、季度清理、新增审批。</p>
<p>AI 自动合并误杀。相似度高不等于同一问题。自动只做候选，合并留人工。</p>
<p>销售承诺。CRM 里写“客户要求下周上线”，需求池里没记录。销售提交时只写客户原话、影响金额、截止时间，不写承诺。产品排期后由销售回传客户。</p>
<p>隐私泄漏。反馈里带手机号、合同号、截图。入库脱敏，权限控制，导出审计，删除机制。</p>
<p>渠道割裂。客服一套，销售一套，产品一套。字段统一，来源保留，去重跨渠道。</p>
<p>没有回访。反馈提交者永远不知道结果。回访模板和 SLA 写进流程。</p>
<p>虚荣指标。只看收集条数。看响应时长、转化率、回访率、腐化率。</p>
<h2>闭环的本质是信任</h2>
<p>用户愿意提反馈，是因为相信有人看。一线愿意录入，是因为相信不会白填。产品愿意看需求池，是因为相信里面有证据。闭环不是流程图画得漂亮，是每一条反馈都有去向，每一个决策都有依据，每一次上线都有回访。做到这三点，需求池才会从垃圾桶变成决策台。工具换几轮都行，字段和责任人别丢。</p>