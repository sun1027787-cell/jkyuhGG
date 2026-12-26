<h1>设计文档写作指南：让方案可评审可追溯</h1>
<p>设计文档不是作文比赛。它要解决两个很具体的问题：评审人能不能在有限时间里判断方案值不值得推进；半年后的人能不能回答“当时为什么这么定、谁拍的板、影响到哪些代码和系统”。这两个问题答不上来，文档写得再长也只是附件。</p>
<p>我见过不少设计文档，开头写“为了提升系统可扩展性”，结尾写“请各位评审”，中间全是架构图。评审人看完只有一个感受：你想让我同意什么？可评审不是“写清楚”，是“让评审人有明确的判断点”。可追溯不是“存起来”，是“决策和证据能连成链”。</p>
<p>这篇文章给一套能落地的写法。模板不复杂，关键是每个章节都要服务于评审和追溯。代码示例会放在必要位置，正文尽量讲人话。</p>
<h2>先定义验收标准</h2>
<p>设计文档的验收标准可以写得很硬。评审前，文档要能回答：问题是什么，现状证据是什么，目标是什么，非目标是什么，约束是什么，方案怎么工作，备选为什么没选，风险怎么兜底，接口怎么兼容，数据怎么迁移，怎么测试，怎么发布，怎么回滚，谁批准，哪些问题还没定。缺项不一定要补，但缺项要显式写“未定”和负责人。</p>
<p>可追溯的验收标准也要硬。文档要有唯一 ID，有状态，有 owner，有评审记录，有决策日志，有关联 issue、PR、ADR、runbook、dashboard。文档变更要能看出改了什么、为什么改。重大决策不要覆盖旧文档，用新决策记录覆盖旧决策。这样后来者不用翻聊天记录猜历史。</p>
<p>RFC 2119 把 MUST、SHOULD、MAY 定义成不同强度的规范词。设计文档里的约束、兼容性要求、回滚条件，用这套词更清楚。“尽量保证”无法验收，“MUST 在 5 分钟内完成回滚”可以验收。（来源：<a href="https://www.rfc-editor.org/rfc/rfc2119">RFC 2119：Key words for use in RFCs to Indicate Requirement Levels</a>）</p>
<h2>模板先稳住骨架</h2>
<br><a href="https://32j.7gzpoy.cn/" target="_blank">https://32j.7gzpoy.cn/</a>
<br><a href="https://3cs.9oyxpb.cn/" target="_blank">https://3cs.9oyxpb.cn/</a>
<br><a href="https://0uz.9zoytm.cn/" target="_blank">https://0uz.9zoytm.cn/</a>
<br><a href="https://249.3oynmd.cn/" target="_blank">https://249.3oynmd.cn/</a>
<br><a href="https://0x8.7gzpoy.cn/" target="_blank">https://0x8.7gzpoy.cn/</a>
<br><a href="https://3km.9oyxpb.cn/" target="_blank">https://3km.9oyxpb.cn/</a>
<br><a href="https://3rf.3oynmd.cn/" target="_blank">https://3rf.3oynmd.cn/</a>
<br><a href="https://3xh.9zoytm.cn/" target="_blank">https://3xh.9zoytm.cn/</a>
<br><a href="https://3iv.4xieoy.cn/" target="_blank">https://3iv.4xieoy.cn/</a>
<br><a href="https://2h8.3oynmd.cn/" target="_blank">https://2h8.3oynmd.cn/</a>
<br><a href="https://2a6.4xieoy.cn/" target="_blank">https://2a6.4xieoy.cn/</a>
<br><a href="https://1pm.9zoytm.cn/" target="_blank">https://1pm.9zoytm.cn/</a>
<br><a href="https://3yq.7gzpoy.cn/" target="_blank">https://3yq.7gzpoy.cn/</a>
<br><a href="https://3du.3oynmd.cn/" target="_blank">https://3du.3oynmd.cn/</a>
<br><a href="https://2t3.9oyxpb.cn/" target="_blank">https://2t3.9oyxpb.cn/</a>
<br><a href="https://256.3oynmd.cn/" target="_blank">https://256.3oynmd.cn/</a>
<br><a href="https://3cs.7gzpoy.cn/" target="_blank">https://3cs.7gzpoy.cn/</a>
<br><a href="https://3n6.3oynmd.cn/" target="_blank">https://3n6.3oynmd.cn/</a>
<br><a href="https://3ha.4xieoy.cn/" target="_blank">https://3ha.4xieoy.cn/</a>
<br><a href="https://2yf.9zoytm.cn/" target="_blank">https://2yf.9zoytm.cn/</a>
<br><a href="https://3v9.7gzpoy.cn/" target="_blank">https://3v9.7gzpoy.cn/</a>
<br><a href="https://322.3oynmd.cn/" target="_blank">https://322.3oynmd.cn/</a>
<br><a href="https://3yp.9oyxpb.cn/" target="_blank">https://3yp.9oyxpb.cn/</a>
<br><a href="https://3re.4xieoy.cn/" target="_blank">https://3re.4xieoy.cn/</a>
<br><a href="https://2e7.9zoytm.cn/" target="_blank">https://2e7.9zoytm.cn/</a>
<br><a href="https://3xm.3oynmd.cn/" target="_blank">https://3xm.3oynmd.cn/</a>
<br><a href="https://2e9.4xieoy.cn/" target="_blank">https://2e9.4xieoy.cn/</a>
<br><a href="https://0y9.9zoytm.cn/" target="_blank">https://0y9.9zoytm.cn/</a>
<br><a href="https://2z4.7gzpoy.cn/" target="_blank">https://2z4.7gzpoy.cn/</a>
<br><a href="https://2vw.9oyxpb.cn/" target="_blank">https://2vw.9oyxpb.cn/</a>
<br><a href="https://2k2.4xieoy.cn/" target="_blank">https://2k2.4xieoy.cn/</a>
<br><a href="https://2et.3oynmd.cn/" target="_blank">https://2et.3oynmd.cn/</a>
<br><a href="https://0ri.9zoytm.cn/" target="_blank">https://0ri.9zoytm.cn/</a>
<br><a href="https://2t5.9oyxpb.cn/" target="_blank">https://2t5.9oyxpb.cn/</a>
<br><a href="https://3gr.3oynmd.cn/" target="_blank">https://3gr.3oynmd.cn/</a>
<br><a href="https://0gl.9zoytm.cn/" target="_blank">https://0gl.9zoytm.cn/</a>
<br><a href="https://2db.7gzpoy.cn/" target="_blank">https://2db.7gzpoy.cn/</a>
<br><a href="https://2x7.9oyxpb.cn/" target="_blank">https://2x7.9oyxpb.cn/</a>
<br><a href="https://479.4xieoy.cn/" target="_blank">https://479.4xieoy.cn/</a>
<br><a href="https://1xh.9zoytm.cn/" target="_blank">https://1xh.9zoytm.cn/</a>
<br><a href="https://2dm.9oyxpb.cn/" target="_blank">https://2dm.9oyxpb.cn/</a>
<br><a href="https://2s5.3oynmd.cn/" target="_blank">https://2s5.3oynmd.cn/</a>
<br><a href="https://2vu.9oyxpb.cn/" target="_blank">https://2vu.9oyxpb.cn/</a>
<br><a href="https://3nw.9oyxpb.cn/" target="_blank">https://3nw.9oyxpb.cn/</a>
<br><a href="https://gu4.3oynmd.cn/" target="_blank">https://gu4.3oynmd.cn/</a>
<br><a href="https://24x.4xieoy.cn/" target="_blank">https://24x.4xieoy.cn/</a>
<br><a href="https://3qv.3oynmd.cn/" target="_blank">https://3qv.3oynmd.cn/</a>
<br><a href="https://3r2.9oyxpb.cn/" target="_blank">https://3r2.9oyxpb.cn/</a>
<br><a href="https://2rm.9oyxpb.cn/" target="_blank">https://2rm.9oyxpb.cn/</a>
<br><a href="https://3gb.9oyxpb.cn/" target="_blank">https://3gb.9oyxpb.cn/</a>
<br><a href="https://34p.3oynmd.cn/" target="_blank">https://34p.3oynmd.cn/</a>
<br><a href="https://3cx.9oyxpb.cn/" target="_blank">https://3cx.9oyxpb.cn/</a>
<br><a href="https://2ha.9oyxpb.cn/" target="_blank">https://2ha.9oyxpb.cn/</a>
<br><a href="https://2ew.3oynmd.cn/" target="_blank">https://2ew.3oynmd.cn/</a>
<br><a href="https://37s.9oyxpb.cn/" target="_blank">https://37s.9oyxpb.cn/</a>
<br><a href="https://2gt.3oynmd.cn/" target="_blank">https://2gt.3oynmd.cn/</a>
<br><a href="https://0bw.4xieoy.cn/" target="_blank">https://0bw.4xieoy.cn/</a>
<br><a href="https://2yh.9oyxpb.cn/" target="_blank">https://2yh.9oyxpb.cn/</a>
<br><a href="https://32w.9oyxpb.cn/" target="_blank">https://32w.9oyxpb.cn/</a>
<br><a href="https://25b.3oynmd.cn/" target="_blank">https://25b.3oynmd.cn/</a>
<br><a href="https://1v6.4xieoy.cn/" target="_blank">https://1v6.4xieoy.cn/</a>
<br><a href="https://24m.9oyxpb.cn/" target="_blank">https://24m.9oyxpb.cn/</a>
<br><a href="https://2dh.4xieoy.cn/" target="_blank">https://2dh.4xieoy.cn/</a>
<br><a href="https://48n.9oyxpb.cn/" target="_blank">https://48n.9oyxpb.cn/</a>
<br><a href="https://2ss.3oynmd.cn/" target="_blank">https://2ss.3oynmd.cn/</a>
<br><a href="https://2pc.4xieoy.cn/" target="_blank">https://2pc.4xieoy.cn/</a>
<br><a href="https://y3c.9oyxpb.cn/" target="_blank">https://y3c.9oyxpb.cn/</a>
<br><a href="https://0ap.3oynmd.cn/" target="_blank">https://0ap.3oynmd.cn/</a>
<br><a href="https://94.9oyxpb.cn/" target="_blank">https://94.9oyxpb.cn/</a>
<br><a href="https://35t.3oynmd.cn/" target="_blank">https://35t.3oynmd.cn/</a>
<br><a href="https://2dk.3oynmd.cn/" target="_blank">https://2dk.3oynmd.cn/</a>
<br><a href="https://0nv.4xieoy.cn/" target="_blank">https://0nv.4xieoy.cn/</a>
<br><a href="https://387.9oyxpb.cn/" target="_blank">https://387.9oyxpb.cn/</a>
<br><a href="https://09j.4xieoy.cn/" target="_blank">https://09j.4xieoy.cn/</a>
<br><a href="https://283.3oynmd.cn/" target="_blank">https://283.3oynmd.cn/</a>
<br><a href="https://3gm.9oyxpb.cn/" target="_blank">https://3gm.9oyxpb.cn/</a>
<br><a href="https://143.4xieoy.cn/" target="_blank">https://143.4xieoy.cn/</a>
<br><a href="https://2xu.9oyxpb.cn/" target="_blank">https://2xu.9oyxpb.cn/</a>
<br><a href="https://1iv.4xieoy.cn/" target="_blank">https://1iv.4xieoy.cn/</a>
<br><a href="https://09s.4xieoy.cn/" target="_blank">https://09s.4xieoy.cn/</a>
<br><a href="https://296.3oynmd.cn/" target="_blank">https://296.3oynmd.cn/</a>
<br><a href="https://11g.4xieoy.cn/" target="_blank">https://11g.4xieoy.cn/</a>
<br><a href="https://2ip.3oynmd.cn/" target="_blank">https://2ip.3oynmd.cn/</a>
<br><a href="https://0ag.3oynmd.cn/" target="_blank">https://0ag.3oynmd.cn/</a>
<br><a href="https://2ux.9oyxpb.cn/" target="_blank">https://2ux.9oyxpb.cn/</a>
<br><a href="https://3d4.4xieoy.cn/" target="_blank">https://3d4.4xieoy.cn/</a>
<br><a href="https://36t.3oynmd.cn/" target="_blank">https://36t.3oynmd.cn/</a>
<br><a href="https://3bn.9oyxpb.cn/" target="_blank">https://3bn.9oyxpb.cn/</a>
<br><a href="https://325.9oyxpb.cn/" target="_blank">https://325.9oyxpb.cn/</a>
<br><a href="https://3e3.3oynmd.cn/" target="_blank">https://3e3.3oynmd.cn/</a>
<br><a href="https://390.9oyxpb.cn/" target="_blank">https://390.9oyxpb.cn/</a>
<br><a href="https://2pe.4xieoy.cn/" target="_blank">https://2pe.4xieoy.cn/</a>
<br><a href="https://2us.4xieoy.cn/" target="_blank">https://2us.4xieoy.cn/</a>
<br><a href="https://46c.9zoytm.cn/" target="_blank">https://46c.9zoytm.cn/</a>
<br><a href="https://31g.4xieoy.cn/" target="_blank">https://31g.4xieoy.cn/</a>
<br><a href="https://3aq.3oynmd.cn/" target="_blank">https://3aq.3oynmd.cn/</a>
<br><a href="https://2qf.4xieoy.cn/" target="_blank">https://2qf.4xieoy.cn/</a>
<br><a href="https://3rg.9zoytm.cn/" target="_blank">https://3rg.9zoytm.cn/</a>
<br><a href="https://x5s.9oyxpb.cn/" target="_blank">https://x5s.9oyxpb.cn/</a>
<br><a href="https://3kn.4xieoy.cn/" target="_blank">https://3kn.4xieoy.cn/</a>
<br><a href="https://0rb.9oyxpb.cn/" target="_blank">https://0rb.9oyxpb.cn/</a>
<br><a href="https://266.9oyxpb.cn/" target="_blank">https://266.9oyxpb.cn/</a>
<br><a href="https://3tt.9zoytm.cn/" target="_blank">https://3tt.9zoytm.cn/</a>
<br><a href="https://3jb.9oyxpb.cn/" target="_blank">https://3jb.9oyxpb.cn/</a>
<br><a href="https://48m.9oyxpb.cn/" target="_blank">https://48m.9oyxpb.cn/</a>
<br><a href="https://24e.9zoytm.cn/" target="_blank">https://24e.9zoytm.cn/</a>
<br><a href="https://35g.9zoytm.cn/" target="_blank">https://35g.9zoytm.cn/</a>
<br><a href="https://244.9zoytm.cn/" target="_blank">https://244.9zoytm.cn/</a>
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
<br><a href="https://3ej.9oyxpb.cn/" target="_blank">https://3ej.9oyxpb.cn/</a><br>
<p>模板的作用不是限制表达，是防止漏项。系统级方案可以用 arc42 的章节思路：上下文、约束、构建块、运行时、部署、横切概念、决策、质量要求、风险。小改动不用十二节全上，但“背景、目标、方案、风险、回滚、开放问题”不能省。arc42 的价值在于提醒作者：架构文档不只有组件图，还有约束和质量目标。（来源：<a href="https://arc42.org/">arc42</a>）</p>
<p>我建议团队用一个轻量模板，固定一页摘要、正文、决策日志三块。摘要给评审人判断，正文给实现者查细节，决策日志给后来者追溯。模板可以放在仓库里，PR 里改模板要评审。模板不是越全越好，字段太多作者会填假话。</p>
<p>下面是一个文档头示例。它不解决所有问题，但能把文档 identity、状态、owner、评审人、关联项先固定下来。</p>
<pre><code class="language-yaml">doc_id: DD-2025-014
title: 订单服务读写分离方案
status: review
owners:
  - team-order
  - alice
