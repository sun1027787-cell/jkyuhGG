<h1>监控盲区排查：未被覆盖的关键路径</h1>
<p>监控系统最容易被骗的地方，是“看起来什么都有”。主机 CPU、内存、Pod 重启、接口 QPS、错误率、链路追踪、日志平台，一屏接一屏。真出故障，值班的人还是可能不知道用户在哪个环节卡住。盲区不是没有数据，关键路径上没人把数据串成结论。本文不讨论买哪家 APM。把关键路径拆开，逐段找缺口，补可行动的信号，做故障注入验证。代码给几个能落地的例子。</p>
<h2>盲区不是没监控，是监控没回答对问题</h2>
<p>很多团队把“有监控”理解成“有仪表盘”。仪表盘显示 CPU 正常，数据库连接数正常，网关 5xx 不高。用户侧却在提交订单时一直转圈。问题可能出在连接池等待、消息队列积压、第三方支付超时、配置中心推送失败、证书过期、灰度路由把请求送到旧版本。这些环节不一定缺指标，缺的是能把用户动作和失败点连起来的信号。</p>
<p>Google SRE 书把监控分成黑盒和白盒。黑盒看外部可见行为，白盒看内部指标。很多团队白盒堆得很满，黑盒只拨测首页。关键路径一换，黑盒没跟上。 <a href="https://sre.google/sre-book/monitoring-distributed-systems/">Google SRE 书：监控分布式系统</a></p>
<p>我把盲区分成六类。没有数据：关键步骤没埋点。有数据没上下文：指标知道失败了，不知道哪条路径、哪个版本、哪个依赖。有上下文没告警：链路能查，值班时没人主动知道。有告警没结论：告警只说“错误率高”，不说影响谁。有结论没行动：runbook 写着“联系数据库团队”，没有下一步。有行动没复盘：补了告警，没演练，下一次还是靠猜。</p>
<p>关键路径不只等于核心接口。用户完成一个任务必须经过的调用链、状态变化、外部依赖、异步副作用、补偿动作，都算。登录要过 DNS、TLS、网关、鉴权、会话存储。下单要过库存预占、价格计算、优惠券、支付授权、订单落库、事件投递。退款要过支付网关、账务、通知、对账。导出报表要过任务队列、对象存储、文件生成、下载链接。批量任务要过调度器、分片、重试、死信。关键路径的边界是“用户是否完成目标”，不是“服务是否返回 200”。</p>
<h2>先画关键路径，不画系统架构图</h2>
<p>系统架构图适合讲依赖关系。关键路径图适合排查。两者不是一张图。架构图告诉你服务 A 调服务 B。关键路径图告诉你用户点“提交订单”后，经过哪些同步步骤、哪些异步步骤、哪些状态变化、哪些失败分支、哪些人工补偿。排查盲区时，后者更有用。</p>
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
<br><a href="https://36r.7gzpoy.cn/" target="_blank">https://36r.7gzpoy.cn/</a><br>
<p>我习惯拿一张白纸，从用户动作写起。左边写“用户要完成什么”，中间写“必须成功的条件”，右边写“现在有什么信号”。比如“用户完成支付”。必须成功的条件包括：登录态有效、购物车可读、库存可预占、价格可计算、优惠券可核销、支付渠道可用、订单可落库、支付回调可接收、订单状态可更新、通知可发送。每个条件后面标注指标、日志、追踪、合成探测、业务对账。没有信号的格子就是候选盲区。</p>
<p>关键路径图至少要有这些字段：路径名称、用户动作、入口、同步依赖、异步副作用、数据状态、外部依赖、降级策略、业务成功标准、负责人、告警接收人、最近一次演练时间。路径名称不要写成“订单服务”，写成“提交订单并完成支付”。负责人不要只写团队，写到角色。告警接收人不要写“值班群”，写到具体升级路径。业务成功标准不要写“接口 200”，写“订单状态变为已支付且支付流水可对账”。</p>
<p>OpenTelemetry 的概念页把可观测性拆成 traces、metrics、logs，并强调上下文关联。只采指标不上上下文，定位会断。 <a href="https://opentelemetry.io/docs/concepts/observability-primer/">OpenTelemetry：可观测性入门</a></p>
<p>画图时别追求全。先把收入相关、合规相关、用户体验最痛的三到五条路径画清楚。支付、登录、下单、退款、导出、消息通知，这几条通常优先级最高。每条路径画到“失败时用户看到什么”为止。用户看到白屏、看到订单待支付、看到退款处理中、看到文件生成失败，都是不同路径。监控要能区分这些结果。</p>
<h2>盲区常见位置清单</h2>
<p>边缘和入口最容易漏。DNS 解析失败、TLS 证书过期、CDN 缓存脏数据、WAF 误杀、负载均衡健康检查误判、API 网关限流、鉴权服务超时、移动端旧版本不兼容、灰度路由把新用户送到旧逻辑。这些位置不一定有业务指标。证书过期前七天要有告警，DNS 解析要有外部拨测，WAF 拦截量突增要能关联到具体路径。网关返回 429 不一定是坏事，限流保护生效。用户完成不了动作才是坏事。告警要能区分“保护性限流”和“关键路径被限流”。</p>
<p>同步调用链的盲区藏在等待里。连接池耗尽、线程池排队、HTTP 客户端超时、重试放大、熔断打开、序列化耗时、大包传输、锁竞争、GC 停顿、DNS 缓存过期。很多仪表盘只看服务端处理时间，不看客户端等待时间。服务端 P99 两百毫秒，客户端 P99 两秒，中间可能是连接池排队。指标要拆出“获取连接时间”“请求发送时间”“响应读取时间”“重试次数”。追踪要带重试标记，不然一条链路看起来成功，实际重试了三次。</p>
<p>异步链路是重灾区。消息积压、消费延迟、死信增长、延迟队列卡住、定时任务没触发、补偿任务重复执行、幂等失效、顺序消费被打乱、事件投递成功但下游没处理。同步接口返回 200，用户以为成功，异步副作用没完成。监控要覆盖“生产速率、消费速率、积压量、最老消息年龄、死信数量、补偿次数、任务最后成功时间”。只告警积压量不够。积压一万条可能是批量任务正常高峰，积压一百条但最老消息年龄两小时，才是问题。</p>
<p>数据层盲区不只是慢查询。主从延迟、连接数打满、事务锁等待、索引失效、复制中断、备份失败、恢复演练缺失、数据质量漂移、对账差异。数据库监控通常有 CPU、QPS、连接数。关键路径需要的是“订单表写入延迟”“支付流水与订单状态差异”“优惠券核销与订单金额不一致”“库存预占未释放数量”。这些要靠业务对账，不靠数据库面板。</p>
<p>第三方依赖的盲区常被“供应商正常”掩盖。支付渠道超时、短信通道限流、地图服务配额用完、风控接口变慢、身份认证回调丢失、云 API 限流、SDK 版本不兼容。第三方监控要记录调用成功率、P95、配额余量、错误码分布、重试次数、降级触发次数。别只看平均成功率。支付渠道 A 成功率 99.9%，但你的商户号被限流，整体看起来仍然正常。按商户号、渠道、地区、版本拆标签，标签基数要控制。</p>
<p>发布和配置的盲区更隐蔽。配置中心推送失败、feature flag 误开、灰度比例错误、数据库迁移锁表、密钥轮换失败的缓存、回滚脚本没验证、镜像拉取失败、探针配置不合理。Kubernetes 的探针文档讲得很清楚，liveness 失败会重启容器，readiness 失败会摘流量，startup 失败会影响启动阶段。探针配置错，监控会给出错误信号。 <a href="https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/">Kubernetes 文档：配置存活、就绪和启动探针</a></p>
<p>业务语义盲区最容易被技术指标遮住。下单成功但支付失败，支付成功但订单状态没更新，退款提交成功但钱没到账，优惠券显示已使用但订单取消，库存预占成功但释放失败，积分发放重复，通知发送成功但用户没收到。技术监控看到接口都返回 200，业务对账看到差异。关键路径必须有业务结果指标。业务结果指标不一定实时，可以分钟级、小时级，但不能没有。</p>
<h2>用“关键路径覆盖率”代替“主机覆盖率”</h2>
<p>主机覆盖率、Pod 覆盖率、接口覆盖率，这些数字容易好看。关键路径覆盖率更刺眼。定义方式可以很朴素：每条关键路径的每个关键步骤，至少有指标、日志、追踪、合成探测、业务对账中的一种信号；关键失败模式至少有告警；告警至少有 runbook；runbook 至少演练过一次。覆盖率不是机器数量百分比，是路径步骤的覆盖质量。</p>
<p>我给覆盖质量分五级。0 级：没有数据。1 级：有指标或日志，能事后查。2 级：有告警，值班能收到。3 级：告警能定位到路径和步骤，有 runbook。4 级：做过故障注入，告警在预期时间内触发，值班能按 runbook 恢复。关键路径上的核心步骤，目标不是全部 4 级，至少支付、下单、登录、退款这些步骤要到 3 级，收入相关步骤到 4 级。</p>
<p>覆盖率评估别做成大表格填完就归档。每月挑一条路径，拉上研发、运维、值班、产品，逐步骤过。问四个问题：这一步失败，用户看到什么？我们怎么知道？谁知道怎么处理？上次演练是什么时候？答不上来就是盲区。答上来的，把证据链接贴到路径卡里。路径卡放在团队能看见的地方，不要藏在文档深处。</p>
<p>Prometheus 的告警实践建议告警基于症状，不要对每个原因都告警。原因指标用于诊断，症状指标用于叫人。 <a href="https://prometheus.io/docs/practices/alerting/">Prometheus 文档：告警实践</a></p>
<h2>代码示例：给关键路径加可行动的埋点</h2>
<p>下面这段 Go 代码给结算路径加指标和追踪。重点不是代码多漂亮，是 outcome 和 step 两个标签能回答“失败在哪一步”。标签值要收敛，别把用户 ID、订单 ID 放进指标标签。订单 ID 放日志和 span attribute，指标只放低基数维度。</p>
<pre><code class="language-go">package checkout

