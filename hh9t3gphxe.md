<h1>Go 运行时监控：Goroutine 与 GC 暂停</h1>
<p>线上排查 Go 服务，最容易撞见两个现象：Goroutine 数量突然涨上去，GC 暂停时间也跟着变长。很多人会把它们当成同一个问题，先抓 goroutine 栈，再去看 GC 日志，最后发现两条线只是时间上重合，根因并不在一起。Goroutine 是调度问题，GC 暂停是内存与回收问题，监控口径必须拆开。官方诊断文档把 pprof、执行跟踪、runtime/metrics 列为常用入口，这三类工具解决的是不同层面的问题。<a href="https://go.dev/doc/diagnostics">Go 官方诊断文档</a></p>
<p>我见过一个服务，Goroutine 从 800 涨到 12000，GC 暂停 p99 从 0.8ms 涨到 6ms。值班同学第一反应是 GC 把调度拖垮了。继续看堆存活对象，只有 300MB，GOGC 默认值，GC 周期没有变密。真正的问题是下游超时后没有取消请求，大量 goroutine 卡在 <code>net/http.(*persistConn).readLoop</code>。堆没怎么涨，Goroutine 涨了，GC 暂停变长只是抓栈和调度抖动带来的伴随现象。这个案例说明：Goroutine 数量和 GC 暂停必须同时看，但不能互相替代。</p>
<h2>先把两个问题拆开</h2>
<p>Goroutine 监控至少包含四层信息：当前数量、增长斜率、运行状态分布、阻塞位置。只看数量，只能知道“多了”；看栈，才能知道“卡在哪”；看调度延迟，才能知道“排队多久”；看创建来源，才能知道“谁在造”。</p>
<p>GC 暂停监控也分三层：STW 暂停时间、GC 周期频率、GC 总成本。STW 暂停是应用真正被按住的时长，GC 周期频率反映堆增长压力，GC 总成本还包括并发标记、写屏障、mark assist、清扫等开销。把它们混成一个“GC 慢”的结论，排查会跑偏。</p>
<p><code>runtime/metrics</code> 提供的是运行时稳定指标，适合做常驻采集。<code>runtime/pprof</code> 适合抓栈和采样分析。<code>runtime/trace</code> 适合看时间轴上的调度、GC、系统调用和 goroutine 状态迁移。三者的采样频率和开销不一样，生产环境要分开设计。<a href="https://pkg.go.dev/runtime/metrics">runtime/metrics 文档</a></p>
<h2>指标口径：数量、延迟、暂停不是一回事</h2>
<p><code>/sched/goroutines:goroutines</code> 是当前 Goroutine 数量。这个值适合做趋势和突增告警，不适合单独判断泄漏。一个短连接服务在流量高峰时 Goroutine 翻倍很常见，流量回落后能降回来就不是泄漏。</p>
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
<br><a href="https://27y.7gzpoy.cn/" target="_blank">https://27y.7gzpoy.cn/</a><br>
<p><code>/sched/latencies:seconds</code> 是 Goroutine 从可运行到真正被调度的等待时间直方图。这个指标比 Goroutine 数量更接近“调度是否拥堵”。数量很高但调度延迟很低，说明很多 goroutine 在阻塞，不在抢 CPU；数量不高但调度延迟很高，说明 P 被占满、GC assist 或系统调用拖住了调度。</p>
<p><code>/gc/pauses:seconds</code> 是 STW 暂停时间直方图。它记录的是暂停事件，不是整个 GC 周期。GC 并发标记跑得再久，只要 STW 阶段短，这个指标就不会高。反过来，堆很大、根对象很多、栈扫描很重，STW 阶段会变长。</p>
<p><code>/gc/heap/live:bytes</code>、<code>/gc/heap/goal:bytes</code>、<code>/gc/cycles/total:gc-cycles</code> 要一起看。存活堆上涨会推高 GC 目标，GC 周期变密会让 CPU 成本上升。只看暂停时间，会漏掉“GC 不暂停但一直在烧 CPU”的情况。<a href="https://pkg.go.dev/runtime/metrics">runtime/metrics 指标说明</a></p>
<h2>runtime/metrics：不依赖第三方库的最小采集</h2>
<p>下面这段代码不引入 Prometheus 客户端，直接把几个关键指标打印出来。生产环境可以把输出接到日志、指标库或自定义 exporter。注意直方图是累计值，做窗口分析时要对两次采样做差分。<a href="https://pkg.go.dev/runtime/metrics">runtime/metrics 文档</a></p>
<pre><code class="language-go">package main

