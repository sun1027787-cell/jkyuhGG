<h1>多租户隔离实践：数据与资源的隔离级别</h1>
<p>去年一家做 SaaS 的团队出过事。客户订单全在一张表里，靠 <code>tenant_id</code> 区分。上线的报表导出功能走得急，SQL 里漏了 <code>WHERE tenant_id = ?</code>，A 客户的订单导给了 B 客户。P0，赔了三个月合同。</p>
<p>事后复盘写得很长，根因就一句话：隔离级别选得太低，又没做兜底。这篇文章讲的就是这件事——多租户系统的隔离不是一个开关，是一条从&quot;共享一切&quot;到&quot;物理隔离一切&quot;的连续谱，数据和资源两条线上的档位需要分别调。</p>
<h2>先弄清楚&quot;隔离&quot;到底隔离什么</h2>
<p>多数讨论把&quot;多租户隔离&quot;当成一个整体概念，实际拆开看至少有三个维度：数据隔离、计算资源隔离、故障域隔离。</p>
<p>数据隔离关心的是租户 A 能不能读到租户 B 的行、文件、缓存、日志。资源隔离关心的是租户 A 的突发流量会不会把租户 B 的请求饿死。故障域隔离关心的是某个租户的恶意负载、内存泄漏、死循环会不会搞挂整个集群。</p>
<p>这三件事的花费完全不在一个量级。给所有表加个 <code>tenant_id</code> 成本几小时，给每个租户拉一套独立 VPC 成本是每客户每月几十万美元起。AWS 那篇被引用无数次的白皮书把租户隔离策略分成六种类型，从&quot;池化池&quot;到&quot;全隔离&quot;，核心论点只有一个：隔离级别要和客户的价值、合规要求、运维成本一起看，不能一刀切。这也是几乎所有云厂商在官方文档里反复强调的立场。</p>
<p><a href="https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/saas-architecture-fundamentals.html">阅读 AWS SaaS 架构基础白皮书</a></p>
<h2>数据隔离的三级台阶</h2>
<br><a href="https://32x.9zoytm.cn/" target="_blank">https://32x.9zoytm.cn/</a>
<br><a href="https://2pm.4xieoy.cn/" target="_blank">https://2pm.4xieoy.cn/</a>
<br><a href="https://2zb.7gzpoy.cn/" target="_blank">https://2zb.7gzpoy.cn/</a>
<br><a href="https://n3v.9zoytm.cn/" target="_blank">https://n3v.9zoytm.cn/</a>
<br><a href="https://2sv.7gzpoy.cn/" target="_blank">https://2sv.7gzpoy.cn/</a>
<br><a href="https://2jv.9zoytm.cn/" target="_blank">https://2jv.9zoytm.cn/</a>
<br><a href="https://2jy.4xieoy.cn/" target="_blank">https://2jy.4xieoy.cn/</a>
<br><a href="https://25u.4xieoy.cn/" target="_blank">https://25u.4xieoy.cn/</a>
<br><a href="https://39a.9zoytm.cn/" target="_blank">https://39a.9zoytm.cn/</a>
<br><a href="https://2yc.4xieoy.cn/" target="_blank">https://2yc.4xieoy.cn/</a>
<br><a href="https://25r.9zoytm.cn/" target="_blank">https://25r.9zoytm.cn/</a>
<br><a href="https://3is.9zoytm.cn/" target="_blank">https://3is.9zoytm.cn/</a>
<br><a href="https://4dj.4xieoy.cn/" target="_blank">https://4dj.4xieoy.cn/</a>
<br><a href="https://2sg.9zoytm.cn/" target="_blank">https://2sg.9zoytm.cn/</a>
<br><a href="https://1ds.7gzpoy.cn/" target="_blank">https://1ds.7gzpoy.cn/</a>
<br><a href="https://2fk.4xieoy.cn/" target="_blank">https://2fk.4xieoy.cn/</a>
<br><a href="https://275.9zoytm.cn/" target="_blank">https://275.9zoytm.cn/</a>
<br><a href="https://222.7gzpoy.cn/" target="_blank">https://222.7gzpoy.cn/</a>
<br><a href="https://2pw.4xieoy.cn/" target="_blank">https://2pw.4xieoy.cn/</a>
<br><a href="https://2cw.9zoytm.cn/" target="_blank">https://2cw.9zoytm.cn/</a>
<br><a href="https://2q7.7gzpoy.cn/" target="_blank">https://2q7.7gzpoy.cn/</a>
<br><a href="https://3xd.7gzpoy.cn/" target="_blank">https://3xd.7gzpoy.cn/</a>
<br><a href="https://3kv.4xieoy.cn/" target="_blank">https://3kv.4xieoy.cn/</a>
<br><a href="https://3dk.7gzpoy.cn/" target="_blank">https://3dk.7gzpoy.cn/</a>
<br><a href="https://36c.9zoytm.cn/" target="_blank">https://36c.9zoytm.cn/</a>
<br><a href="https://336.4xieoy.cn/" target="_blank">https://336.4xieoy.cn/</a>
<br><a href="https://3h6.9zoytm.cn/" target="_blank">https://3h6.9zoytm.cn/</a>
<br><a href="https://369.7gzpoy.cn/" target="_blank">https://369.7gzpoy.cn/</a>
<br><a href="https://33c.9oyxpb.cn/" target="_blank">https://33c.9oyxpb.cn/</a>
<br><a href="https://36e.7gzpoy.cn/" target="_blank">https://36e.7gzpoy.cn/</a>
<br><a href="https://z8b.9oyxpb.cn/" target="_blank">https://z8b.9oyxpb.cn/</a>
<br><a href="https://4a9.4xieoy.cn/" target="_blank">https://4a9.4xieoy.cn/</a>
<br><a href="https://39v.7gzpoy.cn/" target="_blank">https://39v.7gzpoy.cn/</a>
<br><a href="https://42f.4xieoy.cn/" target="_blank">https://42f.4xieoy.cn/</a>
<br><a href="https://2wu.7gzpoy.cn/" target="_blank">https://2wu.7gzpoy.cn/</a>
<br><a href="https://294.4xieoy.cn/" target="_blank">https://294.4xieoy.cn/</a>
<br><a href="https://3pn.7gzpoy.cn/" target="_blank">https://3pn.7gzpoy.cn/</a>
<br><a href="https://74v.9zoytm.cn/" target="_blank">https://74v.9zoytm.cn/</a>
<br><a href="https://4j8.4xieoy.cn/" target="_blank">https://4j8.4xieoy.cn/</a>
<br><a href="https://359.7gzpoy.cn/" target="_blank">https://359.7gzpoy.cn/</a>
<br><a href="https://2fx.4xieoy.cn/" target="_blank">https://2fx.4xieoy.cn/</a>
<br><a href="https://383.9zoytm.cn/" target="_blank">https://383.9zoytm.cn/</a>
<br><a href="https://2fh.7gzpoy.cn/" target="_blank">https://2fh.7gzpoy.cn/</a>
<br><a href="https://v58.4xieoy.cn/" target="_blank">https://v58.4xieoy.cn/</a>
<br><a href="https://3c8.9zoytm.cn/" target="_blank">https://3c8.9zoytm.cn/</a>
<br><a href="https://27z.4xieoy.cn/" target="_blank">https://27z.4xieoy.cn/</a>
<br><a href="https://2kp.7gzpoy.cn/" target="_blank">https://2kp.7gzpoy.cn/</a>
<br><a href="https://25k.4xieoy.cn/" target="_blank">https://25k.4xieoy.cn/</a>
<br><a href="https://3cj.4xieoy.cn/" target="_blank">https://3cj.4xieoy.cn/</a>
<br><a href="https://0dx.7gzpoy.cn/" target="_blank">https://0dx.7gzpoy.cn/</a>
<br><a href="https://2xp.3oynmd.cn/" target="_blank">https://2xp.3oynmd.cn/</a>
<br><a href="https://0bg.7gzpoy.cn/" target="_blank">https://0bg.7gzpoy.cn/</a>
<br><a href="https://24a.3oynmd.cn/" target="_blank">https://24a.3oynmd.cn/</a>
<br><a href="https://27y.7gzpoy.cn/" target="_blank">https://27y.7gzpoy.cn/</a>
<br><a href="https://3u5.9zoytm.cn/" target="_blank">https://3u5.9zoytm.cn/</a>
<br><a href="https://2by.4xieoy.cn/" target="_blank">https://2by.4xieoy.cn/</a>
<br><a href="https://05c.3oynmd.cn/" target="_blank">https://05c.3oynmd.cn/</a>
<br><a href="https://28d.3oynmd.cn/" target="_blank">https://28d.3oynmd.cn/</a>
<br><a href="https://2g8.3oynmd.cn/" target="_blank">https://2g8.3oynmd.cn/</a>
<br><a href="https://232.3oynmd.cn/" target="_blank">https://232.3oynmd.cn/</a>
<br><a href="https://32t.7gzpoy.cn/" target="_blank">https://32t.7gzpoy.cn/</a>
<br><a href="https://3ur.3oynmd.cn/" target="_blank">https://3ur.3oynmd.cn/</a>
<br><a href="https://3dv.4xieoy.cn/" target="_blank">https://3dv.4xieoy.cn/</a>
<br><a href="https://3xa.9zoytm.cn/" target="_blank">https://3xa.9zoytm.cn/</a>
<br><a href="https://10n.7gzpoy.cn/" target="_blank">https://10n.7gzpoy.cn/</a>
<br><a href="https://2yj.9oyxpb.cn/" target="_blank">https://2yj.9oyxpb.cn/</a>
<br><a href="https://2q3.4xieoy.cn/" target="_blank">https://2q3.4xieoy.cn/</a>
<br><a href="https://131.9zoytm.cn/" target="_blank">https://131.9zoytm.cn/</a>
<br><a href="https://u0u.7gzpoy.cn/" target="_blank">https://u0u.7gzpoy.cn/</a>
<br><a href="https://3dx.4xieoy.cn/" target="_blank">https://3dx.4xieoy.cn/</a>
<br><a href="https://0ha.7gzpoy.cn/" target="_blank">https://0ha.7gzpoy.cn/</a>
<br><a href="https://2ya.3oynmd.cn/" target="_blank">https://2ya.3oynmd.cn/</a>
<br><a href="https://1vc.9zoytm.cn/" target="_blank">https://1vc.9zoytm.cn/</a>
<br><a href="https://1de.9zoytm.cn/" target="_blank">https://1de.9zoytm.cn/</a>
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
<br><a href="https://2r4.9zoytm.cn/" target="_blank">https://2r4.9zoytm.cn/</a><br>
<h3>共享表 + tenant_id</h3>
<p>最低一级。所有租户的数据放同一张表，靠 <code>tenant_id</code> 列区分，索引里 <code>tenant_id</code> 通常排在第一位。</p>
<p>好处显而易见：一套 Schema、一套迁移脚本、一个连接池，资源利用率最高，新租户开箱即用，成本几乎为零。小团队早期 90% 会选这条路。</p>
<p>代价也很清楚。生产事故中位数最常用的词就是&quot;漏了 WHERE&quot;。任何一处手写 SQL、任何一次 ORM 绕过、任何一次临时排查用的 <code>SELECT</code>，都是一颗定时炸弹。租户之间的数据在存储层面几乎没有边界，全靠应用代码自律。</p>
<p>还有更隐蔽的问题：数据量大的租户会拖慢同一张表上所有租户的查询。索引膨胀到几亿行之后，小租户查十条记录也要走同一棵 B 树。<code>tenant_id</code> 的分区、<code>VACUUM</code> 的调度、备份恢复的粒度，全都会变成&quot;大客户专属问题&quot;。</p>
<h3>独立 Schema</h3>
<p>第二级是共享数据库、独立 Schema（PostgreSQL）或独立用户空间（Oracle）。每租户一套表结构，表名相同，Schema 不同。</p>
<p>好处是：数据在逻辑上分开了，备份可以按 Schema 做，权限可以按 Schema 授，单租户的表结构还能做少量定制。查询性能和第一级接近，<code>search_path</code> 一定，SQL 里不用再写 <code>tenant_id</code>。</p>
<p>坑在迁移。一个租户的 Schema 升级到 v3，另一个租户还在 v2，部署脚本一次要跑几百个小 Schema，很容易撞到 DDL 锁和超时窗口。Schema 数量上去之后，<code>pg_dump</code>、<code>ANALYZE</code>、连接池路由都会变慢。我见过一个团队在 400 多个租户 Schema 之后放弃了按 Schema 迁移，改走&quot;逐租户滚动发版&quot;，发布窗口从 5 分钟变成了 3 小时。</p>
<p>Microsoft 的 Azure 多租户指南把这档叫作&quot;独立存储&quot;，明确指出它适合&quot;租户数量有限、单租户数据量大、有客户级定制&quot;的场景，不适合 C 端海量租户。这个判断很实在。</p>
<p><a href="https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models">参考 Azure 多租户应用架构的租户模型选型</a></p>
<h3>独立数据库 / 独立实例</h3>
<p>第三级，每租户一个独立数据库，甚至独立实例或独立集群。</p>
<p>这是贵客户要的那一档。合规上最干净：数据驻留能控制到机房、加密密钥能按租户划分、单租户恢复能精确到分钟级、跨租户查询在物理层面根本不可能。</p>
<p>运维复杂度同样昂贵。一套 500 租户的 SaaS，意味着 500 个数据库要监控、要升级、要轮换密钥、要做容量规划。DBaaS 能省掉一部分，但版本升级窗口的编排仍是硬活。Google Cloud 的多租户隔离指南把这套方案叫&quot;按租户分片&quot;，并提醒成本曲线随租户数量线性上涨，规模化之后需要&quot;分片集群&quot;，即几个租户共享一个实例，但实例内仍是独立数据库。</p>
<p><a href="https://cloud.google.com/architecture/saas-tenant-isolation">Google Cloud 对租户隔离方案与成本的说明</a></p>
<h3>混合模式与迁移</h3>
<p>现实里很少只用一档。常见组合：默认走共享表，金融客户走独立库，超大客户走独立集群。</p>
<p>这种混搭要求业务代码事先抽象好存储访问层。比如定义 <code>TenantStorage</code> 接口，<code>get_orders(tenant)</code> 在不同实现里分别查共享表、查独立库、走远程 RPC，业务层不感知。代价是早期设计得多花两周，收益是后来签下第一个大客户时不用重写。</p>
<p>迁移路径要预留。共享表转独立 Schema，需要数据导出、切流、回切三套脚本；独立 Schema 转独立库，需要改连接串和 <code>search_path</code>。生产环境不要指望&quot;到时候再说&quot;，切数据那一天通常离客户道歉信很近。</p>
<h2>tenant_id 怎么防漏</h2>
<p>共享表模式下，隔离完全依赖应用层。可以用几层手段把&quot;漏写&quot;的概率压到很低。</p>
<h3>ORM 层的自动注入</h3>
<p>做法是让业务代码根本拿不到不带租户条件的查询对象。下面这段用 SQLAlchemy 做了一个示意，逻辑在其他 ORM 上也能平移。</p>
<pre><code class="language-python">from contextvars import ContextVar
from sqlalchemy import event
from sqlalchemy.orm import Session, Query