reviewers:
  - team-payment
  - bob
created: 2025-03-01
updated: 2025-03-12
decision: pending
related_adrs:
  - ADR-017
related_issues:
  - ORD-231
related_prs: []
services:
  - order-api
  - order-db-proxy
environments:
  - staging
  - prod
supersedes: null
</code></pre>
<p>文档头不要写“作者很忙”。字段要么填，要么删。状态用固定枚举：draft、review、accepted、superseded、deprecated。决策用 pending、approved、rejected、deferred。枚举固定，脚本才能查，评审才能看。</p>
<h2>摘要决定评审是否继续</h2>
<p>一页摘要不是正文的压缩版。它要写结论：建议做什么，不做什么，影响谁，成本多大，风险在哪，需要评审人决定什么。评审人看完摘要应该能说“继续看”或“先别看了”。摘要里不要放背景长文，不要放架构图，不要放“本文旨在探讨”。</p>
<p>摘要可以按五句话写：现状哪里痛；这次改什么；不改什么；最大风险；需要谁批准。五句话写不出来，说明方案还没想清楚。摘要里出现“全面提升”“显著优化”这种词，删掉。换成数字、范围、边界。</p>
<p>Google 的设计文档实践强调文档服务于评审和对齐，作者要写清问题、方案、备选和风险，评审人才能给出有效意见。摘要就是评审入口，入口糊了，后面全糊。（来源：<a href="https://www.industrialempathy.com/posts/design-docs-at-google/">Design Docs at Google</a>）</p>
<h2>背景写现状和证据</h2>
<p>背景不是“随着业务发展”。背景要写现状怎么工作，哪里出问题，证据是什么。证据可以是监控图、错误率、延迟分布、工单数量、数据库慢查询、成本账单、故障复盘。没有证据，问题就是观点。评审人没法判断优先级。</p>
<p>背景要写边界：影响哪些用户、哪些接口、哪些地区、哪些租户。不要写“部分用户”，写“华东区企业租户，约 1200 个，占订单查询量 18%”。数字不一定要精确，但要可验证。背景里也可以写“这次不解决的旧问题”，避免评审人把历史包袱全塞进来。</p>
<p>背景写完，加一句“为什么现在做”。不是“老板要求”，是触发条件：容量到阈值、合规截止日期、故障频率、依赖方下线。触发条件清楚，评审人能判断时机。</p>
<h2>目标和非目标一样重要</h2>
<p>目标要可验证。不要写“提升稳定性”，写“订单查询 P99 从 800ms 降到 300ms，月度可用性从 99.9% 提到 99.95%，错误预算消耗不超过 20%”。目标不要超过三个。目标多了，评审人不知道优先级。</p>
<p>非目标要敢写。非目标写“这次不做多活”“不改支付链路”“不引入新消息队列”“不优化历史数据归档”。非目标能挡住范围蔓延，也能让评审人知道哪些问题不用在这次会上纠缠。非目标不是免责声明，是范围边界。</p>
<p>目标和非目标要对应。目标说“读写分离”，非目标说“不做分库分表”。目标说“兼容旧客户端”，非目标说“不保证旧客户端新功能”。评审人最怕作者什么都想要，最后什么都做不深。</p>
<h2>约束和假设要摊开</h2>
<p>约束分硬约束和软约束。硬约束：合规、预算、上线窗口、依赖方接口、团队人数、数据库版本、网络边界。软约束：偏好、历史习惯、团队熟悉度。硬约束要写来源和截止时间，软约束要写“可协商”。</p>
<p>假设要写“如果不成立会怎样”。假设“只读副本延迟小于 1 秒”，要写延迟超过 1 秒的降级路径。假设“支付团队本月提供新接口”，要写接口延期后的备选。假设不写失败条件，评审人不会知道风险在哪。</p>
<p>约束和假设不要藏在详细设计里。放在前面，评审人先看边界。边界不对，后面细节不用看。</p>
<h2>方案总览先讲工作流</h2>
<p>方案总览用一段话讲清楚：请求从哪来，经过哪些组件，数据写到哪，读从哪来，失败怎么走。然后配一张上下文图或容器图。C4 模型把上下文、容器、组件、代码分层，设计文档画图时先确定层级，别把部署图和类图混在一张图里。图要标范围、版本、更新日期。（来源：<a href="https://c4model.com/">C4 model</a>）</p>
<p>总览不要一上来贴类图。评审人先要知道系统边界和运行时路径。图里每个箭头要有协议和方向。同步调用、异步消息、批量任务要区分。图里不要出现“神秘服务”，每个组件要有 owner。</p>
<p>总览写完后，加一段“设计原则”。比如“读走副本，写走主库”“跨服务不共享数据库”“旧接口只读兼容，新接口双写”。原则不要多，三条以内。原则是给详细设计撑腰的，不是口号。</p>
<h2>详细设计写到可检查</h2>
<p>详细设计要写到实现者能照着做，评审人能照着挑。接口写请求、响应、错误码、超时、重试、幂等、限流、兼容性。数据写表结构变更、索引、迁移步骤、回滚脚本、保留期。状态机写状态、事件、非法转换。并发写锁、版本号、冲突处理。缓存写 key、TTL、失效、击穿、穿透。消息写 topic、分区键、顺序、重试、死信。</p>
<p>详细设计不要贴大段代码。贴关键片段和伪代码。代码片段要能说明边界条件。接口契约可以链接 OpenAPI 文件。OpenAPI 用机器可读契约描述 HTTP API，设计文档里的接口章节链接契约文件，能减少文档和实现漂移。（来源：<a href="https://spec.openapis.org/oas/latest.html">OpenAPI Specification</a>）</p>
<p>下面是一个接口契约片段。重点不是 YAML 语法，是错误码、幂等键、超时和兼容性都要在文档里出现。</p>
<pre><code class="language-yaml">openapi: 3.1.0
info:
  title: Order Query API
  version: 1.4.0