import (
    &quot;fmt&quot;
    &quot;runtime/metrics&quot;
    &quot;time&quot;
)

func main() {
    names := []string{
        &quot;/sched/goroutines:goroutines&quot;,
        &quot;/gc/pauses:seconds&quot;,
        &quot;/sched/latencies:seconds&quot;,
        &quot;/gc/heap/live:bytes&quot;,
        &quot;/gc/cycles/total:gc-cycles&quot;,
    }

    samples := make([]metrics.Sample, len(names))
    for i := range names {
        samples[i].Name = names[i]
    }

    for {
        metrics.Read(samples)

        for _, s := range samples {
            switch s.Value.Kind() {
            case metrics.KindUint64:
                fmt.Printf(&quot;%s=%d\n&quot;, s.Name, s.Value.Uint64())
            case metrics.KindFloat64:
                fmt.Printf(&quot;%s=%f\n&quot;, s.Name, s.Value.Float64())
            case metrics.KindFloat64Histogram:
                h := s.Value.Float64Histogram()
                fmt.Printf(&quot;%s buckets=%d p99~=%.6fs\n&quot;,
                    s.Name, len(h.Counts), histQuantile(h, 0.99))
            default:
                fmt.Printf(&quot;%s kind=%v\n&quot;, s.Name, s.Value.Kind())
            }
        }

        time.Sleep(10 * time.Second)
    }
}

