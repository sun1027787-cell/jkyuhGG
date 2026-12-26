<h1>数据保留合规：留存期限与销毁流程（工程落地版）</h1>
<p>上周有个读者给我看他们的清理脚本。脚本每天跑，删的是 <code>users</code> 表里 <code>deleted_at</code> 超过 180 天的行。看起来很勤快。问了三句就露馅：备份里还有，Elasticsearch 索引里还有，客服工单附件里还有，数仓宽表里还有，对象存储的冷归档里还有。主库删了，等于没删。合规同学要的也不是“脚本跑过”，而是“到期数据被识别、被限制、被销毁、留下证据、能被复核”。</p>
<p>这篇文章写给三类人：负责数据平台的工程师、负责合规和隐私的同事、被审计问过“你们到底留多久”的负责人。内容不是法律意见，具体期限要你们法务按业务和辖区确认。文章重点放在两件事：留存期限怎么定，销毁流程怎么做成可执行、可审计、可复现的工程系统。</p>
<h2>先把几个词说清楚</h2>
<p>保留期限不是“数据最多能放多久”这么简单。它包含业务目的、法定义务、合同约定、诉讼时效、行业监管、安全日志要求。期限到了，处理方式也不一定是立刻物理删除。有的数据要归档，有的要冻结，有的要限制访问，有的要保留元数据，有的要等诉讼保全结束。</p>
<p>删除和销毁也不是一回事。逻辑删除只是打标记，数据还在；数据库 <code>DELETE</code> 可能只是标记页可复用；备份里的副本可能还在；对象存储的版本控制可能还留着旧版本；SSD 的磨损均衡让覆写变得复杂。销毁要回答的是：数据是否已经不可检索、不可恢复、不可被未授权访问，是否有记录，是否有验证。</p>
<p>《个人信息保护法》第19条把保存期限压到“实现处理目的所必要的最短时间”，法律、行政法规另有规定的除外。第47条又规定，处理目的已实现、无法实现、保存期限届满、个人撤回同意、处理者违法或违约处理等情形下，处理者应当主动删除；未删除的，个人有权请求删除。法律、行政法规规定的保存期限未届满，或者删除从技术上难以实现的，应当停止除存储和必要安全保护之外的处理。来源：<a href="http://www.npc.gov.cn/npc/c30834/202108/a8c4e3672c74491a80b53a172bb753fe.shtml">《中华人民共和国个人信息保护法》</a></p>
<p>GDPR 第5条第1款(e)项也是同一思路：个人数据保存时间不得超过处理目的所需。第17条给了删除权，但不是无条件删除，里面有很多例外。工程系统不能把“用户点了删除”直接翻译成“全库物理删除”，也不能把“法务说先别删”翻译成“什么都不做”。中间要有限制处理、冻结、审批、例外记录。来源：<a href="https://gdpr-info.eu/art-5-gdpr/">GDPR Article 5</a>、<a href="https://gdpr-info.eu/art-17-gdpr/">GDPR Article 17</a></p>
<h2>法律底线不是一句“最小必要”</h2>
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
<br><a href="https://4cf.9oyxpb.cn/" target="_blank">https://4cf.9oyxpb.cn/</a><br>
<p>中国法下，个人信息处理要遵循合法、正当、必要、诚信，目的明确、直接相关、最小范围。民法典第1035条也强调合法、正当、必要，不得过度处理。来源：<a href="http://www.npc.gov.cn/npc/c30834/202006/75ba6483b8344591abd07917e1d25cc8.shtml">《中华人民共和国民法典》</a></p>
<p>数据安全法第21条建立数据分类分级保护制度。落到保留策略上，分类分级不是文档里的标签，而是决定“谁能看、留多久、怎么删、删到什么程度”的输入。重要数据、核心数据、敏感个人信息、一般个人信息、公开数据，策略不可能一样。来源：<a href="http://www.npc.gov.cn/npc/c30834/202106/7c9af12f51334a73b56d7938f99a788a.shtml">《中华人民共和国数据安全法》</a></p>
<p>网络安全法第21条要求采取监测、记录网络运行状态、网络安全事件的技术措施，并按照规定留存相关网络日志不少于六个月。注意，这是“不少于”，不是“只留六个月”。有些行业、有些系统、有些安全事件调查需要更久。日志里常带手机号、身份证号、IP、设备 ID，不能因为“日志不是业务库”就把它排除在保留策略之外。来源：<a href="http://www.npc.gov.cn/npc/c30834/201611/270b43e8b35e4f7ea98502b6f0e26f8a.shtml">《中华人民共和国网络安全法》</a></p>
<p>个人信息保护法第51条要求处理者根据处理目的、处理方式、个人信息种类、对个人权益的影响、安全风险采取安全措施。第55条要求处理敏感个人信息、自动化决策、委托处理、向他人提供、公开、跨境等场景事前做个人信息保护影响评估并记录。保留期限和销毁流程，应该出现在影响评估、处理记录、数据清单里，不能只存在于运维脑子和工单里。来源：<a href="http://www.npc.gov.cn/npc/c30834/202108/a8c4e3672c74491a80b53a172bb753fe.shtml">《中华人民共和国个人信息保护法》</a></p>
<h2>留存期限怎么定：别拍脑袋</h2>
<p>我建议每个数据集都回答五个问题。处理目的是什么，目的实现后还需要多久。有没有法律、行政法规、行业监管明确要求保存。有没有合同约定或对客户的承诺。诉讼时效、争议处理、审计追溯需要多久。安全日志、风控、反欺诈、反洗钱等场景有没有单独要求。五个答案写进策略，不要只写“180天”。</p>
<p>期限来源要可追溯。法务给依据，业务给目的，安全给日志要求，财务给凭证要求，工程给技术限制。最后落成一张表：数据集、字段范围、分类分级、法律依据、业务目的、起算时间、保留期限、到期动作、例外条件、责任人、审批记录。没有这张表，后面的自动清理就是盲删。</p>
<p>起算时间经常被写错。订单数据从下单日算，还是从订单完成日算，还是从退款期结束算。客服录音从通话日算，还是从工单关闭日算。日志从产生日算，还是从最后一次访问算。员工数据从离职日算，还是从劳动仲裁时效结束算。起算点不同，清理结果差很多。策略配置里必须写清楚 <code>retention_start_event</code>，不能只写天数。</p>
<p>诉讼时效也要纳入。民法典第188条普通诉讼时效期间为三年，法律另有规定的除外。不是说所有数据都留三年，而是说争议处理可能需要的证据要评估。合同、订单、支付、交付、验收、沟通记录，可能要覆盖争议周期。来源：<a href="http://www.npc.gov.cn/npc/c30834/202006/75ba6483b8344591abd07917e1d25cc8.shtml">《中华人民共和国民法典》</a></p>
<p>法定义务和删除请求会冲突。用户要求删除，但税务、会计、劳动、网络安全日志、诉讼保全又要求保留。这时不能简单拒绝，也不能假装没看见。PIPL第47条给了“停止除存储和必要安全保护之外的处理”的路径。工程上要能“冻结”：标记保留依据、限制访问、停止业务使用、禁止再分发、到期后自动复核。来源：<a href="http://www.npc.gov.cn/npc/c30834/202108/a8c4e3672c74491a80b53a172bb753fe.shtml">《中华人民共和国个人信息保护法》</a></p>
<h2>数据地图和保留标签：先知道数据在哪</h2>
<p>清理脚本失败，八成不是 SQL 写错，是数据地图不全。主库、从库、备份、归档、对象存储、日志平台、搜索索引、缓存、消息队列、数据仓库、数据湖、报表快照、BI 抽取、测试环境、第三方 SaaS、工单附件、邮件、纸质档案。每多一个副本，就多一个销毁盲区。</p>
<p>数据地图至少要有：系统、数据集、表/索引/桶、字段、分类分级、处理目的、保留规则、到期动作、责任人、下游副本、备份策略、跨地域信息。字段级标签很重要。同一个 <code>orders</code> 表，订单号、金额、收货地址、备注、客服录音链接的保留期限可能不同。整表一个 TTL 往往太粗。</p>
<p>代码示例一：保留策略配置。不要把它写成散落在脚本里的魔法数字。</p>
<pre><code class="language-yaml"># retention-policies.yaml
version: 2
policy_id: order_customer_profile
dataset: prod.mysql.orders.customer_profile
owner: order-platform
classification: personal_information
legal_basis:
  - contract_performance
  - tax_and_accounting
