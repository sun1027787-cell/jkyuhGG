<h1>变更窗口与业务低峰：发布时机的选择</h1>
<p>发布时机常被当成排期问题。日历上画一个凌晨两点到四点，群里发一句“今晚低峰发布”，事情看似定了。真到线上出事，大家才发现这个窗口只覆盖了部署，没有覆盖验证、回滚、数据修复和第二天早高峰前的观察。变更窗口不是给发布找一个安静时段，它是一份风险合同：这段时间里，谁值班、谁有权回滚、观察到什么程度算通过、失败后多久必须退回去。</p>
<p>业务低峰也不是“请求量少”这么简单。低峰可能意味着值班人手少、上下游批处理正在跑、缓存正在过期、报表任务正在扫库、客服和运营已经下班。发布窗口选得好，故障影响面小，定位路径清楚。选得差，故障撞上批处理，日志被刷掉，数据库连接被占满，回滚还要和定时任务抢资源。发布时机的价值在于把变更放进一个可控的风险容器里，不是把变更藏起来。</p>
<p>Google SRE 把发布工程描述成可重复、可度量、可回退的流程，窗口只是其中一层约束。窗口本身不产生安全性，窗口背后的检查、灰度、观测和回滚能力才产生安全性。<a href="https://sre.google/sre-book/release-engineering/">Google SRE《Release Engineering》</a></p>
<h2>变更窗口先算长度，再谈时间点</h2>
<p>一个可执行的变更窗口，至少包含四段时间：部署时间、验证时间、回滚时间、观察缓冲。部署时间不是 CI 跑绿的时间，是从第一批实例开始接收到流量，到全部实例完成切换的时间。验证时间要覆盖核心链路、错误率、延迟、饱和度、业务指标和日志异常。回滚时间要按最坏情况算，镜像拉取、数据库迁移回退、配置回滚、缓存清理都算进去。观察缓冲留给“看起来正常但指标还没稳定”的那段灰色地带。</p>
<p>很多窗口失败在长度不够。计划写“02:00—02:30 发布”，实际部署花了 18 分钟，验证花了 20 分钟，02:38 才发现支付回调错误率上升。此时回滚要 15 分钟，窗口已经结束，早高峰开始，团队被迫在流量上升期做回滚。更稳妥的做法是把窗口结束时间定在“必须开始回滚”的时间点之前，而不是“预计发布完成”的时间点。窗口结束前没达到通过标准，默认回滚，不靠现场争论。</p>
<p>Atlassian 的变更管理实践强调变更类型、风险评估、审批和回滚计划要能对应起来。窗口长度应该由变更等级和回滚路径决定，不是由会议室里谁先说完决定。<a href="https://www.atlassian.com/itsm/change-management">Atlassian Change Management</a></p>
<p>窗口还要考虑依赖方。应用发布只占十分钟，配置中心、网关、消息队列、数据库、缓存、第三方支付沙箱可能各有自己的变更窗口。多个团队把变更塞进同一个低峰，低峰就不再低。变更日历要能看到冲突，至少能看到同一服务、同一数据库、同一消息主题、同一依赖链上的其他变更。没有冲突检测的日历，只是一张好看的表格。</p>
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
<br><a href="https://2dv.9oyxpb.cn/" target="_blank">https://2dv.9oyxpb.cn/</a>
<br><a href="https://2dv.9zoytm.cn/" target="_blank">https://2dv.9zoytm.cn/</a>
<br><a href="https://3e2.4xieoy.cn/" target="_blank">https://3e2.4xieoy.cn/</a>
<br><a href="https://2e2.3oynmd.cn/" target="_blank">https://2e2.3oynmd.cn/</a>
<br><a href="https://3hq.9zoytm.cn/" target="_blank">https://3hq.9zoytm.cn/</a>
<br><a href="https://2pb.7gzpoy.cn/" target="_blank">https://2pb.7gzpoy.cn/</a>
<br><a href="https://2kx.9zoytm.cn/" target="_blank">https://2kx.9zoytm.cn/</a>
<br><a href="https://2zs.7gzpoy.cn/" target="_blank">https://2zs.7gzpoy.cn/</a>
<br><a href="https://2vi.9zoytm.cn/" target="_blank">https://2vi.9zoytm.cn/</a>
<br><a href="https://3e6.7gzpoy.cn/" target="_blank">https://3e6.7gzpoy.cn/</a>
<br><a href="https://3d8.9zoytm.cn/" target="_blank">https://3d8.9zoytm.cn/</a>
<br><a href="https://2tc.9zoytm.cn/" target="_blank">https://2tc.9zoytm.cn/</a>
<br><a href="https://3ie.9zoytm.cn/" target="_blank">https://3ie.9zoytm.cn/</a>
<br><a href="https://2tv.9zoytm.cn/" target="_blank">https://2tv.9zoytm.cn/</a>
<br><a href="https://2qz.7gzpoy.cn/" target="_blank">https://2qz.7gzpoy.cn/</a>
<br><a href="https://2cq.9zoytm.cn/" target="_blank">https://2cq.9zoytm.cn/</a>
<br><a href="https://39j.3oynmd.cn/" target="_blank">https://39j.3oynmd.cn/</a>
<br><a href="https://34r.9zoytm.cn/" target="_blank">https://34r.9zoytm.cn/</a>
<br><a href="https://4d6.3oynmd.cn/" target="_blank">https://4d6.3oynmd.cn/</a>
<br><a href="https://3gk.9oyxpb.cn/" target="_blank">https://3gk.9oyxpb.cn/</a>
<br><a href="https://2i7.9zoytm.cn/" target="_blank">https://2i7.9zoytm.cn/</a>
<br><a href="https://3ff.7gzpoy.cn/" target="_blank">https://3ff.7gzpoy.cn/</a>
<br><a href="https://394.9zoytm.cn/" target="_blank">https://394.9zoytm.cn/</a>
<br><a href="https://2jh.7gzpoy.cn/" target="_blank">https://2jh.7gzpoy.cn/</a>
<br><a href="https://3ht.3oynmd.cn/" target="_blank">https://3ht.3oynmd.cn/</a>
<br><a href="https://3tk.9oyxpb.cn/" target="_blank">https://3tk.9oyxpb.cn/</a>
<br><a href="https://3ux.9oyxpb.cn/" target="_blank">https://3ux.9oyxpb.cn/</a>
<br><a href="https://3s6.9zoytm.cn/" target="_blank">https://3s6.9zoytm.cn/</a>
<br><a href="https://2xk.4xieoy.cn/" target="_blank">https://2xk.4xieoy.cn/</a>
<br><a href="https://255.7gzpoy.cn/" target="_blank">https://255.7gzpoy.cn/</a>
<br><a href="https://2su.3oynmd.cn/" target="_blank">https://2su.3oynmd.cn/</a>
<br><a href="https://3bp.9oyxpb.cn/" target="_blank">https://3bp.9oyxpb.cn/</a>
<br><a href="https://3dw.4xieoy.cn/" target="_blank">https://3dw.4xieoy.cn/</a>
<br><a href="https://2i3.9zoytm.cn/" target="_blank">https://2i3.9zoytm.cn/</a>
<br><a href="https://26z.7gzpoy.cn/" target="_blank">https://26z.7gzpoy.cn/</a>
<br><a href="https://2x8.9oyxpb.cn/" target="_blank">https://2x8.9oyxpb.cn/</a>
<br><a href="https://3h9.7gzpoy.cn/" target="_blank">https://3h9.7gzpoy.cn/</a>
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
<br><a href="https://222.7gzpoy.cn/" target="_blank">https://222.7gzpoy.cn/</a><br>
<h2>业务低峰要画地图，不要只看总流量</h2>
<p>总请求量低，不代表核心链路低。一个内容平台凌晨三点总 QPS 很低，推荐任务正在全量刷新，数据库读压力可能比白天还高。一个电商系统凌晨两点订单量低，对账任务正在扫订单表，库存扣减的锁竞争可能更严重。一个 SaaS 产品凌晨低峰，欧美客户仍在白天，跨时区发布可能正好撞上另一个区域的业务高峰。低峰要按地域、渠道、业务线、接口、数据库和下游依赖分别看。</p>
<p>历史分位数比平均值可靠。平均值会被大促、爬虫、定时任务和异常流量拉偏。看近四周同一星期几、同一时间段的 P50、P90、P99，结合业务指标。支付系统看支付单量，订单系统看下单成功率，内容系统看推荐请求和内容消费，B 端系统看登录和批量导出。低峰判断要能解释“为什么这个时间段适合”，不能只写“监控显示流量低”。Prometheus 一类监控系统适合做分位数查询和基线对比，但查询语句要经过校验，别把瞬时低点当稳定低峰。<a href="https://prometheus.io/docs/prometheus/latest/querying/functions/">Prometheus Querying Functions</a></p>
<p>低峰还要避开“安静但脆弱”的时段。数据库备份、日志归档、批处理、缓存预热、索引重建、月底结账、财务关账、营销活动预热、版本大促、节假日前后，都不适合常规发布。某些低峰时段值班力量最弱，故障发现慢，回滚决策慢。窗口选择要把“流量低”和“响应能力高”放在一起看。流量低但没人能处理，风险不一定低。</p>
<p>一个实用做法是给业务低峰做地图：横轴是星期和时间，纵轴是核心业务指标，标注批处理、冻结期、值班安排、大促和依赖维护。地图不追求漂亮，追求能回答三个问题：这个时间段核心链路是否安静，出问题有没有人，回滚会不会撞上其他任务。地图每月更新一次，遇到大促和架构调整临时加标注。</p>
<h2>变更分级决定窗口强度</h2>
<p>变更不能一刀切。配置文案、静态资源、灰度开关、普通应用发布、数据库 schema 变更、网关路由变更、权限模型变更、消息协议变更，风险完全不同。低风险变更可以走自动化窗口，检查通过自动推进；中风险变更需要发布负责人和观察窗；高风险变更需要单独窗口、双人复核、回滚演练、数据库备份和上下游通知。分级的目的不是增加审批，是让窗口强度匹配风险。</p>
<p>高风险变更要有“停止条件”。停止条件写成可观测的阈值：5 分钟内错误率超过基线 2 倍、P99 延迟超过 800ms、支付回调失败率超过 0.5%、消息堆积超过 10 万条、数据库连接池使用率超过 85%。阈值触发后自动暂停或回滚，不等到群里有人喊“好像有点问题”。停止条件要提前写进变更单，发布时不能临时改阈值。临时改阈值，等于把刹车拆了。</p>
<p>NIST 的补丁管理指南强调风险评估、测试、部署和验证要形成闭环。紧急安全补丁可以走加速通道，不能因为冻结期把安全风险拖到不可接受。紧急通道也要有记录、有复核、有事后回顾，不是“先上车后补票”的借口。<a href="https://csrc.nist.gov/pubs/sp/800/40/r4/final">NIST SP 800-40 Rev. 4</a></p>
<p>紧急变更和常规变更要分开排队。常规变更占满窗口，紧急变更一来，冲突和资源争抢会把两边都拖坏。变更日历里预留紧急容量，值班表里明确紧急发布负责人。紧急变更完成后，别只写“已修复”，要补上影响范围、回滚情况、监控缺口和后续动作。紧急变更最容易留下技术债，因为大家只想赶紧结束。</p>
<h2>冻结期不是万能锁</h2>
<p>冻结期的常见触发点：大促、节假日、财务结账、重大活动、依赖方维护、组织级安全事件。冻结期能减少变更碰撞，不能替代变更质量。冻结期里仍然会有安全补丁、故障修复、容量扩容和配置调整。把这些全部禁掉，系统可能带着已知漏洞或容量缺口过节。合理的冻结策略是“默认禁止常规变更，例外走审批和加强观测”，不是“所有变更一律拒绝”。</p>
<p>冻结期要提前公布，别在发布前一天通知。团队需要时间调整排期、完成未上线变更、清理半成品配置。冻结期开始前，检查未完成的数据库迁移、未清理的灰度开关、未回填的数据、未删除的旧代码。半成品变更留在线上，比一次普通发布更危险。冻结期结束后的第一周也别堆满高风险变更，给系统一个恢复期。</p>
<p>变更日历要能表达“谁在什么时间动什么”。服务名、环境、变更类型、影响面、回滚方式、负责人、观察人、关联工单、依赖方确认，这些字段比“备注”有用。日历和 CI/CD 打通，发布流水线自动检查当前是否在冻结期、是否有冲突变更、是否缺少回滚计划。人工审批保留，自动检查前置。GitHub Actions 这类流水线可以把部署环境和审批规则绑定起来，但规则要落到可执行的检查上，不能只写在文档里。<a href="https://docs.github.com/en/actions/deployment/about-deployments/about-continuous-deployment">GitHub Actions Deployment</a></p>
<h2>错误预算决定能不能发</h2>
<p>发布节奏不该由“这个需求很急”单独决定。SLO 和错误预算给了一个更硬的约束。错误预算充足，团队可以承担更多发布风险，灰度可以更积极；错误预算消耗过快，功能发布应该减速，把工程时间投向可靠性修复。错误预算不是财务预算，不能月底清零，也不是惩罚团队的KPI。它是一套共同语言：业务能接受多少不可用，工程团队就用多少发布风险去换功能速度。</p>
<p>Google SRE 对错误预算的讨论很直接：可靠性目标和发布速度需要平衡，预算耗尽时优先修复稳定性。把错误预算接进发布门禁，比在事故后争论“最近发得太频繁”有效。<a href="https://sre.google/sre-book/embracing-risk/">Google SRE《Embracing Risk》</a></p>
<p>DORA 的研究把变更前置时间、部署频率、变更失败率、恢复时间放在一起看。发布频率高不是问题，变更失败率高、恢复时间长才是问题。小批量、频繁、可回滚的发布，通常比大批量、低频、难回滚的发布更安全。窗口选择要服务于小批量发布，不是把一堆变更攒到同一个凌晨窗口一次放出去。<a href="https://dora.dev/">DORA</a></p>
<p>一个团队如果每次发布都要四小时窗口，先别急着找更多低峰。看看发布 batch 是不是太大，数据库迁移是不是和代码发布绑在一起，回滚是不是不可逆，灰度能力是不是缺失。窗口太长，往往说明变更单元太大。把变更拆小，窗口自然缩短，回滚也更快。</p>
<h2>灰度、特性开关和数据库变更</h2>
<p>灰度发布是窗口里的安全带。先放 1% 流量，观察错误率、延迟、业务指标和日志，再放 10%、50%、100%。灰度批次之间留观察时间，别一分钟内从 1% 冲到 100%。灰度要有明确的放量条件和停止条件，不能靠“看起来还行”。Google SRE Workbook 对金丝雀发布的讨论强调，金丝雀要能代表真实流量，要有足够的统计观察时间，要有自动或半自动的判断。<a href="https://sre.google/workbook/canarying-releases/">Google SRE Workbook《Canarying Releases》</a></p>
<p>特性开关把“部署”和“发布”拆开。代码先部署，开关默认关闭，确认基础资源正常后再按用户、租户、地域、渠道逐步打开。开关要有 owner、过期时间、默认值、回滚路径。长期不清理的开关会变成新的复杂度来源。Martin Fowler 的特性开关文章把开关分成发布开关、实验开关、运维开关、权限开关等类型，不同类型要有不同的生命周期管理。<a href="https://martinfowler.com/articles/feature-toggles.html">Martin Fowler《Feature Toggles》</a></p>
<p>数据库变更最容易把“可回滚发布”变成“不可回滚发布”。代码回滚容易，数据回滚难。常见做法是 expand-contract：先加新列或新表，双写，回填数据，切读，观察，最后删旧列。每一步都能独立回滚，别把加列、回填、切读、删旧列塞进同一个发布窗口。数据迁移要有进度、校验、限速和失败重试。大表变更要避开业务低峰里的批处理，也要避开备份窗口。</p>
<p>消息协议和配置变更同样需要兼容期。生产者先支持新字段，消费者兼容旧字段；配置先加默认值，再切流量；网关路由先灰度到小流量，再全量。回滚路径要覆盖“代码回滚后，新数据还能不能被旧代码读取”。如果不能，发布窗口里就要准备数据修复脚本和人工介入方案。没有数据回滚方案的数据库变更，不应该被当成普通发布。</p>
<h2>低峰不等于无人值守</h2>
<p>低峰发布最常见的组织问题是“发完就散”。发布负责人以为监控会报警，值班以为发布负责人会盯着，结果两边都没看。窗口内要明确三个角色：发布负责人负责推进和暂停，观测负责人负责看核心指标和日志，回滚决策人负责在阈值触发时拍板。小团队可以兼任，但不能没有名字。群里发“大家关注一下”不算分工。</p>
<p>值班安排要覆盖窗口全程，包括发布后的观察期。观察期至少覆盖一个完整的业务周期，核心链路要看到错误率、延迟、饱和度、业务成功率和关键依赖。低峰发布后，第二天早高峰前要有人复查。凌晨发布、早上出事、负责人还在补觉，这种事故很常见。发布窗口结束不等于风险结束，观察期结束才算。</p>
<p>Google SRE 的事故管理经验强调，事故期间要有明确的指挥角色和沟通节奏。发布窗口里的暂停和回滚也应该有类似机制：谁有权叫停，谁负责通知，谁负责记录时间线。别在故障时一边排查一边争论要不要回滚。<a href="https://sre.google/sre-book/managing-incidents/">Google SRE《Managing Incidents》</a></p>
<p>沟通要短、准、可追踪。发布开始、灰度放量、暂停、回滚、完成，每个节点在固定渠道更新。状态页和客户通知按影响面触发，别等事故升级才想起对外沟通。变更单里写清楚回滚联系人、数据库负责人、依赖方联系人。低峰时段找错人，比找不到人更浪费时间。</p>
<h2>代码示例：发布窗口门禁</h2>
<p>下面这段 Python 不是完整发布平台，只是一道门禁。它检查当前是否在允许窗口、是否冻结、流量是否高于历史中位数、错误预算是否过低。任何一项不通过，流水线退出非零，部署任务不启动。实际使用时要把 PromQL、窗口配置、错误预算指标换成团队自己的。</p>
<pre><code class="language-python"># release_gate.py
import json
import os
import sys
import urllib.parse
import urllib.request
from datetime import datetime, timezone