func histQuantile(h *metrics.Float64Histogram, q float64) float64 {
    var total uint64
    for _, c := range h.Counts {
        total += c
    }
    if total == 0 {
        return 0
    }

    target := uint64(float64(total) * q)
    if target == 0 {
        target = 1
    }

    var acc uint64
    for i, c := range h.Counts {
        acc += c
        if acc &gt;= target {
            return h.Buckets[i]
        }
    }
    return h.Buckets[len(h.Buckets)-1]
}
</code></pre>
<p>这段代码里的 <code>histQuantile</code> 返回的是桶下界，不是精确分位数。用它做趋势判断够用，做 SLA 精确统计要保留桶边界和计数。<code>Float64Histogram</code> 的 <code>Buckets</code> 长度比 <code>Counts</code> 多 1，最后一个桶是上界。分位数落在哪个桶，只能说明范围，不能假装是精确值。</p>
<p>采集频率也要克制。10 秒一次对大多数服务够用，GC 暂停很短的在线服务可以缩短到 1 到 5 秒，但不要把它做成高基数标签。Goroutine 数量、GC 暂停、调度延迟都是运行时全局指标，按实例采集就够了，别按请求路径打标签。</p>
<h2>读直方图：p99 只是起点</h2>
<p>GC 暂停的 p99 很容易被大量正常样本稀释。一个服务每秒几百次 GC，99% 的暂停是 0.2ms，剩下 1% 是 8ms，p99 看起来还行，但每天有几十次 8ms 抖动，对延迟敏感接口已经够呛。面板上要同时放 p99、p999、最大值桶和样本总数。</p>
<p>Goroutine 调度延迟也一样。p99 高说明排队，p999 高说明长尾。调度延迟的直方图能看出 goroutine 是在“等 CPU”还是“等锁”。等锁会体现在 block profile 和 mutex profile，等 CPU 会体现在 <code>sched/latencies</code> 和 CPU profile 里的调度器热点。</p>
<p>直方图做窗口差分时，别直接把累计计数相减后丢掉桶边界。保留桶边界，按窗口计算增量计数，再算分位数。否则跨窗口的桶会错位，p99 会跳变。很多自建 exporter 在这里写错，面板看起来有值，实际上不可比。<a href="https://pkg.go.dev/github.com/prometheus/client_golang/prometheus">Prometheus 直方图实践可参考 Go client_golang</a></p>
<h2>goroutine profile：看栈，不看数字</h2>
<p><code>runtime/pprof.Lookup(&quot;goroutine&quot;).WriteTo</code> 可以抓当前所有 Goroutine 的栈。<code>debug=1</code> 聚合相同栈，<code>debug=2</code> 输出完整栈。线上排查泄漏，先用 <code>debug=1</code> 看聚合，找到数量最大的栈；再对可疑栈用 <code>debug=2</code> 看具体阻塞点。<code>net/http/pprof</code> 暴露的 <code>/debug/pprof/goroutine?debug=2</code> 也是同一个入口。<a href="https://pkg.go.dev/runtime/pprof">runtime/pprof 文档</a></p>
<pre><code class="language-go">func dumpGoroutines(path string) error {
    f, err := os.Create(path)
    if err != nil {
        return err
    }
    defer f.Close()

    return pprof.Lookup(&quot;goroutine&quot;).WriteTo(f, 2)
}
</code></pre>
<p>抓 goroutine profile 会带来一次短暂的运行时暂停，频率不能像计数器一样高。线上可以按需触发，或者每 10 到 30 分钟抓一次聚合栈。不要每秒抓一次 <code>debug=2</code>，那会把排查工具变成故障源。<a href="https://pkg.go.dev/net/http/pprof">net/http/pprof 文档</a></p>
<p>看栈时重点找这些状态：<code>chan receive</code>、<code>chan send</code>、<code>select</code>、<code>semacquire</code>、<code>IO wait</code>、<code>syscall</code>、<code>sleep</code>、<code>runnable</code>。<code>chan receive</code> 多，可能是消费者没启动、取消没传递、超时没设置。<code>semacquire</code> 多，可能是锁竞争或连接池耗尽。<code>IO wait</code> 多，可能是下游慢或连接没复用。<code>runnable</code> 多，说明 goroutine 在等 CPU，和 GC assist、CPU 限流、P 数量都有关系。</p>
<p>goroutine 栈要抓两次做 diff。单次抓取只能看到“现在多”，两次抓取才能看到“谁在持续涨”。把两次聚合栈按栈签名排序，比较数量变化，通常比人工翻几百行栈快得多。</p>
<h2>block 与 mutex：阻塞不是泄漏</h2>
<p>block profile 记录 Goroutine 阻塞事件，mutex profile 记录锁竞争事件。它们默认不开启，需要显式设置采样率。<code>runtime.SetBlockProfileRate(1)</code> 表示记录每次阻塞事件，<code>runtime.SetMutexProfileFraction(10)</code> 表示平均每 10 次竞争事件采样 1 次。<a href="https://pkg.go.dev/runtime#SetBlockProfileRate">runtime.SetBlockProfileRate</a> <a href="https://pkg.go.dev/runtime#SetMutexProfileFraction">runtime.SetMutexProfileFraction</a></p>
<pre><code class="language-go">func enableContentionProfiles() {
    runtime.SetBlockProfileRate(1)
    runtime.SetMutexProfileFraction(10)
}
</code></pre>
<p>这两个 profile 适合短时间开启。block profile 的采样率设成 1 会记录大量事件，生产环境开销明显。更稳的做法是默认关闭，排查时通过配置开关打开几分钟，抓完就关。mutex profile 的采样率可以低一些，先看有没有竞争热点，再决定要不要全量。</p>
<p>block profile 里的 <code>sync.(*Mutex).Lock</code>、<code>sync.(*RWMutex).RLock</code>、<code>chan receive</code>、<code>net.(*netFD).Read</code> 很常见。看到大量 <code>chan receive</code> 不一定是泄漏，也可能是 worker pool 空闲。判断标准是：阻塞栈是否随时间增长，阻塞时间是否随流量增长，阻塞是否集中在少数调用路径。</p>
<h2>execution trace：把时间轴摊开</h2>
<p><code>runtime/trace</code> 适合回答“某一秒到底发生了什么”。它能把 Goroutine 状态、GC STW、GC 并发标记、系统调用、网络轮询、调度器 P 的占用画在时间轴上。GC 暂停在 trace 里是一条很窄的 STW 区域，goroutine 卡在哪个阶段、哪个 P 被谁占住，一目了然。<a href="https://pkg.go.dev/runtime/trace">runtime/trace 文档</a></p>
<pre><code class="language-go">func runWithTrace(ctx context.Context, fn func(context.Context) error) error {
    f, err := os.Create(&quot;trace.out&quot;)
    if err != nil {
        return err
    }
    defer f.Close()

    if err := trace.Start(f); err != nil {
        return err
    }
    defer trace.Stop()

    return fn(ctx)
}
</code></pre>
<p>抓完执行：</p>
<pre><code class="language-bash">go tool trace trace.out
</code></pre>
<p>trace 文件会比较大，采样时间控制在几秒到几十秒。线上不要长期开着 trace，抓一段可疑窗口就够。看 trace 时先找 GC 的 STW 标记，再看这段时间里哪些 goroutine 从 runnable 变成 running 的等待很长。调度延迟高、GC 暂停高、系统调用多，在时间轴上经常是三个不同区域，不要混在一起看。<a href="https://go.dev/blog/tracer">Go 执行跟踪博客</a></p>
<h2>GC 暂停：STW 只是 GC 成本的一部分</h2>
<p>Go 的 GC 是并发标记清扫。STW 主要发生在标记准备和标记终止阶段，并发标记和清扫大部分时间和应用一起跑。GC 暂停时间短，不代表 GC 没有成本。写屏障、mark assist、后台标记 worker 都会吃 CPU，也会让业务 goroutine 变慢。<a href="https://go.dev/doc/gc-guide">Go GC 指南</a></p>
<p>GC 暂停变长常见原因：存活堆大、对象图复杂、根对象多、栈扫描重、大量 goroutine 同时存在、最终器堆积、大量指针对象。Goroutine 数量本身会进入根扫描成本，但影响通常小于堆对象和指针密度。一个 100 万 goroutine 的服务，栈扫描成本会很明显；一个 300MB 小对象堆，标记成本也会很明显。</p>
<p>GOGC 控制堆增长目标，默认 100，表示下一次 GC 目标约为存活堆的两倍。GOGC 调大，GC 周期变少，堆占用变高，单次标记成本可能变大。GOGC 调小，GC 更频繁，CPU 成本更高。GOMEMLIMIT 是软内存限制，适合在容器内存受限时给 GC 一个更明确的压力信号。两者一起用时，要观察 GC 周期和延迟，不要只改一个值就上线。<a href="https://pkg.go.dev/runtime/debug#SetGCPercent">runtime/debug.SetGCPercent</a> <a href="https://pkg.go.dev/runtime/debug#SetMemoryLimit">runtime/debug.SetMemoryLimit</a></p>
<pre><code class="language-go">func tuneGC() {
    debug.SetGCPercent(200)
    debug.SetMemoryLimit(2 &lt;&lt; 30) // 2 GiB 软限制
}
</code></pre>
<p>调参前先记录基线：GC 周期频率、STW p99、存活堆、CPU 使用率、heap allocs。调参后至少观察一个完整流量周期。只盯 GC 暂停，容易把问题推到 CPU 或内存上。</p>
<h2>gctrace 与 GC 调参</h2>
<p><code>GODEBUG=gctrace=1</code> 会输出每次 GC 的摘要，包括 GC 编号、时间、堆大小、STW 时间、并发标记时间等。它适合本地复现和短时间线上诊断，不适合做长期指标源。日志量大，格式也不是稳定协议。<a href="https://pkg.go.dev/runtime#hdr-Environment_Variables">runtime GODEBUG 文档</a></p>
<pre><code class="language-bash">GODEBUG=gctrace=1 go run .
</code></pre>
<p>gctrace 里要分清几个时间：STW 时间、并发标记时间、清扫时间。STW 时间才是 <code>/gc/pauses:seconds</code> 对应的部分。并发标记时间长，说明 GC 总成本高，但业务不一定被 STW 按住。把并发标记时间当成暂停时间，会误判。</p>
<p>GC 调参常见误区：把 GOGC 调得很小来“减少暂停”。GC 更频繁，STW 次数增加，总暂停时间可能反而上升。把 GOGC 调得很大来“减少 GC”，堆会涨，单次标记时间变长，容器 OOM 风险上升。GOMEMLIMIT 不是硬限制，它给 GC 一个目标，不能替代内存配额和对象数量控制。</p>
<h2>一个常见误判：Goroutine 涨了，GC 暂停也涨了</h2>
<p>Goroutine 涨和 GC 暂停涨同时出现，先做三件事：看 Goroutine 增长是否可回落，看 GC 暂停是次数变多还是单次变长，看堆存活对象是否上涨。三件事的答案不同，处理方向完全不同。</p>
<p>Goroutine 涨、堆不涨、GC 暂停单次变长：更像栈扫描和调度压力。大量 goroutine 同时存在，GC 扫描栈和调度器切换成本都会上升。处理方向是限制并发、补取消、减少无界 goroutine。</p>
<p>Goroutine 涨、堆涨、GC 周期变密：更像对象分配和泄漏。大量 goroutine 持有请求上下文、缓冲区、响应体，堆存活对象上涨，GC 目标被推高。处理方向是查分配热点和持有链。</p>
<p>Goroutine 不涨、GC 暂停涨：更像堆对象图复杂、指针多、最终器堆积、大对象分配。处理方向是 heap profile 和分配采样，不是 goroutine 栈。</p>
<h2>泄漏排查：栈、diff、生命周期</h2>
<p>Goroutine 泄漏的典型栈：<code>chan receive</code> 卡在无缓冲通道、<code>select</code> 没有 default 也没有超时、<code>http.Client.Do</code> 没有取消、<code>time.After</code> 在循环里堆积、<code>context.WithCancel</code> 没有调用 cancel、worker 池无界创建。排查时先抓两次聚合栈，按栈签名 diff，再看创建点。</p>
<p>HTTP 请求是最常见的泄漏源。响应体没有关闭，连接不会复用，读循环 goroutine 会挂着。正确写法是无论状态码如何都关闭 body，并读掉剩余内容再关闭，让连接可以复用。<a href="https://pkg.go.dev/net/http">net/http 文档</a></p>
<pre><code class="language-go">func fetch(ctx context.Context, url string) error {
    req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
    if err != nil {
        return err
    }

    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return err
    }
    defer resp.Body.Close()

    _, err = io.Copy(io.Discard, resp.Body)
    return err
}
</code></pre>
<p>worker 池要有界，任务要有超时，结果通道要能被消费。下面这种等待结果的方式，超时后要确保发送方不会永久阻塞。如果结果通道是无缓冲的，接收方超时退出，发送方会卡在 <code>chan send</code>。生产代码里常用带缓冲通道、<code>select</code> 加 <code>ctx.Done()</code>，或者让发送方也监听取消。</p>
<pre><code class="language-go">type Result struct{}