business_purpose: order_fulfillment_and_after_sales
retention:
  start_event: order_completed_at
  duration: 3y
  timezone: Asia/Shanghai
  exception_tags:
    - litigation_hold
    - regulatory_investigation
expiry_action:
  type: delete_and_verify
  scope:
    - primary_db
    - read_replica
    - backup_catalog
    - search_index
    - data_warehouse
  soft_delete_window: 7d
  hard_delete_after: 30d
approval:
  required: true
  approvers:
    - data_owner
    - privacy_office
audit:
  log_to: audit.retention_events
  evidence_bucket: s3://compliance-evidence/retention/
</code></pre>
<p>这段配置有几个工程含义。<code>start_event</code> 明确起算事件。<code>exception_tags</code> 给冻结和法务保全留口子。<code>scope</code> 强制列出副本，不能只删主库。<code>soft_delete_window</code> 给误删恢复窗口，但窗口结束后必须真删。<code>approval</code> 和 <code>audit</code> 让销毁不是运维个人行为。</p>
<h2>删除请求进来，系统该做什么</h2>
<p>用户请求删除，先做身份核验和请求登记。然后查数据地图，找该用户所有数据集。再查保留义务和例外。能删的进入删除队列，不能删的进入限制处理队列。需要法务判断的进入人工复核。整个链路要有状态：已收到、核验中、评估中、待执行、执行中、部分完成、已完成、被拒绝、已冻结。状态不能只有“成功/失败”。</p>
<p>删除请求不能只删用户表。手机号可能出现在订单、地址、日志、客服工单、营销名单、推荐特征、风控名单、消息队列、搜索索引、数仓分区、备份。工程上要有“主体标识传播”的机制：用户 ID、手机号哈希、设备 ID、订单号、会话 ID 的映射关系。注意最小化，不能为了删除又建一个更大的身份映射库。</p>
<p>删除请求和法定义务冲突时，拒绝理由要具体。不是“根据法律不能删”，而是“订单数据依据某法保存至某日，当前仅限制处理，到期后自动删除”。拒绝记录要能复核。PIPL第47条的“技术上难以实现”也不能滥用。技术难，不等于不处理；要说明难在哪、采取了什么限制措施、什么时候复核。来源：<a href="http://www.npc.gov.cn/npc/c30834/202108/a8c4e3672c74491a80b53a172bb753fe.shtml">《中华人民共和国个人信息保护法》</a></p>
<h2>销毁流程：做成流水线，不要做成英雄主义</h2>
<p>NIST SP 800-88 Rev.1 把介质清理分成清除、销毁等类别，强调根据介质类型、数据敏感度、验证要求选择方法，并保留记录。它讲的不是“删文件”，而是“数据不能以可利用形式存在”。来源：<a href="https://csrc.nist.gov/pubs/sp/800/88/r1/final">NIST SP 800-88 Rev.1</a></p>
<p>我建议销毁流程固定成七步。触发：到期、请求、合同终止、系统下线、介质报废、供应商退出。识别：数据集、字段、副本、介质、责任人。审批：数据所有者、合规、法务、安全按风险参与。冻结与保全：确认没有诉讼保全、监管调查、审计保留。执行：按介质和系统选择删除、覆写、消磁、粉碎、加密擦除、云生命周期。验证：抽样检查、查询验证、日志核对、供应商证明。记录：销毁清单、时间、执行人、审批人、方法、结果、异常、证据位置。复核：定期审计，失败重试，指标上报。</p>
<p>销毁审批不要做成一个巨大的万能群。低风险一般数据可以自动审批加抽样；敏感个人信息、重要数据、跨系统大规模删除要人工审批；涉及法务保全的一律冻结。审批流要能查到“为什么删”“谁批准”“删了什么范围”“没删掉什么”。</p>
<p>销毁执行要有幂等和重试。批量删除可能超时、锁表、主从延迟、对象存储删除失败、搜索索引重建失败。每次执行生成 <code>destruction_job_id</code>，每个子任务记录状态。失败不能吞掉。重试要有上限，超过上限告警。部分完成也要记录，不能显示“成功”。</p>
<h2>销毁方式怎么选</h2>
<p>逻辑删除适合误删恢复和短窗口缓冲，不适合作为最终销毁。物理删除适合关系库行、对象存储对象、索引文档，但要考虑备份、日志、页复用、副本。覆写适合可覆写介质，SSD 要谨慎。消磁适合磁性介质，SSD 和闪存不适用。粉碎适合物理介质报废。加密擦除适合自加密盘和云盘，前提是密钥管理可靠，密钥销毁有证据。云环境要确认供应商的删除行为和证明。</p>
<table>
<thead>
<tr>
<th>场景</th>
<th>常用动作</th>
<th>注意点</th>
</tr>
</thead>
<tbody>
<tr>
<td>关系库到期行</td>
<td>分区删除、批量删除、归档后删除</td>
<td>主从、备份、索引、外键、锁</td>
</tr>
<tr>
<td>对象存储</td>
<td>生命周期、版本清理、对象锁定解除</td>
<td>版本控制、跨区域复制、归档层</td>
</tr>
<tr>
<td>搜索索引</td>
<td>删除文档、重建索引、快照过期</td>
<td>快照和副本</td>
</tr>
<tr>
<td>日志平台</td>
<td>TTL、索引生命周期、冷存储过期</td>
<td>日志含个人信息、法定留存</td>
</tr>
<tr>
<td>备份</td>
<td>备份目录过期、恢复点清理</td>
<td>不能只删生产</td>
</tr>
<tr>
<td>物理介质</td>
<td>粉碎、消磁、加密擦除</td>
<td>证明、链式保管</td>
</tr>
<tr>
<td>第三方 SaaS</td>
<td>合同删除条款、API 删除、证明</td>
<td>子处理者、备份、退出</td>
</tr>
</tbody>
</table>
<p>NIST SP 800-88 对验证和记录有要求。工程上别只写“已删除”。要能回答：删了哪些对象、用什么方法、谁执行、验证结果、异常如何处理、证据在哪。来源：<a href="https://csrc.nist.gov/pubs/sp/800/88/r1/final">NIST SP 800-88 Rev.1</a></p>
<h2>代码示例：一个能审计的清理器</h2>
<p>下面是一个简化版 Python 清理器。它读策略、找候选、检查冻结、分批删除、写审计。不是完整生产代码，重点在结构。</p>
<pre><code class="language-python"># retention_worker.py
import datetime as dt
import logging
from dataclasses import dataclass