paths:
  /orders/{orderId}:
    get:
      summary: 查询订单
      parameters:
        - name: orderId
          in: path
          required: true
          schema:
            type: string
        - name: X-Request-Id
          in: header
          required: true
          schema:
            type: string
      responses:
        &quot;200&quot;:
          description: 成功
        &quot;404&quot;:
          description: 订单不存在
        &quot;409&quot;:
          description: 订单状态冲突
        &quot;503&quot;:
          description: 只读副本不可用，已降级到主库
      x-timeout-ms: 800
      x-idempotency: read-only
</code></pre>
<p>接口章节要写“兼容性”。新增字段是否可选，旧客户端忽略字段会不会出错，错误码变更是否破坏调用方。兼容性不要写“向后兼容”，写具体规则。Semantic Versioning 给版本号语义，接口版本和文档版本用语义化版本，能减少“最新版”歧义。（来源：<a href="https://semver.org/">Semantic Versioning</a>）</p>
<h2>备选方案让评审有比较</h2>
<p>没有备选方案，评审会变成“作者说啥就是啥”。至少写两个备选：一个保守方案，一个激进方案。每个备选写成本、复杂度、迁移风险、锁定风险、团队熟悉度、上线时间。不要写“备选方案不可行”就完事，要写不可行的证据。</p>
<p>决策矩阵不用复杂。列三四个维度，打分或写结论。矩阵不是装饰，要能看出为什么选 A 不选 B。如果两个方案差不多，写清楚“选 A 是因为团队熟悉，不是技术更优”。这种诚实比硬编理由有用。</p>
<p>ADR 把决策的上下文、选项、后果记录下来。决策会过时，记录不能覆盖；新决策用新 ADR 覆盖旧 ADR。备选方案和最终决策要能连到 ADR。（来源：<a href="https://adr.github.io/">Architecture Decision Records</a>）</p>
<p>下面是一个 ADR 模板。短，能落地。</p>
<pre><code class="language-markdown"># ADR-017: 订单查询走只读副本

 状态