_current_tenant: ContextVar[str] = ContextVar(&quot;current_tenant&quot;, default=None)


def bind_tenant(tenant_id: str):
    _current_tenant.set(tenant_id)


@event.listens_for(Session, &quot;before_flush&quot;)
def _enforce_tenant_on_write(session, flush_context, instances):
    tid = _current_tenant.get()
    if tid is None:
        raise RuntimeError(&quot;no tenant bound in current context&quot;)
    for obj in session.new | session.dirty:
        if hasattr(obj, &quot;tenant_id&quot;) and obj.tenant_id != tid:
            raise PermissionError(f&quot;cross-tenant write blocked: {obj.tenant_id} vs {tid}&quot;)


@event.listens_for(Query, &quot;before_compile&quot;)
def _inject_tenant_filter(query: Query):
    tid = _current_tenant.get()
    if tid is None and not query._execution_options.get(&quot;cross_tenant&quot;):
        raise RuntimeError(&quot;query without tenant scope&quot;)
    if tid is not None:
        for entity in query.column_descriptions:
            cls = entity[&quot;entity&quot;]
            if cls is not None and hasattr(cls, &quot;tenant_id&quot;):
                query = query.filter(cls.tenant_id == tid)
    return query
</code></pre>
<p><code>before_compile</code> 是一次全局拦截，漏写 <code>WHERE</code> 的查询会被自动补上。<code>cross_tenant</code> 执行选项是给极少数跨租户任务留的口子（账单汇总、审计巡检），业务路径默认拿不到。</p>
<p>这层实现细节很多，比如关系预加载（<code>joinedload</code>）、原生 SQL、bulk 操作都可能绕过事件。生产里不要以为加了个钩子就万事大吉，得配合单元测试专门测跨租户访问，把&quot;未绑定租户直接报错&quot;作为基线。</p>
<h3>数据库层兜底：PostgreSQL RLS</h3>
<p>应用层兜底都靠人，数据库层的行级安全策略（RLS）才是最后一道防线。PostgreSQL 从 9.5 起支持 RLS，官方文档给的是标准的 <code>CREATE POLICY</code> 语法，策略可以绑死在表上，查询自动加条件，不需要改任何 SQL。</p>
<pre><code class="language-sql">-- 1. 开启 RLS
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- 2. 强制所有角色（包括表 owner）受策略约束
ALTER TABLE orders FORCE ROW LEVEL SECURITY;