@dataclass
class Policy:
    policy_id: str
    dataset: str
    start_event: str
    duration_days: int
    expiry_action: str

def is_frozen(subject_id: str, db) -&gt; bool:
    row = db.fetchone(
        &quot;SELECT 1 FROM legal_holds WHERE subject_id=? AND released_at IS NULL&quot;,
        (subject_id,),
    )
    return row is not None

def find_candidates(db, policy: Policy, cutoff: dt.datetime, limit: int = 1000):
    sql = f&quot;&quot;&quot;
        SELECT id, subject_id, {policy.start_event} AS started_at
        FROM {policy.dataset}
        WHERE {policy.start_event} &lt; ?
          AND retention_state = 'active'
        ORDER BY {policy.start_event}
        LIMIT ?
    &quot;&quot;&quot;
    return db.fetchall(sql, (cutoff, limit))

def delete_batch(db, policy: Policy, rows, job_id: str):
    ids = [r[&quot;id&quot;] for r in rows]
    placeholders = &quot;,&quot;.join(&quot;?&quot; for _ in ids)
    db.execute(
        f&quot;UPDATE {policy.dataset} SET retention_state='deleting' &quot;
        f&quot;WHERE id IN ({placeholders})&quot;,
        ids,
    )
    db.execute(
        f&quot;DELETE FROM {policy.dataset} WHERE id IN ({placeholders})&quot;,
        ids,
    )
    db.execute(
        &quot;INSERT INTO audit.retention_events &quot;
        &quot;(job_id, policy_id, dataset, action, row_count, created_at) &quot;
        &quot;VALUES (?, ?, ?, 'delete', ?, ?)&quot;,
        (job_id, policy.policy_id, policy.dataset, len(ids), dt.datetime.utcnow()),
    )