func waitResult(ctx context.Context, ch &lt;-chan Result) (Result, error) {
    ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
    defer cancel()

    select {
    case r := &lt;-ch:
        return r, nil
    case &lt;-ctx.Done():
        return Result{}, ctx.Err()
    }
}
</code></pre>
<p><code>runtime.NumGoroutine</code> 可以做一个轻量计数器，适合发现突增。它不区分阻塞状态，也不告诉你栈。把它和 pprof 抓栈配合，成本低，定位快。<a href="https://pkg.go.dev/runtime#NumGoroutine">runtime.NumGoroutine 文档</a></p>
<pre><code class="language-go">func logGoroutines(ctx context.Context) {
    t := time.NewTicker(10 * time.Second)
    defer t.Stop()

    for {
        select {
        case &lt;-ctx.Done():
            return
        case &lt;-t.C:
            log.Printf(&quot;goroutines=%d&quot;, runtime.NumGoroutine())
        }
    }
}
</code></pre>
<h2>告警面板：少而有用</h2>
<p>Goroutine 面板放四类图：当前数量、10 分钟增长斜率、按栈聚合的 top 5、调度延迟 p99。当前数量做突增告警，增长斜率做泄漏告警，栈聚合做定位，调度延迟做拥堵判断。不要给 Goroutine 数量设一个固定阈值，不同服务差异太大。</p>
<p>GC 面板放五类图：STW p99/p999、GC 周期速率、存活堆、GC 目标堆、CPU 使用率。STW 做延迟告警，周期速率做 GC 压力告警，存活堆做内存趋势，CPU 使用率做成本判断。GC 周期速率突然翻倍，通常比单次暂停变长更早暴露问题。</p>
<p>告警规则用“持续 N 分钟”比瞬时阈值稳。GC 暂停是尖刺型指标，瞬时阈值会误报。Goroutine 数量受流量影响，固定阈值会误报。用同比、环比、增长斜率、分位数组合，减少噪音。</p>
<h2>生产落地顺序</h2>
<p>先接 <code>runtime/metrics</code>，拿到 Goroutine 数量、调度延迟、GC 暂停、存活堆、GC 周期。再接 <code>net/http/pprof</code>，但只在内网或鉴权后暴露。然后按需开启 block、mutex profile。最后用 <code>runtime/trace</code> 做疑难窗口分析。这个顺序成本低，覆盖广，排查路径清楚。</p>
<p>代码里补三件事：所有阻塞调用带 context，所有 HTTP body 关闭并读尽，所有无界 goroutine 创建改成有界 worker 池。监控只能告诉你哪里不对，取消和生命周期管理才能让 Goroutine 数量稳定。GC 调参放在最后，先看分配和存活对象，再决定 GOGC 和 GOMEMLIMIT。</p>
<p>Goroutine 与 GC 暂停不是两个孤立的仪表盘。Goroutine 数量解释调度压力，栈解释阻塞位置，调度延迟解释排队，GC 暂停解释 STW 抖动，堆指标解释 GC 压力。把它们放在一条排查链上，线上问题会少很多猜测。</p>