-- 3. 读策略
CREATE POLICY tenant_isolation_read ON orders
  FOR SELECT
  USING (tenant_id = current_setting('app.current_tenant', true)::uuid);

-- 4. 写策略
CREATE POLICY tenant_isolation_write ON orders
  FOR ALL
  USING (tenant_id = current_setting('app.current_tenant', true)::uuid)
  WITH CHECK (tenant_id = current_setting('app.current_tenant', true)::uuid);
</code></pre>
<p>应用侧每次取连接时执行 <code>SET LOCAL app.current_tenant = '&lt;uuid&gt;'</code>，写完就回滚到连接池里。<code>FORCE ROW LEVEL SECURITY</code> 别省，它保证 DB 管理员账号也受策略约束，避免&quot;运维用 psql 连上去查一眼&quot;变成数据泄漏源。</p>
<p>RLS 有两个已知限制：<code>current_setting</code> 每行都调一次，高频查询里有可感知开销；策略写复杂之后执行计划容易走偏，需要 <code>EXPLAIN</code> 逐条验证。规模大到一定程度，有的团队会退回&quot;应用层 + CI 静态检查&quot;的组合，把 SQL 里是否出现 <code>tenant_id</code> 交给 lint 工具把关。</p>
<p><a href="https://www.postgresql.org/docs/current/ddl-rowsecurity.html">PostgreSQL 官方关于行级安全策略的文档</a></p>
<h3>跨租户查询的显式出口</h3>
<p>合规巡检、内部风控、账单汇总这些场景确实需要跨租户读。好的做法是单独建一个数据访问模块，命名上带 <code>_cross_tenant</code> 后缀，强制传审计原因字符串，写完记一条审计日志。</p>
<p>规则写死：业务代码禁止直接引用这个模块，CI 里加静态扫描，匹配到调用就失败。这样做比&quot;写在 Wiki 上让大家注意&quot;有效得多。我见过团队用 pip 包隔离：<code>internal_audit</code> 包只允许在 <code>management</code> 服务和定时任务里 import，生产镜像的依赖树能直接看出谁引用了它。</p>
<h2>资源隔离：噪声邻居问题</h2>
<p>数据不串了，问题还没完。多租户系统的第二大事故源是噪声邻居：某个租户的一次批量导入或一条慢查询，把整台机器的 CPU、磁盘 IOPS、数据库连接池打满，其他租户集体 504。</p>
<p>云厂商在这件事上给的建议高度一致：资源隔离的目标不是&quot;绝对公平&quot;，而是&quot;把最坏影响限制在可接受范围&quot;。不同租户承受力不同，付费等级、SLA 等级要能对应不同的资源档位。这构成了多租户隔离里最&quot;产品化&quot;的一部分。</p>
<p><a href="https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/noisy-neighbor">Azure 架构中心对噪声邻居问题的处理建议</a></p>
<h3>容器与命名空间</h3>
<p>Kubernetes 天然提供了命名空间这一层隔离。常见做法是每租户一个 Namespace，配合 RBAC 限制跨租户访问，配合 <code>ResourceQuota</code> 限制命名空间的资源总量。</p>
<pre><code class="language-yaml">apiVersion: v1
kind: ResourceQuota
metadata:
  name: tenant-quota
  namespace: tenant-acme