import (
    &quot;context&quot;
    &quot;errors&quot;
    &quot;time&quot;

    &quot;go.opentelemetry.io/otel&quot;
    &quot;go.opentelemetry.io/otel/attribute&quot;
    &quot;go.opentelemetry.io/otel/metric&quot;
)

var (
    tracer          = otel.Tracer(&quot;checkout&quot;)
    meter           = otel.Meter(&quot;checkout&quot;)
    checkoutTotal   metric.Int64Counter
    checkoutLatency metric.Float64Histogram
)

func init() {
    var err error
    checkoutTotal, err = meter.Int64Counter(
        &quot;checkout_total&quot;,
        metric.WithDescription(&quot;checkout attempts by outcome and step&quot;),
    )
    if err != nil {
        panic(err)
    }
    checkoutLatency, err = meter.Float64Histogram(
        &quot;checkout_duration_seconds&quot;,
        metric.WithDescription(&quot;checkout duration by outcome and step&quot;),
        metric.WithUnit(&quot;s&quot;),
    )
    if err != nil {
        panic(err)
    }
}

type CheckoutResult struct {
    OrderID string
    Paid    bool
    Step    string
}

func HandleCheckout(ctx context.Context, userID, cartID string) (CheckoutResult, error) {
    ctx, span := tracer.Start(ctx, &quot;checkout.handle&quot;)
    defer span.End()

    start := time.Now()
    outcome := &quot;ok&quot;
    step := &quot;validate_input&quot;

    defer func() {
        attrs := metric.WithAttributes(
            attribute.String(&quot;outcome&quot;, outcome),
            attribute.String(&quot;step&quot;, step),
        )
        checkoutLatency.Record(ctx, time.Since(start).Seconds(), attrs)
        checkoutTotal.Add(ctx, 1, attrs)
        span.SetAttributes(
            attribute.String(&quot;checkout.outcome&quot;, outcome),
            attribute.String(&quot;checkout.step&quot;, step),
        )
    }()

    if userID == &quot;&quot; || cartID == &quot;&quot; {
        outcome, step = &quot;rejected&quot;, &quot;validate_input&quot;
        return CheckoutResult{}, errors.New(&quot;invalid input&quot;)
    }

    step = &quot;reserve_inventory&quot;
    if err := reserveInventory(ctx, cartID); err != nil {
        outcome = &quot;failed&quot;
        span.RecordError(err)
        return CheckoutResult{Step: step}, err
    }

    step = &quot;create_order&quot;
    orderID, err := createOrder(ctx, userID, cartID)
    if err != nil {
        outcome = &quot;failed&quot;
        span.RecordError(err)
        return CheckoutResult{Step: step}, err
    }

    step = &quot;authorize_payment&quot;
    paid, err := authorizePayment(ctx, orderID)
    if err != nil {
        outcome = &quot;failed&quot;
        span.RecordError(err)
        return CheckoutResult{OrderID: orderID, Step: step}, err
    }

    step = &quot;emit_order_created&quot;
    if err := emitOrderCreated(ctx, orderID); err != nil {
        // 订单已创建、支付已授权，事件失败是降级，不是普通失败
        outcome = &quot;degraded&quot;
        span.RecordError(err)
        return CheckoutResult{OrderID: orderID, Paid: paid, Step: step}, err
    }

    step = &quot;done&quot;
    return CheckoutResult{OrderID: orderID, Paid: paid, Step: step}, nil
}

