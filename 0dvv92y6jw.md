<h1>度量驱动改进：从指标到行动</h1>
<p>很多团队把“度量”做成了报表工程。看板越挂越多，数字越来越花，周一例会还是同一句话：这个指标不太好，大家注意一下。注意什么？谁来做？做到什么程度算完成？没人知道。指标停在那张图上，行动没有发生，改进自然也没有发生。</p>
<p>度量驱动改进的核心很短：让指标触发判断，让判断触发行动，让行动留下验证记录。指标是触发器，不是装饰。仪表盘好看没用，能改变发布决策、排期、代码评审、告警阈值、回滚动作才有用。本文不聊“要建设数据文化”这种空话，直接聊指标怎么选、基线怎么建、行动怎么闭环、代码怎么写、反模式怎么避。</p>
<h2>指标上线前，先写行动假设</h2>
<p>每个指标都该配一句行动假设：“如果这个数字在什么窗口内恶化到什么程度，我们就做什么。”写不出来，先别采集。采集了也没人看，看了也没人动，最后变成“仪表盘坟场”的又一块墓碑。</p>
<p>行动假设要包含四件事：阈值、观察窗口、责任人、动作。例子：变更失败率连续两周高于 15%，暂停高风险发布，负责发布评审的人组织复盘，检查回滚演练和灰度策略。这个假设不完美，至少能执行。指标不是“了解一下”，指标是承诺。</p>
<p>DORA 的官方材料把交付度量放在改进循环里，强调用数据发现问题、验证改动，不主张拿四项指标给个人排名。来源：<a href="https://dora.dev/">DORA 官方指南</a></p>
<h2>指标分三类，别把三类混成一锅</h2>
<p>结果指标看业务和用户得到了什么。支付成功率、下单转化率、可用性、任务完成率。驱动指标看团队能直接影响什么。构建时长、评审等待时间、WIP 数量、错误率、回滚次数。护栏指标看改进有没有带来副作用。延迟、成本、投诉率、测试覆盖率下降、值班打断次数。</p>
<br><a href="https://2te.9zoytm.cn/" target="_blank">https://2te.9zoytm.cn/</a>
<br><a href="https://228.9zoytm.cn/" target="_blank">https://228.9zoytm.cn/</a>
<br><a href="https://2cm.9zoytm.cn/" target="_blank">https://2cm.9zoytm.cn/</a>
<br><a href="https://2kr.9zoytm.cn/" target="_blank">https://2kr.9zoytm.cn/</a>
<br><a href="https://2uw.9zoytm.cn/" target="_blank">https://2uw.9zoytm.cn/</a>
<br><a href="https://243.9zoytm.cn/" target="_blank">https://243.9zoytm.cn/</a>
<br><a href="https://87.9zoytm.cn/" target="_blank">https://87.9zoytm.cn/</a>
<br><a href="https://339.9zoytm.cn/" target="_blank">https://339.9zoytm.cn/</a>
<br><a href="https://1c8.9zoytm.cn/" target="_blank">https://1c8.9zoytm.cn/</a>
<br><a href="https://0ir.9zoytm.cn/" target="_blank">https://0ir.9zoytm.cn/</a>
<br><a href="https://0j0.9zoytm.cn/" target="_blank">https://0j0.9zoytm.cn/</a>
<br><a href="https://0v5.9zoytm.cn/" target="_blank">https://0v5.9zoytm.cn/</a>
<br><a href="https://3ai.7gzpoy.cn/" target="_blank">https://3ai.7gzpoy.cn/</a>
<br><a href="https://1vw.9zoytm.cn/" target="_blank">https://1vw.9zoytm.cn/</a>
<br><a href="https://2nh.7gzpoy.cn/" target="_blank">https://2nh.7gzpoy.cn/</a>
<br><a href="https://4gx.7gzpoy.cn/" target="_blank">https://4gx.7gzpoy.cn/</a>
<br><a href="https://2mr.7gzpoy.cn/" target="_blank">https://2mr.7gzpoy.cn/</a>
<br><a href="https://2r4.9zoytm.cn/" target="_blank">https://2r4.9zoytm.cn/</a>
<br><a href="https://3i4.7gzpoy.cn/" target="_blank">https://3i4.7gzpoy.cn/</a>
<br><a href="https://2hr.9zoytm.cn/" target="_blank">https://2hr.9zoytm.cn/</a>
<br><a href="https://3tf.9zoytm.cn/" target="_blank">https://3tf.9zoytm.cn/</a>
<br><a href="https://2ja.7gzpoy.cn/" target="_blank">https://2ja.7gzpoy.cn/</a>
<br><a href="https://2k2.9zoytm.cn/" target="_blank">https://2k2.9zoytm.cn/</a>
<br><a href="https://26n.7gzpoy.cn/" target="_blank">https://26n.7gzpoy.cn/</a>
<br><a href="https://2e3.9zoytm.cn/" target="_blank">https://2e3.9zoytm.cn/</a>
<br><a href="https://2ta.9zoytm.cn/" target="_blank">https://2ta.9zoytm.cn/</a>
<br><a href="https://2t7.9zoytm.cn/" target="_blank">https://2t7.9zoytm.cn/</a>
<br><a href="https://2nf.9zoytm.cn/" target="_blank">https://2nf.9zoytm.cn/</a>
<br><a href="https://35z.9zoytm.cn/" target="_blank">https://35z.9zoytm.cn/</a>
<br><a href="https://2ex.7gzpoy.cn/" target="_blank">https://2ex.7gzpoy.cn/</a>
<br><a href="https://2fx.9oyxpb.cn/" target="_blank">https://2fx.9oyxpb.cn/</a>
<br><a href="https://0dt.9oyxpb.cn/" target="_blank">https://0dt.9oyxpb.cn/</a>
<br><a href="https://34c.9oyxpb.cn/" target="_blank">https://34c.9oyxpb.cn/</a>
<br><a href="https://2hx.9zoytm.cn/" target="_blank">https://2hx.9zoytm.cn/</a>
<br><a href="https://25x.9zoytm.cn/" target="_blank">https://25x.9zoytm.cn/</a>
<br><a href="https://34h.9zoytm.cn/" target="_blank">https://34h.9zoytm.cn/</a>
<br><a href="https://2ud.9zoytm.cn/" target="_blank">https://2ud.9zoytm.cn/</a>
<br><a href="https://3ck.9zoytm.cn/" target="_blank">https://3ck.9zoytm.cn/</a>
<br><a href="https://373.9zoytm.cn/" target="_blank">https://373.9zoytm.cn/</a>
<br><a href="https://3kh.7gzpoy.cn/" target="_blank">https://3kh.7gzpoy.cn/</a>
<br><a href="https://2c4.9zoytm.cn/" target="_blank">https://2c4.9zoytm.cn/</a>
<br><a href="https://3x5.9zoytm.cn/" target="_blank">https://3x5.9zoytm.cn/</a>
<br><a href="https://3p4.9zoytm.cn/" target="_blank">https://3p4.9zoytm.cn/</a>
<br><a href="https://3kr.7gzpoy.cn/" target="_blank">https://3kr.7gzpoy.cn/</a>
<br><a href="https://25a.9zoytm.cn/" target="_blank">https://25a.9zoytm.cn/</a>
<br><a href="https://36p.9zoytm.cn/" target="_blank">https://36p.9zoytm.cn/</a>
<br><a href="https://2m5.7gzpoy.cn/" target="_blank">https://2m5.7gzpoy.cn/</a>
<br><a href="https://1gf.7gzpoy.cn/" target="_blank">https://1gf.7gzpoy.cn/</a>
<br><a href="https://2he.9zoytm.cn/" target="_blank">https://2he.9zoytm.cn/</a>
<br><a href="https://38i.9zoytm.cn/" target="_blank">https://38i.9zoytm.cn/</a>
<br><a href="https://2jq.7gzpoy.cn/" target="_blank">https://2jq.7gzpoy.cn/</a>
<br><a href="https://2jy.9zoytm.cn/" target="_blank">https://2jy.9zoytm.cn/</a>
<br><a href="https://3wj.9zoytm.cn/" target="_blank">https://3wj.9zoytm.cn/</a>
<br><a href="https://2bi.9zoytm.cn/" target="_blank">https://2bi.9zoytm.cn/</a>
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
<br><a href="https://2hz.4xieoy.cn/" target="_blank">https://2hz.4xieoy.cn/</a><br>
<p>三类指标混在一起，讨论会跑偏。结果指标恶化，团队可能根本控制不了。驱动指标好看，结果指标没动，可能是自嗨。护栏指标缺失，改进容易拿长期质量换短期数字。一个团队同时盯 30 个指标，等于没盯。每季度保留 3 到 5 个核心指标，其他放背景。</p>
<p>SPACE 框架提醒我们，开发者生产力不是单一数字。满意度、绩效、活动、沟通协作、效率五个维度要一起看，活动量尤其不能直接当生产力。来源：<a href="https://queue.acm.org/detail.cfm?id=3454124">SPACE 框架论文</a></p>
<h2>指标树：从业务目标拆到团队动作</h2>
<p>指标树不是画得越大越专业。它的用途是回答“这个团队今天能做什么”。业务目标放顶层，结果指标放第二层，驱动指标放第三层，团队行动放叶子。每一层最多 3 到 5 个节点，再多就砍。</p>
<p>一个电商例子。顶层目标：支付收入稳定增长。结果指标：支付成功率、支付延迟、退款率。驱动指标：支付 API 错误率、依赖超时率、发布失败率、回滚耗时、值班响应时长。团队行动：SLO 告警、发布门禁、依赖降级演练、回滚脚本、错误预算评审。每个叶子指标要有 owner，没有 owner 的指标就是公共厕所，谁都能用，谁都不打扫。</p>
<p>指标树还要标“可控性”。团队完全不可控的指标放观察区，不要放行动区。比如第三方支付通道故障导致的成功率下降，团队能做的是降级、切换、通知，不是“把成功率拉回去”。指标树写清楚这点，复盘时少很多扯皮。</p>
<h2>基线：没有基线，改进就是感觉</h2>
<p>“这个月部署频率提升了”这句话没有意义。上个月是多少？前六个月波动多大？发布窗口、节假日、大促、人员变动有没有影响？没有基线，改进只能靠感觉，感觉最容易骗人。</p>
<p>基线至少采集四周。数据里标注发布日、事故日、节假日、大促、人员休假。看中位数和 P90，不要只看平均值。平均值会被极端值拉偏。周期时间看 P50 和 P85，部署频率看周分布，错误率看滚动窗口。基线不是一次定终身，每季度更新一次。</p>
<p>统计过程控制的老办法在这里很好用：先分清普通波动和异常波动。普通波动别天天报警，异常波动才触发行动。NIST 的统计过程控制手册把控制图、过程能力、异常判定讲得很细，工程团队不需要全学，至少要知道“别对噪声做反应”。来源：<a href="https://www.itl.nist.gov/div898/handbook/">NIST 统计过程控制手册</a></p>
<h2>交付流动：DORA 四项好用，但别神化</h2>
<p>DORA 四项指标很流行：部署频率、变更前置时间、变更失败率、恢复时间。它们好用，因为能同时看速度和稳定性。只追求部署频率，容易忽略变更失败率。只追求变更失败率，团队可能干脆不发布。四项一起看，能减少单指标幻觉。</p>
<p>DORA 四项有边界。它们不衡量产品价值，不衡量用户是否满意，不衡量团队是否疲劳。平台团队、数据团队、嵌入式团队的使用方式也不同。拿四项指标做跨团队排名，很快会变成数字游戏。DORA 官方也强调度量用于改进，不是绩效武器。来源：<a href="https://dora.dev/">DORA 官方指南</a></p>
<p>落地时别一上来就全自动采集。先手工跑两周，确认口径。部署频率按“生产环境有效变更”算，不按 CI 成功次数算。变更前置时间从代码提交算到生产可用，不按合并算。变更失败率要定义“失败”：回滚、热修复、事故、功能关闭都算不算，团队先统一。恢复时间从发现算还是从开始处理算，也要写清楚。口径不清，数字一定打架。</p>
<h2>SPACE：防止“活动量当生产力”</h2>
<p>活动量指标很诱人。提交数、代码行数、PR 数、故事点、工时填报。这些数字容易采集，容易排名，也容易误导。提交数高可能是小步提交，也可能是刷。代码行数高可能是重复，也可能是没人敢删。PR 数高可能是小改动多，也可能是评审质量下降。</p>
<p>SPACE 的价值是逼团队看多维度。满意度可以通过季度短问卷和值班打断次数看。绩效看交付结果和事故复发。活动看提交、评审、部署，但只做背景。沟通协作看评审等待时间、跨团队依赖阻塞时长。效率看周期时间、WIP、环境等待时间。五个维度不需要全部量化，至少要防止一个数字独大。</p>
<p>一个实用做法：每个核心指标旁边放一个“反指标”。部署频率旁边放变更失败率。周期时间旁边放缺陷逃逸率。评审速度旁边放评审缺陷发现率。WIP 下降旁边放积压年龄。反指标不一定要报警，它负责提醒“你是不是在牺牲另一边”。</p>
<h2>SLO 与错误预算：把可靠性变成发布决策</h2>
<p>SLO 不是“我们要 99.99%”的口号。SLI 是测量，SLO 是目标，错误预算是允许犯错的额度。错误预算的作用是让可靠性和发布速度有一个共同语言。预算充足，可以加快发布。预算燃烧太快，先修稳定性。预算不是惩罚团队，是决策工具。</p>
<p>Google SRE 工作手册把 SLO 实施讲得很具体：SLI 要贴近用户体验，SLO 要能指导决策，错误预算要有政策。来源：<a href="https://sre.google/workbook/implementing-slos/">Google SRE SLO 实施指南</a></p>
<p>错误预算政策要写明白。比如支付 API 月度可用性 SLO 99.9%，错误预算 0.1%。快速燃烧率超过 14.4 倍，持续 5 分钟，触发页面告警，暂停非紧急发布。慢速燃烧率超过 6 倍，持续 6 小时，第二天 Review。预算耗尽，冻结高风险变更，只允许修复和回滚。政策不写，错误预算就只是仪表盘上的一个百分比。</p>
<p>Google SRE 的错误预算政策文档给了一个好原则：预算消耗要触发明确动作，不能只用来“展示”。来源：<a href="https://sre.google/workbook/error-budget-policy/">Google SRE 错误预算政策</a></p>
<h2>流动指标：WIP、周期时间、吞吐、积压年龄</h2>
<p>交付流动看四个指标就够了：WIP、周期时间、吞吐、积压年龄。WIP 是在制品数量。周期时间是从开始处理到完成的时间。吞吐是单位时间完成的工作项。积压年龄是排队太久的工作项年龄。四个指标一起看，能发现“忙但不出活”的典型问题。</p>
<p>WIP 限制不是教条。看板方法里，WIP 限制用来暴露瓶颈和减少切换。WIP 太高，周期时间一定变长。WIP 太低，吞吐可能上不去。团队要找到自己的平衡点。Kanban University 的看板资料对 WIP 限制、流动效率、阻塞项有清晰定义。来源：<a href="https://kanban.university/">Kanban University 看板资源</a></p>
<p>周期时间别只报平均值。平均值会掩盖长尾。看 P50 和 P85。P85 很长，说明有一部分工作卡得厉害。积压年龄每周看一次，超过 30 天的工作项要问：还做不做？不做就关掉。关掉也是行动。</p>
<h2>质量指标：别把 bug 数变成个人绩效</h2>
<p>质量指标常见的有缺陷逃逸率、变更失败率、事故复发率、MTTR、测试有效性、评审缺陷发现率。缺陷逃逸率看“上线后才发现的问题占比”。变更失败率看发布质量。事故复发率看复盘有没有真改。MTTR 看恢复能力。测试有效性看测试有没有拦住问题，不只看覆盖率。</p>
<p>bug 数不适合直接做个人绩效。bug 数高可能是测试认真，也可能是模块复杂。bug 数低可能是没人报，也可能是大家不敢报。把 bug 数和奖金挂钩，数据一定失真。质量指标应该用于系统改进：哪个环节漏了？评审、测试、灰度、监控、回滚，哪一层失效？</p>
<p>Google SRE 的无指责复盘文化值得借鉴。复盘关注系统条件和改进项，不搞批斗。来源：<a href="https://sre.google/sre-book/postmortem-culture/">Google SRE 复盘文化</a></p>
<h2>实验与因果：前后对比最容易骗人</h2>
<p>“上线后转化率提升了 3%”先别庆祝。上周有活动，这周没有。渠道结构变了。样本量不够。前端性能也改了。前后对比只能算线索，不能算因果。能做随机实验就做随机实验。不能做，至少找对照组，做准实验，控制关键变量。</p>
<p>A/B 实验要看样本量、随机化、实验周期、护栏指标。样本量不够，别急着下结论。实验周期要覆盖完整业务周期，别拿周一和周日比。护栏指标要提前定：延迟、错误率、退款率、投诉率。实验结果显著但护栏恶化，照样不能全量。</p>
<p>Feature flag 能让实验和发布解耦。先部署代码，再逐步放量，出问题快速关闭。Martin Fowler 的 feature toggle 文章把发布开关、实验开关、权限开关、运维开关分得很清楚，别把所有开关混成一个。来源：<a href="https://martinfowler.com/articles/feature-toggles.html">Martin Fowler Feature Toggles</a></p>
<h2>从指标到行动：开一场有用的度量评审</h2>
<p>度量评审别开成读报表大会。30 分钟够用。议程固定：看三个核心指标趋势，看异常和基线偏差，确认上周行动项，新增行动项，指定 owner 和截止时间。没有行动项的指标讨论，记录为观察，不占用会议时间。</p>
<p>行动项要写进登记表。字段至少包括：指标、观察值、阈值、动作、owner、截止时间、状态、验证结果。每周更新状态。到期没做，会上问原因。做完没效果，复盘假设。有效果，更新基线或调整阈值。行动登记表比仪表盘更能证明“度量驱动”是不是真的。</p>
<p>告警也要服从行动原则。不能行动的告警删掉或降级。能行动的告警写 runbook。Prometheus 的告警实践文档强调告警要可操作、要避免噪音。来源：<a href="https://prometheus.io/docs/practices/alerting/">Prometheus 告警实践</a></p>
<h2>代码示例：把指标接到行动上</h2>
<p>先看一个最小化的部署指标埋点。部署次数和部署耗时分开记，成功失败打标签。标签别放用户 ID、请求 ID 这种高基数字段，Prometheus 会哭。</p>
<pre><code class="language-python">from prometheus_client import Counter, Histogram, start_http_server
import time