def run(db, policy: Policy, now: dt.datetime):
    cutoff = now - dt.timedelta(days=policy.duration_days)
    job_id = f&quot;{policy.policy_id}-{now:%Y%m%d%H%M%S}&quot;
    rows = find_candidates(db, policy, cutoff)
    deletable = []
    frozen = []
    for row in rows:
        if is_frozen(row[&quot;subject_id&quot;], db):
            frozen.append(row[&quot;id&quot;])
        else:
            deletable.append(row)
    if frozen:
        db.execute(
            &quot;INSERT INTO audit.retention_events &quot;
            &quot;(job_id, policy_id, dataset, action, row_count, created_at, detail) &quot;
            &quot;VALUES (?, ?, ?, 'skip_frozen', ?, ?, ?)&quot;,
            (job_id, policy.policy_id, policy.dataset, len(frozen),
             dt.datetime.utcnow(), &quot;legal_hold&quot;),
        )
    if deletable:
        delete_batch(db, policy, deletable, job_id)
    logging.info(&quot;job=%s policy=%s deleted=%d frozen=%d&quot;,
                 job_id, policy.policy_id, len(deletable), len(frozen))
</code></pre>
<p>这个例子故意保留问题：<code>DELETE</code> 没有处理下游副本，没有验证，没有重试，没有分区。生产系统要把这些补上。审计表也要独立写，不能和业务库混在一起被一起删。</p>
<p>审计表 DDL 示例：</p>
<pre><code class="language-sql">CREATE TABLE audit.retention_events (
  id BIGSERIAL PRIMARY KEY,
  job_id TEXT NOT NULL,
  policy_id TEXT NOT NULL,
  dataset TEXT NOT NULL,
  action TEXT NOT NULL, -- delete / skip_frozen / verify_fail / retry
  row_count BIGINT NOT NULL DEFAULT 0,
  detail TEXT,
  operator TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_retention_events_job ON audit.retention_events(job_id);
CREATE INDEX idx_retention_events_policy_time
  ON audit.retention_events(policy_id, created_at);
</code></pre>
<p>分区表删除更适合大数据量。按时间分区，到期直接删分区，避免大事务和锁表。注意分区删除也要处理索引、备份、数仓同步。</p>
<pre><code class="language-sql">-- 按月分区，删除超过保留期的分区
DROP TABLE IF EXISTS orders_2023_01;
-- 生产环境先 detach，再 drop，避免长锁
ALTER TABLE orders DETACH PARTITION orders_2023_01;
DROP TABLE orders_2023_01;
</code></pre>
<p>对象存储生命周期示例。别只配当前版本，版本控制下的旧版本也要处理。</p>
<pre><code class="language-json">{
  &quot;Rules&quot;: [
    {
      &quot;ID&quot;: &quot;expire-customer-export-after-180d&quot;,
      &quot;Filter&quot;: {
        &quot;Prefix&quot;: &quot;exports/customer/&quot;
      },
      &quot;Status&quot;: &quot;Enabled&quot;,
      &quot;Expiration&quot;: {
        &quot;Days&quot;: 180,
        &quot;ExpiredObjectDeleteMarker&quot;: true
      },
      &quot;NoncurrentVersionExpiration&quot;: {
        &quot;NoncurrentDays&quot;: 30
      },
      &quot;AbortIncompleteMultipartUpload&quot;: {
        &quot;DaysAfterInitiation&quot;: 7
      }
    }
  ]
}
</code></pre>
<h2>备份、归档、日志、缓存、搜索：盲区最多的地方</h2>
<p>备份是销毁流程里最容易漏的。生产库删了，备份保留 30 天，审计一问“备份里还有没有”，答案是有。备份策略要和保留策略对齐：哪些备份保留多久，恢复点怎么过期，备份目录怎么删，磁带怎么退役，云备份快照怎么清理。备份不能随便删到无法恢复，也不能无限保留。要做的是“保留必要的恢复点，到期销毁，记录证据”。</p>
<p>归档和冷存储经常被当成“安全区”。归档不是法外之地。归档数据可能包含个人信息，可能被搜索、被报表引用、被恢复。归档要有到期日、访问控制、恢复审批、销毁流程。对象存储的归档层删除可能有时延，生命周期规则要验证。</p>
<p>日志平台要单独治理。网络安全法要求网络日志不少于六个月，安全事件调查可能更久。日志里可能有请求体、手机号、身份证号、令牌、地址。要做的不是“全留”，而是分级、脱敏、TTL、冷热分层、访问审计。敏感字段不要进日志。已经进了，要有清理和脱敏流程。来源：<a href="http://www.npc.gov.cn/npc/c30834/201611/270b43e8b35e4f7ea98502b6f0e26f8a.shtml">《中华人民共和国网络安全法》</a></p>
<p>缓存和消息队列经常被忽略。Redis 里的用户资料、会话、购物车，消息队列里的订单事件、通知内容，搜索索引里的文档，数仓里的宽表，BI 抽取里的快照。这些副本不删，主体删除就不完整。工程上要给每个副本登记保留规则，删除事件要能传播到下游。消息队列要考虑消费位点、死信队列、重放。搜索索引要考虑快照和副本。数仓要考虑分区、快照、物化视图。</p>
<h2>第三方和云：合同里写清楚，技术上验证</h2>
<p>委托处理、共享、跨境、云服务、SaaS、客服外包、短信通道、数据分析供应商。PIPL第21条要求委托处理约定处理目的、期限、方式、种类、保护措施、双方权利义务。第55条要求委托处理前做影响评估并记录。来源：<a href="http://www.npc.gov.cn/npc/c30834/202108/a8c4e3672c74491a80b53a172bb753fe.shtml">《中华人民共和国个人信息保护法》</a></p>
<p>GDPR 第28条要求处理者与处理方签订合同，明确处理范围、期限、性质、目的、数据类型、安全措施、子处理者、协助删除、删除或返还。来源：<a href="https://gdpr-info.eu/art-28-gdpr/">GDPR Article 28</a></p>
<p>合同里要写：删除触发条件、删除时限、备份删除、子处理者清单、审计权、事件通知、退出时数据返还和销毁、销毁证明格式、跨境传输限制。技术上要能验证：API 删除是否成功，供应商控制台是否还有数据，备份是否过期，子处理者是否变更。供应商退出不是“发一封邮件”，要有清单、验证、证据。</p>
<h2>审计和度量：别等审计来了才找证据</h2>
<p>ISO/IEC 27001 强调信息安全管理体系、风险、控制、持续改进。保留和销毁是控制的一部分，要有文件、有记录、有复核。来源：<a href="https://www.iso.org/standard/27001">ISO/IEC 27001</a></p>
<p>我建议盯这些指标：到期数据量、逾期未处理量、逾期率、销毁成功率、失败重试次数、平均处理时长、冻结例外数量、删除请求完成率、部分完成率、供应商销毁证明回收率、备份过期完成率、审计发现数、误删数。指标要按数据集和责任团队拆，不要只报一个总数。</p>
<p>审计证据要能串起来：策略版本、数据地图、审批记录、执行日志、验证记录、异常处理、供应商证明。证据保存期限要覆盖审计周期和诉讼时效，不能删完业务数据把审计日志也删了。证据里不要放不必要的个人信息，必要时存哈希、工单号、对象 ID。</p>
<h2>常见坑，按我见过的频率排</h2>
<p>只删主库。备份、从库、索引、缓存、数仓、对象存储还在。</p>
<p>把软删除当销毁。<code>deleted_at</code> 只是标记，数据还能查。</p>
<p>策略写“永久保留”。没有依据的永久保留，本身就有问题。</p>
<p>起算时间写错。订单完成、退款结束、工单关闭、离职日期，混着用。</p>
<p>时区错误。UTC 和本地时间混用，到期日差一天。</p>
<p>批量删除锁表。大事务拖垮生产。</p>
<p>外键和级联没处理。删主表失败，或者级联删了不该删的。</p>
<p>日志含个人信息。安全日志要留，个人信息要脱敏。</p>
<p>测试环境用生产数据。测试库没有保留策略，也没有销毁。</p>
<p>供应商删除证明收不到。合同写了，执行没验证。</p>
<p>法务保全没接入。清理脚本把证据删了。</p>
<p>删除请求只处理一个系统。主体标识没有传播。</p>
<p>技术上难以实现被滥用。难在哪、限制措施、复核时间都没写。</p>
<p>审计日志和业务数据一起删。审计证据没了。</p>
<h2>落地路线图：30 天、60 天、90 天</h2>
<p>30 天做盘点。列系统、列数据集、列副本、列保留依据、列责任人。先挑风险最高的三个数据集：订单、客服、日志。把策略配置和审计表建起来。清理脚本先跑 dry-run，只出报告不删。</p>
<p>60 天做试点。选一个一般数据集做自动到期清理，带审批、冻结、重试、验证。做一个用户删除请求的端到端演练，覆盖主库、搜索、对象存储、数仓、备份。把供应商清单和合同条款过一遍。建立指标看板。</p>
<p>90 天做推广。按分类分级批量接入，分区删除替代大事务，对象存储生命周期上线，备份过期策略上线，日志脱敏和 TTL 上线。每季度做一次销毁复核和抽样验证。法务保全流程接入工单。把“逾期未处理”纳入团队考核。</p>
<h2>结语</h2>
<p>数据保留合规不是一份文档，也不是一个删除脚本。它是一条链：知道数据在哪，知道为什么留，知道留多久，知道到期做什么，知道谁批准，知道怎么删，知道删没删干净，知道证据在哪。链断了，审计会问，用户会问，事故也会问。</p>
<p>工程上最值钱的动作，是把保留策略变成配置，把销毁变成任务，把任务变成审计事件，把审计事件变成可复核的证据。别追求一次完美。先把高风险数据集管住，把副本盲区补上，把冻结和删除请求打通。剩下的，按季度迭代。以上内容不构成法律意见，具体期限和例外请让法务签字。</p>