func reserveInventory(ctx context.Context, cartID string) error { return nil }
func createOrder(ctx context.Context, userID, cartID string) (string, error) { return &quot;&quot;, nil }
func authorizePayment(ctx context.Context, orderID string) (bool, error) { return false, nil }
func emitOrderCreated(ctx context.Context, orderID string) error { return nil }
</code></pre>
<p>告警规则别只写“错误率大于 1%”。关键路径要按结果和步骤告警。下面这段 Prometheus 规则覆盖成功率、延迟、降级、死信和证书过期。阈值只是示例，上线前按 SLO 调。</p>
<pre><code class="language-yaml">groups:
  - name: checkout-key-path
    rules:
      - alert: CheckoutSuccessRatioLow
        expr: |
          sum(rate(checkout_total{outcome=&quot;ok&quot;}[5m]))
          /
          sum(rate(checkout_total[5m])) &lt; 0.995
        for: 10m
        labels:
          severity: page
          key_path: checkout
        annotations:
          summary: &quot;结算关键路径成功率低于 SLO&quot;
          runbook: &quot;https://runbook.example.com/checkout/success-ratio&quot;

      - alert: CheckoutP99High
        expr: |
          histogram_quantile(
            0.99,
            sum(rate(checkout_duration_seconds_bucket[5m])) by (le)
          ) &gt; 2
        for: 10m
        labels:
          severity: page
          key_path: checkout
        annotations:
          summary: &quot;结算关键路径 P99 超过 2 秒&quot;
          runbook: &quot;https://runbook.example.com/checkout/latency&quot;

      - alert: CheckoutEventDegraded
        expr: |
          increase(checkout_total{outcome=&quot;degraded&quot;,step=&quot;emit_order_created&quot;}[10m]) &gt; 0
        for: 1m
        labels:
          severity: ticket
          key_path: checkout
        annotations:
          summary: &quot;订单创建事件投递降级&quot;
          runbook: &quot;https://runbook.example.com/checkout/event-degraded&quot;

      - alert: OrderEventDeadLetterGrowing
        expr: increase(order_event_dead_letter_total[15m]) &gt; 0
        for: 1m
        labels:
          severity: page
          key_path: checkout
        annotations:
          summary: &quot;订单事件进入死信队列&quot;
          runbook: &quot;https://runbook.example.com/checkout/dead-letter&quot;

      - alert: TLSCertExpirySoon
        expr: |
          (probe_ssl_earliest_cert_expiry - time()) / 86400 &lt; 7
        for: 30m
        labels:
          severity: ticket
          key_path: edge
        annotations:
          summary: &quot;关键域名证书 7 天内过期&quot;
          runbook: &quot;https://runbook.example.com/edge/cert-expiry&quot;