DEPLOY_TOTAL = Counter(
    &quot;deploy_total&quot;,
    &quot;部署次数&quot;,
    [&quot;service&quot;, &quot;result&quot;],
)
DEPLOY_DURATION = Histogram(
    &quot;deploy_duration_seconds&quot;,
    &quot;部署耗时&quot;,
    [&quot;service&quot;],
    buckets=(5, 15, 30, 60, 120, 300, 600),
)

def deploy(service, fn):
    start = time.time()
    try:
        fn()
        DEPLOY_TOTAL.labels(service=service, result=&quot;success&quot;).inc()
        return True
    except Exception:
        DEPLOY_TOTAL.labels(service=service, result=&quot;failure&quot;).inc()
        raise
    finally:
        DEPLOY_DURATION.labels(service=service).observe(time.time() - start)

if __name__ == &quot;__main__&quot;:
    start_http_server(9101)
    # deploy(&quot;payment-api&quot;, lambda: ...)
</code></pre>
<p>SLO 查询别只算 5 分钟错误率。错误预算燃烧率要结合短窗口和长窗口。短窗口发现快，长窗口减少抖动。下面是一个快速燃烧率查询，目标可用性 99.9%，错误预算 0.001。</p>
<pre><code class="language-promql">(
  sum(rate(http_requests_total{job=&quot;payment-api&quot;, status=~&quot;5..&quot;}[5m]))
  /
  sum(rate(http_requests_total{job=&quot;payment-api&quot;}[5m]))
) / 0.001
</code></pre>
<p>告警规则写成可执行的样子。告警注释里放 runbook，值班的人知道下一步做什么。没有 runbook 的页面告警，多半会被静音。</p>
<pre><code class="language-yaml">apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: payment-slo
spec:
  groups:
    - name: payment.slo
      rules:
        - alert: PaymentErrorBudgetBurnFast
          expr: |
            (
              sum(rate(http_requests_total{job=&quot;payment-api&quot;, status=~&quot;5..&quot;}[5m]))
              /
              sum(rate(http_requests_total{job=&quot;payment-api&quot;}[5m]))
            ) / 0.001 &gt; 14.4
          for: 2m
          labels:
            severity: page
            team: payments
          annotations:
            summary: &quot;支付 API 错误预算快速燃烧&quot;
            runbook: &quot;https://runbook.example/payment-burn&quot;