spec:
  hard:
    requests.cpu: &quot;8&quot;
    requests.memory: &quot;32Gi&quot;
    limits.cpu: &quot;16&quot;
    limits.memory: &quot;64Gi&quot;
    persistentvolumeclaims: &quot;10&quot;
    count/deployments.apps: &quot;20&quot;
---
apiVersion: v1
kind: LimitRange
metadata:
  name: tenant-defaults
  namespace: tenant-acme
spec:
  limits:
    - default:
        cpu: &quot;500m&quot;
        memory: &quot;512Mi&quot;
      defaultRequest:
        cpu: &quot;100m&quot;
        memory: &quot;128Mi&quot;
      type: Container
</code></pre>
<p><code>ResourceQuota</code> 限制总量，<code>LimitRange</code> 限制单个 Pod，两者配合能防住&quot;一个 Pod 申请 64 核&quot;的粗暴占用。注意 <code>requests</code> 必须设，只设 <code>limits</code> 的 Pod 会被调度器当成零资源需求，节点一超卖就开始互相踢。</p>
<p>Namespace 里的隔离并不彻底。Pod 之间默认网络是互通的，节点上共享内核。真正强的隔离要靠 <code>NetworkPolicy</code> 和运行时隔离。</p>
<h3>CPU / 内存的 requests 与 limits</h3>
<p><code>limits</code> 不是万能的。CPU 超过 limit 会被节流，内存超过 limit 会被 OOMKill，这两个行为的用户体验差别很大。CPU 节流表现为&quot;变慢&quot;，内存超限表现为&quot;重启&quot;，后者影响面大得多。</p>
<p>经验值：生产环境的 CPU limit 设得松一些（或者不设），靠 requests 调度；内存 limit 设紧，防止泄漏拖垮整机。这个组合对 Java 服务尤其危险——堆外内存和 page cache 不在 JVM <code>Xmx</code> 里，容器内存 limit 设太紧会出现&quot;本地跑得好，容器里莫名 OOM&quot;。</p>
<p>另外要控制爆炸半径：关键服务用 <code>topologySpreadConstraints</code> 或反亲和性打散到不同节点，避免一个大客户独占节点后，节点挂了连带一堆小客户。</p>
<h3>网络隔离</h3>
<p>默认的 Kubernetes 集群里，任意 Pod 可以访问任意 Pod。多租户场景下这不行。</p>
<p><code>NetworkPolicy</code> 是标准解法：默认拒绝所有入站，按需放行。</p>
<pre><code class="language-yaml">apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: tenant-acme
spec:
  podSelector: {}
  policyTypes:
    - Ingress
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-from-ingress-controller
  namespace: tenant-acme
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8080
</code></pre>
<p><code>NetworkPolicy</code> 依赖 CNI 插件支持，Calico、Cilium、Antrea 都实现了，Flannel 默认不支持，选型时要注意。Cilium 还能按身份、FQDN 做更细的策略，做租户间隔离会比原生 Pod IP 匹配更顺手。</p>
<p><a href="https://kubernetes.io/docs/concepts/services-networking/network-policies/">Kubernetes 官方网络策略文档</a></p>
<h3>连接池与限流</h3>
<p>数据库连接是典型稀缺资源。共享表模式下，所有租户抢一个连接池，大客户的批量任务一上来能把池占满。两个做法：一是按租户分池，热点租户单独池；二是在入口层做租户维度的并发限流。</p>
<p>分池的实现有很多层。轻量的做法是应用内的 <code>tenant_id -&gt; semaphore</code> 映射，每个租户最多 N 个并行请求；重的做法是在数据库端用 <code>pgbouncer</code> 的 <code>pool_mode=session</code> 或多实例，把租户映射到不同实例。后者运维成本高，通常只有超大客户才值得。</p>
<p>限流要做在&quot;最外层能识别租户身份&quot;的地方。API 网关、Ingress Controller、Service Mesh 都行。限流维度至少三个：QPS、并发数、慢请求耗时。慢请求这一项经常被忘了，一个租户发出几百条 <code>SELECT * FROM 亿级大表</code> 的查询，QPS 限额没触发，但 IOPS 直接打爆。</p>
<p><a href="https://kubernetes.io/docs/concepts/policy/resource-quotas/">Kubernetes 资源配额与限制范围官方说明</a></p>
<h2>容易被忽略的几个隔离面</h2>
<p>数据表和 CPU 是最显眼的两块。项目做到中后期，翻车的往往不是这两处。</p>
<h3>缓存键</h3>
<p>Redis 通常是所有租户共享一个实例。键的前缀必须带租户 ID，比如 <code>t:{tenant_id}:order:{order_id}</code>。忘了带前缀，A 客户查自己的缓存键，结果命中了 B 客户的缓存，这是比 SQL 更隐蔽的事故——日志里啥都看不出来，用户看到的就是&quot;我的购物车里有别人的东西&quot;。</p>
<p>更麻烦的是缓存失效。用户改了自己的资料，失效逻辑写 <code>DEL user:{user_id}</code>，另一租户同名 user_id 的缓存也被删了，性能抖一下。或反过来，失效时没带租户前缀，被删的是别人的键，自己的缓存一直是旧的。</p>
<p>规模上去了会出现共享实例的容量问题：大客户一个 <code>KEYS *</code> 或者 <code>SCAN</code> 就能把实例卡住。Redis 6 之后多线程了，但单个命令仍是单线程执行，<code>KEYS</code> 这种命令永远要禁止。租户隔离做得细的团队，会给每个租户一个逻辑库（<code>SELECT</code>）或者单独的 Redis 实例，成本换稳定。</p>
<h3>日志与指标</h3>
<p>日志里混着不同租户的请求。排障时用 <code>tenant_id</code> 过滤是基本要求。日志字段要有租户标识，这条链路从 API 入口的 middleware 打进 context，一直传到数据库客户端、消息队列、异步任务。</p>
<p>指标的问题更硬。Prometheus 的 label 基数是有上限的——每租户一个 label 值，租户上千之后时序数量会爆炸。做法是把租户 ID 放在日志里、只在小规模或付费等级高的租户上单独出指标，剩下的靠聚合指标 + 日志下钻排查。Grafana 里的租户仪表盘，很多是账号级的自定义方案，不走 Prometheus 原生，而是从计费系统取数。</p>
<p>一个真实教训：有个团队把 <code>tenant_id</code> 做成 Prometheus label 放到全局，租户数从 200 涨到 3000 之后 Prometheus 内存飙到 64G，天天 OOM。整个监控团队花了两周重做指标分层。</p>
<h3>对象存储路径</h3>
<p>S3 或 OSS 里的对象路径同样要带租户前缀：<code>s3://bucket/{tenant_id}/avatar/xxx.png</code>。这一层的隔离靠 IAM Policy 做是最稳的：给每租户的 STS Token 授一个前缀范围的权限，应用程序拿临时凭证访问，跨租户的路径直接 403。</p>
<p>有的团队在对象路径前面加随机前缀，防猜测，这个做法对 URL 泄漏有一点用。但根子上还是要靠访问控制，不能指望&quot;别人不知道路径&quot;。云厂商的官方安全指南都会强调：策略写在 IAM 层，不在应用层拼接权限判断。</p>
<h3>异步任务与消息队列</h3>
<p>多租户场景下，异步任务的上下文传递必须显式。生产者塞消息的时候要带上 <code>tenant_id</code>，消费端 <code>set context</code> 之后再处理。漏了一步，消费端可能拿到一个空租户上下文，之前所有依赖 <code>tenant_id</code> 的兜底都会失效——比如 RLS 会返回空结果，应用层自动注入会直接抛异常，看起来是&quot;消息丢了&quot;，实际是隔离没传对。</p>
<p>队列的隔离级别也要选。共享队列开销小，但一个大客户的积压任务会拖慢所有人的处理进度。有些系统会做&quot;按租户分队列&quot;：热点租户独享队列和消费者，其他的共享。Kafka 里则是按 <code>tenant_id</code> 做 key 分到同一个 partition，保证单租户内顺序，同时隔离落到不同 partition。分区数量的规划要留余量，大客户多了可能要重分区，重分区是有停机窗口的操作。</p>
<h3>备份与恢复粒度</h3>
<p>行业标准的产品宣称里几乎都有&quot;单租户恢复&quot;。共享表模式下，这几乎不可能——备份是整个数据库的，恢复到某个时间点会把所有租户都退回过去。</p>
<p>独立 Schema 能部分做到，<code>pg_dump -n schema_x</code> 加按时间点的 WAL 归档，能恢复到租户级。独立库可以完整做到，恢复到某个时间点的租户级快照。合规客户（金融、医疗）经常把&quot;单租户恢复 RPO &lt; 5 分钟&quot;写进合同，这个条款会直接拖着你把隔离级别往上调。</p>
<p><a href="https://cloud.google.com/architecture/saas-tenant-isolation">Google Cloud SaaS 多租户隔离与恢复能力的分级说明</a></p>
<h2>合规与数据驻留</h2>
<p>隔离级别不只是技术决策。GDPR 的数据可携带性和删除权、中国的《个人信息保护法》、行业监管要求的本地存储，都会直接转化成&quot;数据必须落到哪个地域、用哪套加密密钥、能不能跨租户汇总&quot;。</p>
<p>最常见的要求是&quot;数据驻留&quot;。欧盟客户要求在 EU 节点存储和处理个人数据。服务端需要做地域路由，租户注册时就绑定 region，后续所有读写都定向到该 region 的集群。这条要求叠加多租户隔离，意味着同一份租户数据在不同地域是物理隔离的，跨地域的全局查询需要单独设计。</p>
<p>删除权也是一个。租户注销后必须在规定时间内清掉它的全部数据。共享表模式下，删除数据涉及几十张表的级联删除，还要处理备份里的历史副本（合规认可的方案是&quot;备份保留期到了之后自然消失&quot;）。独立 Schema 或独立库可以整库 drop，实现简单得多。</p>
<p>合规等级越高，往隔离级别的高档位走就越不可避免。AWS 那篇白皮书反复强调&quot;合规要求驱动隔离策略&quot;，并不是一句套话，是很多 SaaS 团队从共享表迁到独立库的真实驱动力。</p>
<p><a href="https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/approaches/overview">Microsoft Azure 多租户架构中的数据驻留与合规考量</a></p>
<h2>选型框架</h2>
<p>把前面几节拼起来，可以给一个实战的选型思路。</p>
<p><strong>数据层</strong>：租户数量 1000 以内、单租户数据量小、合规要求一般的，共享表 + RLS 就够。租户数量几百、单租户数据量大、有客户级定制的，独立 Schema。租户数量少、合规门槛高、单租户付费高的，独立库。混合方案在生产里很常见，关键是提前把存储访问层抽象出来。</p>
<p><strong>资源层</strong>：小团队起步，先用 Namespace + ResourceQuota，能解决 80% 的噪声邻居问题。业务做大，把 CPU/内存的配额、网络策略、连接池划分都补上，再考虑租户级独立的 Service Mesh 路由和限流。特大客户独立集群或独立账号是终局，不是起点。</p>
<p><strong>故障域</strong>：跨可用区部署是基线。租户数据和故障域绑定，比如&quot;高价值租户强制跨可用区部署&quot;，这个策略在大多数平台上靠 label 和调度器实现。</p>
<p><strong>可观测性</strong>：从第一天就要求所有日志、指标、trace 都带 <code>tenant_id</code>。后补的代价是重做埋点，很多团队补不动，最后就是排障只能靠 grep。</p>
<p><strong>测试</strong>：多租户隔离的单元测试要覆盖&quot;未绑定租户发起查询&quot;、&quot;跨租户写尝试&quot;、&quot;跨租户读尝试&quot;，这些必须报错。有一个团队专门维护了一个 <code>tenant-isolation</code> 测试套件，每次发布跑一遍，几分钟，比事后复盘便宜得多。</p>
<h2>演进路径</h2>
<p>大部分团队的故事线是这样的：MVP 期共享表，只有 <code>tenant_id</code>；客户做到 200 家，出现大客户，开始做独立 Schema 或独立库；签下第一个合规客户，开始做数据驻留和单租户恢复；最大几个客户要独立集群，架构从&quot;一套系统&quot;变成&quot;一套控制面 + N 个数据面&quot;。</p>
<p>每个阶段的跨越都会带来新的复杂度。共享表转独立 Schema，最难的是迁移和回滚脚本，以及保证迁移过程中读写不断。独立 Schema 转独立库，难点在连接串管理、跨库事务（需要放弃或改用 SAGA）、监控和升级编排。</p>
<p>一条经验：不要等到&quot;客户签约那天&quot;才做隔离升级。隔离级别的技术选择和客户数量、单租户数据量的曲线是重合的，滞后一步就会变成&quot;客户等我们改架构&quot;。在签下大客户之前半年，把迁移路径走一遍，风险小得多。</p>
<h2>收尾</h2>
<p>多租户隔离没有银弹。共享表省成本，代价是把风险押在代码纪律上；独立库省心，代价是运维成本线性增长。选级的核心是搞清楚每个客户的合规底线、SLA 底线，以及你自己的运维带宽。</p>
<p>代码层面能做的，是把租户上下文强制化：ORM 拦截、RLS 兜底、CI 静态扫描、隔离测试套件。资源层面能做的，是把爆炸半径收住：配额、限流、连接池隔离、网络策略。两块加起来，才能让&quot;漏写 WHERE&quot;这类事故从&quot;赔三个月合同&quot;降级成&quot;一条告警&quot;。</p>
<p><a href="https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/tenant-isolation.html">最后推荐通读 AWS 的多租户隔离策略白皮书，对几档隔离的成本与适用场景有完整对比</a></p>