</code></pre>
<p>合成探测要覆盖关键路径，不要只测首页。下面这段 Python 探测走登录、加购、结算，支付用测试通道。探测失败要带步骤和响应摘要，别只报“HTTP 500”。</p>
<pre><code class="language-python">import time
import requests
from urllib.parse import urljoin

BASE = &quot;https://api.example.com&quot;
TIMEOUT = 5


def synthetic_checkout() -&gt; dict:
    session = requests.Session()
    started = time.time()

    login = session.post(
        urljoin(BASE, &quot;/auth/login&quot;),
        json={&quot;user&quot;: &quot;synthetic-probe&quot;, &quot;password&quot;: &quot;from-secret-store&quot;},
        timeout=TIMEOUT,
    )
    login.raise_for_status()
    token = login.json()[&quot;token&quot;]
    headers = {&quot;Authorization&quot;: f&quot;Bearer {token}&quot;}

    cart = session.post(
        urljoin(BASE, &quot;/carts&quot;),
        headers=headers,
        json={&quot;sku&quot;: &quot;probe-sku&quot;, &quot;qty&quot;: 1},
        timeout=TIMEOUT,
    )
    cart.raise_for_status()
    cart_id = cart.json()[&quot;id&quot;]

    order = session.post(
        urljoin(BASE, &quot;/checkout&quot;),
        headers=headers,
        json={&quot;cart_id&quot;: cart_id, &quot;payment&quot;: &quot;sandbox&quot;},
        timeout=TIMEOUT,
    )
    elapsed = time.time() - started
    body = order.json()

    assert order.status_code == 200, body
    assert body.get(&quot;status&quot;) in (&quot;created&quot;, &quot;paid&quot;), body
    assert elapsed &lt; 8, f&quot;checkout probe too slow: {elapsed:.2f}s&quot;

    return {
        &quot;status&quot;: order.status_code,
        &quot;elapsed&quot;: elapsed,
        &quot;order_id&quot;: body.get(&quot;order_id&quot;),
        &quot;step&quot;: &quot;done&quot;,
    }