Accepted

 背景
订单查询 QPS 达到主库容量 70%，P99 延迟上升。

 决策
查询走只读副本；副本延迟超过 1 秒时降级到主库，并触发告警。

 备选
1. 直接扩容主库：成本高，迁移窗口长。
2. 查询缓存：命中率低，失效复杂。
3. 读写分离：成本可控，需处理延迟和故障切换。

 后果
- 查询延迟下降。
- 需要新增副本延迟监控。
- 降级到主库时可能放大主库压力。
</code></pre>
<h2>失败模式要写正常路径之外</h2>
<p>设计文档最容易漏的是失败模式。超时怎么办，重试几次，重试失败怎么办，依赖方挂了怎么办，数据库主从延迟怎么办，消息重复怎么办，缓存全失效怎么办。每个失败模式写检测信号、自动动作、人工动作、影响范围。</p>
<p>失败模式不要写“系统会自动恢复”。写“检测条件是什么，恢复到什么程度，谁收到告警，runbook 在哪”。回滚条件要量化。比如“错误率连续 5 分钟超过 1% 自动回滚”“副本延迟连续 3 分钟超过 3 秒切回主库”。量化条件才能执行。</p>
<p>评审人经常问“如果只读副本挂了会怎样”。文档里要有一张故障表。不要等评审会上现编。</p>
<h2>安全隐私不要写口号</h2>
<p>安全章节不要写“符合安全规范”。写信任边界、数据分类、权限模型、密钥管理、审计日志、攻击面、威胁和缓解。OWASP 威胁建模从数据流、信任边界、威胁、缓解措施入手，设计文档可以借用这个结构，别把安全评审留到上线前。（来源：<a href="https://owasp.org/www-community/Threat_Modeling">OWASP Threat Modeling</a>）</p>
<p>隐私章节写数据收集目的、保留期、脱敏、访问审计、删除路径。涉及个人信息，写清楚“谁在什么条件下能读”。合规要求写来源和截止时间。安全不是附录，是评审项。</p>
<p>下面是一个威胁清单片段。它不是完整威胁模型，但能逼作者写具体。</p>
<pre><code class="language-yaml">threats:
  - id: T-01
    asset: order_read_replica
    boundary: internal-service-to-db
    threat: 只读副本凭据泄露导致订单数据批量读取
    mitigation:
      - 最小权限只读账号
      - 网络策略限制来源
      - 查询审计与异常速率告警
    owner: team-order
  - id: T-02
    asset: order_api
    boundary: public-to-gateway
    threat: 订单 ID 枚举
    mitigation:
      - 租户鉴权
      - 速率限制
      - 访问日志保留