</code></pre>
<p>CI 门禁可以接指标。发布前查错误预算燃烧率，超过阈值就停高风险发布。注意别把门禁做成“永远红灯”，阈值和豁免流程要写清楚。</p>
<pre><code class="language-python">import os
import sys
import requests

PROM = os.environ[&quot;PROM_URL&quot;]
QUERY = &quot;&quot;&quot;
(
  sum(rate(http_requests_total{job=&quot;payment-api&quot;, status=~&quot;5..&quot;}[5m]))
  /
  sum(rate(http_requests_total{job=&quot;payment-api&quot;}[5m]))
) / 0.001
&quot;&quot;&quot;

resp = requests.get(
    f&quot;{PROM}/api/v1/query&quot;,
    params={&quot;query&quot;: QUERY},
    timeout=10,
)
resp.raise_for_status()
result = resp.json()[&quot;data&quot;][&quot;result&quot;]
if not result:
    print(&quot;没有查询到数据，检查指标名和标签&quot;)
    sys.exit(1)

burn = float(result[0][&quot;value&quot;][1])
if burn &gt; 14.4:
    print(f&quot;错误预算燃烧率 {burn:.2f}，停止高风险发布&quot;)
    sys.exit(2)

print(f&quot;错误预算燃烧率 {burn:.2f}，允许发布&quot;)
</code></pre>
<p>行动登记表别放 Excel 里靠人催。用一张表记录指标、动作、owner、截止时间，周会直接查未完成项。</p>
<pre><code class="language-sql">CREATE TABLE metric_actions (
  id bigserial PRIMARY KEY,
  metric_key text NOT NULL,
  observed_value numeric,
  threshold numeric,
  action text NOT NULL,
  owner text NOT NULL,
  due_at timestamptz,
  status text DEFAULT 'open',
  created_at timestamptz DEFAULT now()
);