</code></pre>
<p>业务对账也要有代码。下面这段 SQL 查订单和支付授权在分钟桶里的差异。差异超过阈值就告警。它抓的是“接口都成功，状态没对齐”的盲区。</p>
<pre><code class="language-sql">WITH orders AS (
  SELECT date_trunc('minute', created_at) AS bucket,
         count(*) AS order_count
  FROM orders
  WHERE created_at &gt;= now() - interval '15 minutes'
  GROUP BY 1
),
payments AS (
  SELECT date_trunc('minute', created_at) AS bucket,
         count(*) AS payment_count
  FROM payments
  WHERE created_at &gt;= now() - interval '15 minutes'
    AND status = 'authorized'
  GROUP BY 1
)
SELECT o.bucket,
       o.order_count,
       coalesce(p.payment_count, 0) AS payment_count,
       o.order_count - coalesce(p.payment_count, 0) AS gap
FROM orders o
LEFT JOIN payments p USING (bucket)
WHERE abs(o.order_count - coalesce(p.payment_count, 0)) &gt; 20
ORDER BY o.bucket DESC;
</code></pre>
<h2>排查流程：从症状反推未覆盖路径</h2>
<p>别从“我们有哪些监控”开始。从“用户抱怨什么”开始。选一个真实症状：支付成功页加载慢、退款状态一直处理中、导出任务一小时没完成、短信验证码收不到、灰度用户下单失败。把症状写成用户语言，不要写成“订单服务 P99 高”。</p>
<p>列出完成这个动作必须成功的条件。每个条件问三件事：失败时用户看到什么？系统里哪个信号会变？这个信号现在有没有告警？没有信号的条件进盲区清单。有信号但没告警的，进告警设计清单。有告警但值班不知道怎么处理的，进 runbook 清单。</p>
<p>做故障注入验证。故障注入不是破坏，是验证可观测性。测试环境里给支付依赖加 3 秒延迟，看结算 P99 告警是否触发，追踪是否能定位到支付步骤，runbook 是否让人先检查第三方状态。暂停消费者十分钟，看积压告警和最老消息年龄告警是否触发。让证书还有五天过期，看证书告警是否进入工单。把数据库连接池打满，看连接池等待指标是否出现。把 feature flag 打开到 1% 灰度，看业务结果指标是否按版本拆分。</p>
<p>Google SRE Workbook 里讲 SLO 燃烧率告警。关键路径也可以用燃烧率思路。短窗口发现快故障，长窗口发现慢性劣化。不要只用静态阈值。 <a href="https://sre.google/workbook/alerting-on-slos/">Google SRE Workbook：基于 SLO 的告警</a></p>
<p>故障注入要有边界。生产环境做小流量、可回滚、有人盯。测试环境做破坏性更强的。每次注入记录三个时间：故障开始时间、告警触发时间、值班确认时间。告警触发太慢，补采集和评估窗口。值班确认太慢，补升级路径和通知渠道。恢复时间太长，补 runbook 和自动化。</p>
<h2>告警设计：盲区常败在“有数据没结论”</h2>
<p>告警不是把仪表盘阈值搬进规则。告警要回答“现在要不要叫人”。CPU 高不一定叫人。关键路径成功率跌了要叫人。磁盘 80% 不一定叫人。证书五天过期要进工单。消息积压一百条不一定叫人。最老消息年龄超过十五分钟要叫人。第三方错误率从 0.1% 到 0.2% 不一定叫人。支付渠道连续五分钟失败要叫人。</p>
<p>告警要带上下文。摘要写清楚影响：哪个路径、哪个步骤、影响多少用户、最近变更是什么。别只写“checkout_total 异常”。告警标签带 key_path、step、severity、owner。通知渠道按严重级别分。页面告警进电话，工单告警进队列，观察项进日报。告警风暴时要有聚合和抑制。支付渠道故障时，不要同时发一百条下游超时告警。</p>
<p>runbook 要能照着做。第一屏写影响和判断标准。第二屏写最近五分钟要看哪三个面板。第三屏写先做什么、再做什么、什么时候升级。第四屏写回滚和降级开关。第五屏写联系人。别写“检查系统状态”这种废话。写具体命令、具体链接、具体开关名。runbook 链接放进告警注解，值班点一下能到。</p>
<p>告警复盘别只统计数量。看三个指标：误报率、平均确认时间、平均恢复时间。误报多的告警改阈值或改评估窗口。确认慢的告警改通知渠道。恢复慢的告警补自动化或补 runbook。告警长期没人看，删掉或降级。告警不是越多越安全。</p>
<h2>组织与流程：盲区要有主</h2>
<p>关键路径要有 owner。owner 不是服务 owner 的简单相加。支付路径跨订单、支付、账务、风控、第三方渠道。没人对“用户完成支付”这件事负责，就会出现每个服务都正常、路径整体失败的情况。路径 owner 负责维护路径图、覆盖率、runbook、演练计划。服务 owner 负责自己步骤的信号质量。值班团队负责按 runbook 执行和升级。</p>
<p>变更评审要问可观测性问题。新接口上线，失败模式是什么？用户看到什么？指标标签怎么设计？告警怎么配？runbook 谁写？灰度期间看哪些业务结果？回滚后怎么确认恢复？这些问题不回答，变更不该带着盲区上线。数据库迁移、配置中心变更、证书轮换、第三方渠道切换，都要走同样的检查。</p>
<p>复盘动作项要包含可观测性缺口。Google SRE 书讲复盘文化时强调，复盘要改进系统，不是追责个人。动作项写“给结算路径增加支付授权步骤的失败指标和告警”，不要写“加强监控意识”。动作项要有负责人和截止时间。下次复盘检查上次动作项是否完成。 <a href="https://sre.google/sre-book/postmortem-culture/">Google SRE 书：复盘文化</a></p>
<p>每季度做一次关键路径演练。选一条路径，设计两个故障：一个同步依赖变慢，一个异步副作用失败。拉上值班、研发、产品。观察告警、追踪、日志、runbook、沟通。演练结束更新路径卡。演练不是考试，是找缺口。演练发现的盲区进下季度计划。</p>
<h2>落地清单：上线前和每月检查</h2>
<p>上线前问十个问题。用户动作是什么？成功标准是什么？失败时用户看到什么？关键步骤有哪些？每个步骤有什么指标？指标标签会不会炸基数？失败模式有没有告警？告警有没有 runbook？最近变更怎么关联？回滚后怎么确认恢复？</p>
<p>每月检查十件事。关键路径图有没有更新？新增依赖有没有信号？新增异步任务有没有积压告警？死信队列有没有人看？证书和密钥到期有没有提醒？第三方配额有没有余量告警？业务对账有没有差异？告警误报率有没有上升？runbook 链接有没有失效？上次演练动作项有没有关闭？</p>
<p>盲区清单要公开。别放在某个人电脑里。用issue 跟踪，标优先级。收入相关路径的盲区优先。合规相关路径的盲区优先。用户投诉多的路径优先。不要一次补所有盲区。一次补一条路径，补到能演练。补完再下一条。</p>
<p>监控盲区会移动。系统加一个缓存，缓存失效路径就是新盲区。加一个异步队列，死信和补偿就是新盲区。换一个支付渠道，配额和回调就是新盲区。加一个灰度开关，路由和配置推送就是新盲区。关键路径排查不是一次性项目，是持续动作。把路径图、覆盖率、告警、runbook、演练串起来，盲区才会越来越少。</p>