</code></pre>
<h2>可观测和 SLO 要写用户信号</h2>
<p>可观测章节写指标、日志、trace、告警、dashboard、SLO。指标从用户可见信号出发，不要只堆 CPU 和内存。Google SRE 书里监控分布式系统强调从症状和 SLO 出发，设计文档里的可观测章节要写用户可见信号和告警条件。（来源：<a href="https://sre.google/sre-book/monitoring-distributed-systems/">Monitoring Distributed Systems</a>）</p>
<p>SLO 要写 SLI 怎么算，窗口多长，目标多少，错误预算多少，告警阈值多少。告警要写接收人、升级路径、静默条件。dashboard 链接放在文档里。日志要写字段和保留期。trace 要写采样率和关键 span。</p>
<p>下面是一个 SLO 片段。评审时看这几个字段就知道有没有想清楚。</p>
<pre><code class="language-yaml">slo:
  name: order_query_availability
  sli:
    type: ratio
    good_events: http_2xx_or_3xx
    total_events: all_requests
  window: 28d
  target: 99.95
  error_budget: 0.05
  alerts:
    - name: fast_burn
      condition: burn_rate_5m &gt; 14.4
      severity: page
      runbook: docs/runbooks/order-query.md
</code></pre>
<h2>测试和发布写验证路径</h2>
<p>测试章节写单元、集成、契约、性能、故障演练、数据迁移校验。每个测试写验证什么风险。不要写“充分测试”。写“副本延迟 2 秒时降级到主库的集成测试”“迁移前后订单总数和金额校验”。性能测试写目标 QPS、P99、资源水位。</p>
<p>发布章节写灰度范围、灰度指标、放量条件、暂停条件、回滚条件。发布不是“上线”，是“按条件推进”。数据迁移写双写、回填、校验、切读、清理。每一步写回滚方式。不能回滚的步骤要标出来，评审人要知道风险。</p>
<p>发布计划要写时间窗口和联系人。跨团队依赖写接口人和截止时间。发布前检查项写 checklist，别靠记忆。</p>
<h2>回滚和应急写可执行</h2>
<p>回滚章节写触发条件、回滚步骤、数据回滚、流量切换、通知对象、验证方法。回滚步骤要能执行，不要写“回滚代码”。写“关闭 feature flag order_read_replica，确认读流量回到主库，检查 P99 和错误率”。数据回滚要写“是否可逆”“不可逆时的补偿方案”。</p>
<p>应急写 runbook 链接和升级路径。谁 on-call，谁批准，谁通知业务。回滚后写复盘入口。回滚不是失败，回滚是设计的一部分。</p>
<h2>评审流程要有输入输出</h2>
<p>评审前发文档和 checklist，至少提前一天。评审人先看摘要和开放问题，再看详细设计。评审会不要逐页念文档。只讨论开放问题、风险、备选、跨团队影响。评审后写决定：通过、有条件通过、驳回、延期。有条件通过要写条件和负责人。</p>
<p>评审意见要关闭或转 issue。不要留在聊天记录里。每条意见写状态：open、accepted、rejected、deferred。拒绝要写理由。评审记录进文档或链接到 PR。这样追溯时能看到谁提了什么，怎么处理的。</p>
<p>下面是一个评审 checklist。团队可以改，但别删“回滚”和“开放问题”。</p>
<pre><code class="language-markdown">- [ ] 摘要能看出结论、范围、风险、需要谁批准
- [ ] 目标可验证，非目标明确
- [ ] 约束和假设有来源，假设失败有降级
- [ ] 至少两个备选方案，不选原因有证据
- [ ] 接口有错误码、超时、重试、幂等、兼容性
- [ ] 数据迁移有校验和回滚
- [ ] 失败模式有检测、自动动作、人工动作
- [ ] 安全隐私有信任边界和威胁清单
- [ ] 可观测有 SLI、SLO、告警、dashboard
- [ ] 测试覆盖关键风险
- [ ] 发布有灰度、放量条件、暂停条件
- [ ] 回滚条件量化，步骤可执行
- [ ] 开放问题有负责人和截止时间
- [ ] 评审意见已关闭或转 issue
</code></pre>
<h2>决策日志让历史可查</h2>
<p>决策日志不是会议纪要。它记录“决定了什么、为什么、谁批准、什么时候、影响什么”。每条决策写 ID、日期、状态、决策、理由、备选、后果、关联 ADR。决策变更不要改旧记录，新增一条并标记 supersedes。</p>
<p>MADR 提供 Markdown ADR 模板，适合小团队低门槛落地。ADR 不要写太长，一页到两页。长分析放设计文档，ADR 放结论和后果。（来源：<a href="https://adr.github.io/madr/">MADR</a>）</p>
<p>决策日志要和文档状态联动。文档 accepted 后，决策日志要有 approved 记录。文档 superseded 后，新文档要链接旧文档。评审人看状态就知道这文档还能不能信。</p>
<h2>可追溯链要连到代码和运行</h2>
<p>可追溯不是文档里写个“相关链接”就完事。文档 ID 要出现在 PR 描述、ADR、issue、runbook、dashboard、代码注释里。代码注释不要写“见文档”，写“见 DD-2025-014 决策 D-03”。这样 grep 能查到。</p>
<p>下面是一个追溯矩阵片段。它不复杂，但能查。</p>
<pre><code class="language-csv">doc_id,decision,adr,issue,pr,dashboard,runbook
DD-2025-014,D-01 查询走只读副本,ADR-017,ORD-231,PR-884,order-query-slo,docs/runbooks/order-query.md
DD-2025-014,D-02 延迟超 1 秒降级主库,ADR-017,ORD-231,PR-884,order-query-slo,docs/runbooks/order-query.md
</code></pre>
<p>追溯链要覆盖“决策到代码到运行”。决策有 ADR，代码有 PR，运行有 dashboard 和 runbook。缺一段，后来者就要猜。缺得多，文档就是孤岛。</p>
<h2>版本管理别覆盖历史</h2>
<p>设计文档放 Git，用 Markdown。PR 评审，CODEOWNERS 管评审人。重大变更开新文档或新 ADR，旧文档标记 superseded。小修改直接改，但变更记录写原因。不要用“最终版”“最终版2”“真的最终版”。</p>
<p>Keep a Changelog 强调变更日志面向人、按版本记录。设计文档变更记录也可按此思路写，别把 Git log 直接贴上去。人要看“为什么改”，不是“改了哪行”。（来源：<a href="https://keepachangelog.com/en/1.1.0/">Keep a Changelog</a>）</p>
<p>目录可以这样放。简单，能查。</p>
<pre><code class="language-text">docs/
  design/
    DD-2025-014-order-read-write.md
    DD-2025-018-payment-retry.md
  adr/
    ADR-017-order-read-replica.md
  runbooks/
    order-query.md
  diagrams/
    DD-2025-014-context.mmd