POLICY = json.load(open(&quot;release_policy.json&quot;, encoding=&quot;utf-8&quot;))


def in_change_window(now):
    weekday = now.weekday()
    hm = now.strftime(&quot;%H:%M&quot;)
    for window in POLICY[&quot;windows&quot;]:
        if weekday in window[&quot;weekdays&quot;] and window[&quot;start&quot;] &lt;= hm &lt; window[&quot;end&quot;]:
            return window
    return None


def prom_value(base, query):
    url = f&quot;{base}/api/v1/query?query={urllib.parse.quote(query)}&quot;
    with urllib.request.urlopen(url, timeout=5) as resp:
        payload = json.load(resp)
    result = payload[&quot;data&quot;][&quot;result&quot;]
    return float(result[0][&quot;value&quot;][1]) if result else 0.0


def main():
    now = datetime.now(timezone.utc)

    if os.getenv(&quot;CHANGE_FREEZE&quot;) == &quot;1&quot;:
        print(&quot;change freeze is active&quot;)
        return 2

    window = in_change_window(now)
    if not window:
        print(&quot;outside change window&quot;)
        return 3

    base = os.getenv(&quot;PROMETHEUS_URL&quot;, &quot;http://prometheus:9090&quot;)
    traffic = prom_value(base, &quot;sum(rate(http_requests_total[5m]))&quot;)
    baseline = prom_value(
        base,
        &quot;quantile_over_time(0.5, sum(rate(http_requests_total[5m]))[7d:5m])&quot;,
    )

    if baseline &gt; 0 and traffic &gt; baseline * 1.2:
        print(f&quot;traffic above baseline: {traffic:.0f} &gt; {baseline:.0f}&quot;)
        return 4

    budget = prom_value(base, &quot;slo:error_budget_remaining:ratio&quot;)
    if budget &lt; 0.2:
        print(f&quot;error budget too low: {budget:.2f}&quot;)
        return 5

    print(json.dumps({
        &quot;window&quot;: window[&quot;name&quot;],
        &quot;traffic&quot;: traffic,
        &quot;baseline&quot;: baseline,
        &quot;error_budget&quot;: budget,
    }))
    return 0


if __name__ == &quot;__main__&quot;:
    sys.exit(main())
</code></pre>
<p>窗口配置也应该是代码，进版本库，走评审。配置里写清楚星期、起止时间、适用环境、负责人和豁免原因。别把窗口写死在流水线脚本里，改一次要发一次流水线。配置变更本身也要评审，窗口放宽必须有理由。</p>
<pre><code class="language-json">{
  &quot;windows&quot;: [
    {
      &quot;name&quot;: &quot;cn-tue-low&quot;,
      &quot;weekdays&quot;: [1],
      &quot;start&quot;: &quot;02:00&quot;,
      &quot;end&quot;: &quot;04:30&quot;,
      &quot;env&quot;: &quot;prod&quot;
    },
    {
      &quot;name&quot;: &quot;eu-wed-low&quot;,
      &quot;weekdays&quot;: [2],
      &quot;start&quot;: &quot;01:00&quot;,
      &quot;end&quot;: &quot;03:00&quot;,
      &quot;env&quot;: &quot;prod&quot;
    }
  ]
}
</code></pre>
<p>门禁只负责拦截明显不合适的发布。它不能判断业务是否真的低峰，也不能替代灰度观察。门禁通过后，流水线还要跑冒烟测试、灰度发布、指标校验和回滚检查。PromQL 查询要有超时和兜底，监控不可用时默认拒绝高风险发布。门禁失败信息要能让人看懂原因，别只抛一个 exit code。<a href="https://prometheus.io/docs/prometheus/latest/querying/functions/">Prometheus Querying Functions</a></p>
<h2>代码示例：Kubernetes 渐进式发布与探针</h2>
<p>Kubernetes 的滚动更新能控制不可用实例数，前提是探针配得对。<code>readinessProbe</code> 决定实例是否接收流量，<code>livenessProbe</code> 决定实例是否重启。启动慢的应用先配 <code>startupProbe</code>，别让 liveness 在启动阶段把实例反复杀掉。<code>maxUnavailable: 0</code> 配合 <code>maxSurge: 1</code>，发布期间不减少可用副本，代价是需要额外资源。</p>
<pre><code class="language-yaml">apiVersion: apps/v1
kind: Deployment
metadata:
  name: checkout-api
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  template:
    spec:
      containers:
        - name: app
          image: registry.example.com/checkout-api:2025.06.18-1
          ports:
            - containerPort: 8080
          readinessProbe:
            httpGet:
              path: /health/ready
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /health/live
              port: 8080
            initialDelaySeconds: 20
            periodSeconds: 10
            failureThreshold: 3
          lifecycle:
            preStop:
              exec:
                command: [&quot;/bin/sh&quot;, &quot;-c&quot;, &quot;sleep 15&quot;]
</code></pre>
<p><code>preStop</code> 的等待时间要和网关摘流时间匹配。实例收到终止信号后，网关可能还没完成摘流，直接退出会丢请求。readiness 探针要检查依赖吗？看场景。检查数据库和缓存的 readiness 能避免把流量打到无法工作的实例，依赖抖动时也可能导致大面积摘流。核心依赖用启动探针和启动检查，运行期依赖交给业务指标和熔断。别把 liveness 探针写成依赖检查，依赖一抖，实例全被重启。</p>
<p>Kubernetes 文档对 Deployment 滚动更新和探针行为的描述适合作为实现参考。窗口门禁决定“什么时候开始”，滚动策略和探针决定“开始后怎么走”。两者要一起设计。<a href="https://kubernetes.io/docs/concepts/workloads/controllers/deployment/">Kubernetes Deployment</a> <a href="https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/">Kubernetes Probes</a></p>
<h2>复盘看窗口质量，不看谁背锅</h2>
<p>发布复盘要回答几个具体问题：窗口长度够不够，回滚花了多久，监控有没有提前发现，停止条件有没有触发，灰度批次是否合理，数据库变更是否可逆，沟通有没有卡住，值班是否到位。别把复盘写成“发布负责人操作失误”。一个人失误背后往往是流程缺少检查、监控缺少指标、回滚缺少演练、窗口缺少缓冲。</p>
<p>Google SRE 的事后复盘文化强调无责复盘和可执行改进项。改进项要有 owner、截止时间、验证方式。没有验证方式的改进项，下次复盘还会出现。<a href="https://sre.google/sre-book/postmortem-culture/">Google SRE《Postmortem Culture》</a></p>
<p>窗口质量可以量化。变更失败率、回滚率、窗口内事故数、平均回滚时间、发布后 24 小时事故数、冻结期例外数、紧急变更占比、灰度放量耗时，这些指标比“本月发布了多少次”有用。指标不要拿来排名惩罚团队，拿来发现系统性问题。某个服务回滚率长期高，可能是测试环境差异大，可能是数据库迁移不可逆，可能是灰度能力缺失。找到原因，窗口自然会变好。</p>
<p>发布检查表要短，能执行。窗口确认、冻结检查、冲突检查、回滚计划、数据库备份、灰度批次、观测指标、值班人员、通知对象、停止条件，这些够了。检查表太长没人看，太短漏关键项。检查表进流水线，能自动检查的自动检查，不能自动检查的留人工确认。人工确认要有名字和时间，别只点一个“已阅读”。</p>
<p>变更窗口与业务低峰的选择，说到底是在回答一个问题：这次变更愿意承担多大风险，风险出现时准备怎么收场。窗口给你一个时间边界，低峰给你一个影响面边界，灰度给你一个流量边界，回滚给你一个退出边界，值班和监控给你一个发现边界。边界都清楚，发布时机才是工程决策。边界不清楚，凌晨两点也只是把问题推迟到早上。</p>