SELECT
  metric_key,
  count(*) FILTER (WHERE status = 'open') AS open_actions,
  avg(extract(epoch FROM (due_at - created_at)) / 86400) AS avg_due_days
FROM metric_actions
GROUP BY metric_key;
</code></pre>
<p>实验分析先看分组样本和转化率，别一上来跑复杂模型。样本量不够，结论写“继续观察”。</p>
<pre><code class="language-sql">SELECT
  variant,
  count(*) AS users,
  sum(converted)::float / count(*) AS cvr
FROM experiment_events
WHERE experiment = 'checkout_v2'
  AND event_time &gt;= now() - interval '14 days'
GROUP BY variant;
</code></pre>
<h2>反模式：指标驱动变指标表演</h2>
<p>第一个反模式是古德哈特定律。指标变成目标，就会被操纵。部署频率可以靠拆小变更刷高，变更失败率可以靠不报事故压低，周期时间可以靠拆任务缩短。对策是配反指标、看分布、抽查口径、定期复盘。</p>
<p>第二个反模式是虚荣指标。注册数、下载数、总提交数、总故事点。这些数字上涨很爽，和用户价值、系统稳定性关系不大。虚荣指标可以放背景，别放决策桌。</p>
<p>第三个反模式是指标打架。平台团队看部署频率，SRE 看变更失败率，产品看上线速度。没有共同目标，大家各刷各的。指标树和错误预算政策能把冲突摆到桌面上。</p>
<p>第四个反模式是仪表盘坟场。看板太多，没人维护，数据源断了也没人知道。每季度删一批指标。删指标不可怕，留着没人看的指标才可怕。</p>
<p>第五个反模式是数据延迟。日级数据开周会，周级数据做发布门禁，都会误事。发布门禁至少分钟级，事故告警秒级到分钟级，业务指标日级或周级。延迟和决策频率要匹配。</p>
<p>第六个反模式是指标考核污染。指标一旦和个人绩效强绑定，数据就会变成谈判材料。DORA 和 SRE 的官方材料都更强调改进循环，而不是个人排名。来源：<a href="https://dora.dev/">DORA 官方指南</a></p>
<h2>一个小团队六周改进案例</h2>
<p>一个 12 人团队，支付相关服务。问题很具体：发布频率低，变更失败率高，值班被打断多。团队先做四周基线。部署频率每周 1.5 次，变更前置时间 P85 九天，变更失败率 22%，错误预算月消耗经常超过 100%。这些数字不好看，但至少能讨论。</p>
<p>第一周选三个核心指标：部署频率、变更失败率、支付 API 错误预算燃烧率。配两个护栏：P85 延迟、值班打断次数。第二周做 WIP 限制，评审中 PR 不超过 8 个，发布前检查清单固定五项。第三周接错误预算告警，快速燃烧暂停非紧急发布。第四周做回滚演练，把回滚脚本从“文档里”搬到流水线。第五周给高风险功能加 feature flag，灰度 5% 到 50% 到 100%。第六周复盘，部署频率到每周 3 次，变更失败率降到 12%，错误预算消耗下降，值班打断没有明显上升。</p>
<p>这个案例不神奇。动作都很土。有效的原因是：指标少、基线清楚、行动有 owner、每周验证。没有搞大平台，没有买新工具，先把发布评审和回滚练熟。</p>
<h2>90 天落地路线</h2>
<p>前 30 天：选三个核心指标，写行动假设，建四周基线，做一张行动登记表。别追求全自动，先手工跑通口径。每周 30 分钟度量评审，只讨论异常和行动项。</p>
<p>31 到 60 天：给一个关键服务上 SLO，配错误预算政策和两条告警。把发布门禁接上燃烧率查询。团队统一变更失败率、周期时间的口径。删掉没人看的看板。</p>
<p>61 到 90 天：做一个改进实验，比如 WIP 限制、灰度发布、评审等待时间优化。实验前写假设，实验后看结果和护栏。复盘有效就固化，无效就回滚。更新基线，淘汰过时指标。</p>
<p>整个过程别追求“指标全覆盖”。一个团队能把三个指标从采集、基线、告警、行动、验证跑通，比挂五十个指标强。可观测性工具负责把数据收齐，OpenTelemetry 的文档对指标、日志、链路的标准有完整说明。来源：<a href="https://opentelemetry.io/docs/">OpenTelemetry 文档</a></p>
<h2>结语</h2>
<p>度量驱动改进不是数据分析部门的专属工作。它发生在发布评审、排期会、值班复盘、代码评审、错误预算政策里。指标少一点，口径清楚一点，行动具体一点，验证认真一点。仪表盘可以继续好看，前提是它真的能让人做点什么。指标不是答案，指标是问题的入口。行动才是改进的开始。</p>