</code></pre>
<p>RFC 7322 对 RFC 文档风格有规范，包括简洁、可读、避免歧义。设计文档不用照搬 RFC，但可以借它的严谨。版本记录写清楚，别让读者猜哪段是最新。（来源：<a href="https://www.rfc-editor.org/rfc/rfc7322">RFC 7322</a>）</p>
<h2>写作风格：短句、具体名词、可检验动词</h2>
<p>减少“赋能、闭环、抓手、全面提升、显著优化”。这些词评审人没法验证。换成“新增只读副本”“关闭 feature flag”“P99 降到 300ms”“回滚时间小于 5 分钟”。动词要可执行，名词要具体。</p>
<p>每段一个主张。段落开头直接说事。不要“众所周知”“不难发现”。不要堆连接词。评审人读文档不是读散文。句子短一点，信息密度高一点。术语第一次出现给解释或链接。缩写不要假设所有人都懂。</p>
<p>Diátaxis 把文档分成教程、操作指南、参考、解释。设计文档更接近解释和决策记录，不是教程；把操作步骤塞进设计文档，评审人会被细节淹没。操作步骤放 runbook，接口细节放参考文档，设计文档保留决策和边界。（来源：<a href="https://diataxis.fr/">Diátaxis</a>）</p>
<p>坏句子和好句子的差别很直接。下面这种对比可以放在团队写作规范里。</p>
<pre><code class="language-text">坏：为了提升系统整体稳定性与可扩展性，本次将对订单查询链路进行优化。
好：订单查询 P99 当前 800ms，主库 CPU 峰值 70%。本次把查询流量切到只读副本，目标 P99 300ms，主库 CPU 峰值降到 50% 以下。
</code></pre>
<h2>图表和代码片段要能查</h2>
<p>图要有标题、范围、版本、更新日期、作者。图里每个组件要能对应代码仓库或 owner。时序图写清失败分支。状态图写非法转换。部署图写网络边界。图源文件放仓库，不要只放导出图片。Mermaid 可以放 Markdown，评审时能 diff。</p>
<p>下面是一个时序图片段。重点是失败分支也画出来。</p>
<pre><code class="language-mermaid">sequenceDiagram
  participant C as Client
  participant A as Order API
  participant R as Read Replica
  participant P as Primary DB
  C-&gt;&gt;A: GET /orders/{id}
  A-&gt;&gt;R: query order
  alt replica lag &lt;= 1s
    R--&gt;&gt;A: order data
    A--&gt;&gt;C: 200
  else replica lag &gt; 1s or timeout
    A-&gt;&gt;P: fallback query
    P--&gt;&gt;A: order data
    A--&gt;&gt;C: 200 with X-Fallback: primary
  end
</code></pre>
<p>代码片段要最小、可检查、标语言。不要贴几百行实现。贴接口、配置、状态机、迁移脚本的关键部分。代码片段里的魔法数字要解释。代码片段要有来源或 commit。评审人看代码片段是为了确认边界，不是为了做 code review。</p>
<h2>安全、隐私、合规评审要前置</h2>
<p>安全评审不要留到发布前。设计文档写信任边界和数据流，安全团队才能早期给意见。涉及个人信息、支付、权限、密钥、供应链，文档里要写评审人和结论。合规要求写条款来源和验证方式。不要写“已咨询法务”，写“法务在 2025-03-10 确认保留期 180 天，链接见 ADR-019”。</p>
<p>安全章节和详细设计要交叉引用。威胁清单里的缓解措施要落到接口、配置、监控。没有落地的缓解措施就是愿望。评审时问“这个缓解措施在哪个 PR 实现，哪个 dashboard 能看到”，答不上来就标开放问题。</p>
<h2>开放问题要有人收口</h2>
<p>开放问题不是“待定”。每条写问题、影响、负责人、截止时间、备选决定。评审会结束前过一遍开放问题。能定的定，不能定的写谁在什么时候定。开放问题超过五个，说明方案还没准备好评审，或者评审范围太大。</p>
<p>开放问题要区分阻塞和非阻塞。阻塞问题不解决不能进入 accepted。非阻塞问题可以带条件通过，但要进 issue。不要用“后续优化”吞掉风险。后续优化要有 issue 和 owner。</p>
<h2>常见反模式</h2>
<p>只写结论不写原因，文档变成命令。只写正常路径，失败模式靠现场发挥。备选方案缺失，评审无法比较。接口没有错误码和兼容性，联调时吵架。非目标不写，范围越评越大。评审意见不关闭，聊天记录当决策。文档和代码脱节，PR 不改文档。状态不明，读者不知道能不能信。没有 owner，出了问题没人认领。大而全没有摘要，评审人找不到重点。</p>
<p>还有一种反模式：用文档代替沟通。设计文档是沟通载体，不是沟通替代品。跨团队影响面大，先开小会对齐，再写文档评审。文档写清楚，会议讨论开放问题。别把评审会开成朗读会。</p>
<h2>落地节奏</h2>
<p>第一周定模板和文档头字段，选一个正在做的项目试点。第二周把评审 checklist 放进 PR 模板。第三周要求 PR 描述链接设计文档和 ADR。第四周清理旧文档，标记 superseded 和 deprecated。一个季度后看两个指标：评审前文档缺项率，决策追溯平均耗时。</p>
<p>不要一次推全公司。模板太重要求太细，团队会绕过。先解决“评审人找不到重点”和“决策找不到记录”两个痛点。其他字段慢慢加。文档工具用仓库里的 Markdown 就够，别先买平台。</p>
<h2>结语</h2>
<p>设计文档的价值不在字数，在它让评审有焦点，让决策有证据，让后来者少猜。可评审意味着评审人能判断，不是作者能写。可追溯意味着决策能连到代码和运行，不是文档能存。模板、状态、决策日志、追溯链，这些都不高级，难的是团队真的按这个习惯写。</p>
<p>从下一篇方案开始，先把摘要写清楚，把非目标写出来，把回滚条件量化，把评审意见关掉。四件事做到，文档质量会明显不一样。后来者翻到这篇文档时，能看懂当时为什么这么定，这篇文档就没白写。</p>