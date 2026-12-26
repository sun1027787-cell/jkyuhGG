<h1>线程池监控：队列积压与拒绝统计</h1>
<p>线程池出问题，表面看常常是接口慢。翻监控，active 线程数不高，CPU 也正常，队列却在一路涨；再过一会儿，拒绝数开始跳。只盯线程数会漏掉前半段，只盯拒绝数又太晚。队列积压和拒绝统计要分开看，也要连起来看。</p>
<p>ThreadPoolExecutor 的 <code>execute</code> 顺序很固定：核心线程没满先建线程，核心线程满了进队列，队列满了再扩到最大线程数，最大线程数也满了才交给 <code>RejectedExecutionHandler</code>。队列满不一定会立刻拒绝，只有线程数也顶到 <code>maximumPoolSize</code>，或者线程池已经关闭，任务才会走拒绝逻辑。<a href="https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html">ThreadPoolExecutor 官方文档</a></p>
<h2>先分清指标语义</h2>
<p>线程池监控最容易犯的错，是把“线程数”“队列长度”“拒绝数”混成一个健康值。它们描述的阶段不同。线程数反映执行侧，队列长度反映等待侧，拒绝数反映入口侧已经兜不住。一个线程池可能线程数很健康，队列已经堆了几千个任务；也可能队列很短，但拒绝率很高，因为线程数早就到顶。</p>
<p>队列指标至少要有 <code>queue.size</code>、<code>queue.remaining</code>、<code>queue.capacity</code>、<code>queue.utilization</code>。<code>size</code> 是当前排队任务数，<code>remaining</code> 是还能塞多少，<code>capacity</code> 是队列总容量。利用率用 <code>size / capacity</code>，比单独看 <code>size</code> 更有意义。容量 10 的队列剩下 2 个，和容量 10000 的队列剩下 2 个，危险程度完全不是一回事。</p>
<p>拒绝指标至少要有 <code>rejected.total</code>、<code>rejected.rate</code>、<code>rejected.ratio</code>、<code>rejected.reason</code>。<code>total</code> 是累计拒绝数，<code>rate</code> 是单位时间拒绝数，<code>ratio</code> 是拒绝数除以提交数。拒绝原因至少拆“饱和”和“线程池关闭”。业务线多的时候可以加低基数 tag，例如 <code>pool=order</code>、<code>reason=saturated</code>。任务 ID、用户 ID、异常堆栈不要做 tag，Prometheus 基数会被打爆。</p>
<p>线程池还应该补 <code>active</code>、<code>pool.size</code>、<code>pool.max</code>、<code>completed</code>、<code>submitted</code>。<code>getTaskCount()</code> 和 <code>getCompletedTaskCount()</code> 在 JDK 文档里是近似统计，不适合拿来做精确对账，做趋势参考可以。<a href="https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html">ThreadPoolExecutor 官方文档</a></p>
<p>Micrometer 对 <code>ExecutorService</code> 已经有一组现成指标，包括 active、completed、queued、queue.remaining、pool.size 等。Spring Boot Actuator 也能把 <code>TaskExecutor</code> 指标暴露到 <code>/actuator/metrics</code> 和 Prometheus。自己再补队列容量、等待时间、拒绝原因，通常就够用了。<a href="https://docs.micrometer.io/micrometer/reference/">Micrometer 文档</a> <a href="https://docs.spring.io/spring-boot/reference/actuator/metrics.html">Spring Boot 指标文档</a></p>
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
<br><a href="https://3n6.3oynmd.cn/" target="_blank">https://3n6.3oynmd.cn/</a><br>
<h2>队列积压不能只看 size</h2>
<p>队列长度是瞬时值，抓一次看不出问题。一个队列从 0 涨到 800，再回落到 10，可能是正常突发；一直挂在 800，说明消费速度跟不上。看队列积压至少要同时看趋势、利用率、剩余容量、等待时间。容量 2000 的队列常驻 800，利用率 40%，未必告警；容量 1000 的队列常驻 900，利用率 90%，已经该处理。</p>
<p><code>remainingCapacity()</code> 是 <code>BlockingQueue</code> 的接口方法，返回队列还能接受多少个元素。对有界队列，它能直接反映剩余空间；对 <code>LinkedBlockingQueue</code> 默认构造这种无界队列，remaining 会非常大，<code>size / capacity</code> 看起来永远很低，但内存和延迟风险是真实存在的。无界队列的监控重点应该放在队列长度趋势、任务等待时间、提交速率和消费速率，不要被利用率骗了。<a href="https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/BlockingQueue.html">BlockingQueue 官方文档</a></p>
<p><code>SynchronousQueue</code> 更特殊。它不保存任务，<code>size()</code> 基本是 0，<code>remainingCapacity()</code> 也是 0。拿 <code>queue.size</code> 判断积压没有意义，应该看 <code>active / max</code>、拒绝速率、任务等待时间。队列容量为 0 时，利用率查询要加保护，否则 PromQL 会除零。</p>
<p>队列等待时间比队列长度更接近业务体感。任务从 <code>execute</code> 到真正开始执行之间的时间，才是调用方多等的那段。做法很简单，提交前记一个 <code>System.nanoTime()</code>，任务包装一层，在 <code>run()</code> 开头记录耗时。这个值做成 Timer，输出 P95、P99。队列长度是“现在有多少个”，等待时间是“这些任务等了多久”，两个指标一起看，排障会快很多。</p>
<p>等待时间的平均值意义不大。线程池偶尔卡一下，平均值可能没变化，P99 已经飙到几秒。用直方图或百分位统计，告警看 P99，面板看 P95/P99 趋势。Prometheus 的 <code>histogram_quantile</code> 可以直接算分位数，窗口不要小于抓取间隔。<a href="https://prometheus.io/docs/prometheus/latest/querying/functions/">Prometheus 函数文档</a></p>
<h2>拒绝统计要落在 handler 上</h2>
<p>拒绝统计最准确的埋点位置是 <code>RejectedExecutionHandler</code>。任务没进线程池，<code>execute</code> 后面的包装逻辑不会执行，只有 handler 一定看得到。计数放在 handler 里，先记原因，再调用真正的拒绝策略。这样不会改变原有语义，也能把拒绝原因拆开。</p>
<p>JDK 自带四种策略：<code>AbortPolicy</code> 抛 <code>RejectedExecutionException</code>，<code>CallerRunsPolicy</code> 让提交线程自己跑，<code>DiscardPolicy</code> 静默丢弃，<code>DiscardOldestPolicy</code> 丢掉队列里最老的任务再重试。<code>CallerRunsPolicy</code> 不抛异常，拒绝数可能是 0，但提交线程会被拖慢；<code>DiscardPolicy</code> 也不抛异常，任务直接没了。拒绝数为 0 不代表线程池健康，可能只是策略把问题吞了。<a href="https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/RejectedExecutionHandler.html">RejectedExecutionHandler 官方文档</a></p>
<p>拒绝原因要先判断 <code>executor.isShutdown()</code>。线程池关闭后提交任务，同样会进 handler，这类拒绝和容量饱和不是一回事。没关闭的情况下，基本可以归到饱和。队列满和线程数到顶之间可能有竞争窗口，原因标签不用追求绝对精确，固定成 <code>saturated</code>、<code>shutdown</code> 两类就够排查。标签越多，查询越麻烦，基数也越难控。</p>
<p>拒绝日志要采样。线上瞬间打满线程池，一秒几千次拒绝，如果每次都打 warn，日志会把磁盘和采集链路一起拖垮。可以每秒最多打一条，带上线程池名、队列长度、active、max、拒绝原因。完整拒绝数交给 Counter，日志只负责留现场。</p>
<p>拒绝告警不要用“累计拒绝数 &gt; 0”。Counter 一旦涨上去就不会回落，告警会一直挂着。用 <code>increase(threadpool_rejected_total[5m]) &gt; 0</code> 或 <code>rate(...[5m])</code>，再配 <code>for: 1m</code>，既能抓到突发，也能避开单次抓取抖动。Prometheus 的 Counter 只增不减，查询时用 rate/increase 是基本操作。<a href="https://prometheus.io/docs/practices/instrumentation/">Prometheus 指标实践</a></p>
<h2>Java 示例：把队列、等待时间、拒绝原因一起采</h2>
<p>下面这个 <code>MonitoredThreadPoolExecutor</code> 继承 <code>ThreadPoolExecutor</code>，构造时注册 Micrometer 指标。<code>submitted</code> 统计提交量，<code>rejected</code> 按原因拆成两个 Counter，<code>queueWait</code> 记录任务排队等待时间。拒绝 handler 先计数，再委托给原来的策略，原有行为不变。</p>
<pre><code class="language-java">import io.micrometer.core.instrument.Counter;
import io.micrometer.core.instrument.Gauge;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.Timer;

import java.util.concurrent.BlockingQueue;
import java.util.concurrent.RejectedExecutionHandler;
import java.util.concurrent.ThreadFactory;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicLong;

public class MonitoredThreadPoolExecutor extends ThreadPoolExecutor {

    private final Counter submitted;
    private final Counter rejectedSaturated;
    private final Counter rejectedShutdown;
    private final Timer queueWait;
    private final AtomicLong lastRejectedAt = new AtomicLong();

    public MonitoredThreadPoolExecutor(
            int corePoolSize,
            int maximumPoolSize,
            long keepAliveTime,
            TimeUnit unit,
            BlockingQueue&lt;Runnable&gt; workQueue,
            ThreadFactory threadFactory,
            MeterRegistry registry,
            String poolName,
            RejectedExecutionHandler delegate) {

        super(corePoolSize, maximumPoolSize, keepAliveTime, unit,
                workQueue, threadFactory, new AbortPolicy());

        this.submitted = Counter.builder(&quot;threadpool.submitted&quot;)
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        this.rejectedSaturated = Counter.builder(&quot;threadpool.rejected&quot;)
                .tag(&quot;pool&quot;, poolName)
                .tag(&quot;reason&quot;, &quot;saturated&quot;)
                .register(registry);

        this.rejectedShutdown = Counter.builder(&quot;threadpool.rejected&quot;)
                .tag(&quot;pool&quot;, poolName)
                .tag(&quot;reason&quot;, &quot;shutdown&quot;)
                .register(registry);

        this.queueWait = Timer.builder(&quot;threadpool.queue.wait&quot;)
                .tag(&quot;pool&quot;, poolName)
                .publishPercentileHistogram()
                .register(registry);

        Gauge.builder(&quot;threadpool.queue.size&quot;, workQueue, q -&gt; q.size())
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        Gauge.builder(&quot;threadpool.queue.remaining&quot;, workQueue, q -&gt; q.remainingCapacity())
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        Gauge.builder(&quot;threadpool.queue.capacity&quot;, workQueue,
                        q -&gt; q.size() + q.remainingCapacity())
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        Gauge.builder(&quot;threadpool.active&quot;, this, e -&gt; e.getActiveCount())
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        Gauge.builder(&quot;threadpool.pool.size&quot;, this, e -&gt; e.getPoolSize())
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        Gauge.builder(&quot;threadpool.pool.max&quot;, this, e -&gt; e.getMaximumPoolSize())
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        Gauge.builder(&quot;threadpool.last.rejected.timestamp&quot;, lastRejectedAt, v -&gt; v.get())
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        setRejectedExecutionHandler((r, e) -&gt; {
            if (e.isShutdown()) {
                rejectedShutdown.increment();
            } else {
                rejectedSaturated.increment();
            }
            lastRejectedAt.set(System.currentTimeMillis());
            delegate.rejectedExecution(r, e);
        });
    }

    @Override
    public void execute(Runnable command) {
        if (command == null) {
            throw new NullPointerException(&quot;command&quot;);
        }
        submitted.increment();
        long enqueuedAt = System.nanoTime();
        Runnable wrapped = () -&gt; {
            queueWait.record(System.nanoTime() - enqueuedAt, TimeUnit.NANOSECONDS);
            command.run();
        };
        super.execute(wrapped);
    }
}
</code></pre>
<p>Spring 配置里直接 new 这个执行器，给线程起可读名字，队列用有界 <code>ArrayBlockingQueue</code>。队列容量不要拍脑袋，按接口峰值 QPS、单任务耗时、可接受排队时间倒推。队列太大，拒绝来得晚，延迟先炸；队列太小，拒绝来得早，调用方要处理异常。</p>
<pre><code class="language-java">import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.ThreadFactory;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

@Configuration
public class ExecutorConfig {

    @Bean(destroyMethod = &quot;shutdown&quot;)
    public ThreadPoolExecutor orderExecutor(MeterRegistry registry) {
        AtomicInteger seq = new AtomicInteger();
        ThreadFactory factory = r -&gt; {
            Thread t = new Thread(r, &quot;order-pool-&quot; + seq.incrementAndGet());
            t.setDaemon(false);
            return t;
        };

        return new MonitoredThreadPoolExecutor(
                8,
                32,
                60,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue&lt;&gt;(2000),
                factory,
                registry,
                &quot;order&quot;,
                new ThreadPoolExecutor.AbortPolicy()
        );
    }
}
</code></pre>
<p>如果项目用 <code>ThreadPoolTaskExecutor</code>，可以继续用 Spring 自动配置的执行器指标。需要额外补队列容量、等待时间、拒绝原因时，拿到底层 <code>ThreadPoolExecutor</code>，再注册 Gauge 和自定义 handler。<code>ThreadPoolTaskExecutor.getThreadPoolExecutor()</code> 能拿到原生执行器，别重新造一套线程池。</p>
<pre><code class="language-java">ThreadPoolTaskExecutor taskExecutor = new ThreadPoolTaskExecutor();
taskExecutor.setCorePoolSize(8);
taskExecutor.setMaxPoolSize(32);
taskExecutor.setQueueCapacity(2000);
taskExecutor.setThreadNamePrefix(&quot;order-&quot;);
taskExecutor.initialize();

ThreadPoolExecutor executor = taskExecutor.getThreadPoolExecutor();
</code></pre>
<h2>PromQL 与告警</h2>
<p>Micrometer 的命名在 Prometheus 里会变成下划线，Counter 会带 <code>_total</code>，Timer 会出 <code>_seconds_bucket</code>。下面查询按 <code>pool=&quot;order&quot;</code> 举例。队列利用率对 <code>SynchronousQueue</code> 没有意义，查询时用 <code>clamp_min</code> 防止容量为 0 导致除零。</p>
<pre><code class="language-promql"># 队列利用率
threadpool_queue_size{pool=&quot;order&quot;}
/
clamp_min(threadpool_queue_capacity{pool=&quot;order&quot;}, 1)

# 队列剩余容量
threadpool_queue_remaining{pool=&quot;order&quot;}

# 拒绝速率，按原因拆分
sum by (reason) (
  rate(threadpool_rejected_total{pool=&quot;order&quot;}[5m])
)

# 拒绝率：拒绝数 / 提交数
sum(rate(threadpool_rejected_total{pool=&quot;order&quot;}[5m]))
/
clamp_min(sum(rate(threadpool_submitted_total{pool=&quot;order&quot;}[5m])), 1)

# 队列等待 P99
histogram_quantile(
  0.99,
  sum by (le) (
    rate(threadpool_queue_wait_seconds_bucket{pool=&quot;order&quot;}[5m])
  )
)

# 活跃线程占比
threadpool_active{pool=&quot;order&quot;}
/
clamp_min(threadpool_pool_max{pool=&quot;order&quot;}, 1)
</code></pre>
<p>告警规则不要只配一条“队列大于多少”。队列利用率高、剩余容量低、等待 P99 高、拒绝速率大于 0，四个信号组合起来更稳。队列利用率 80% 持续 5 分钟，warning；拒绝速率大于 0 持续 1 分钟，critical；等待 P99 超过业务 SLA，warning。<code>for</code> 用来过滤瞬时毛刺，窗口太短会频繁抖，窗口太长会报警太晚。</p>
<pre><code class="language-yaml">groups:
  - name: threadpool
    rules:
      - alert: ThreadPoolQueueHigh
        expr: &gt;
          threadpool_queue_size{pool=&quot;order&quot;}
          /
          clamp_min(threadpool_queue_capacity{pool=&quot;order&quot;}, 1)
          &gt; 0.8
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: &quot;订单线程池队列利用率超过 80%&quot;
          description: &quot;pool={{ $labels.pool }}，检查消费速度和下游耗时&quot;

      - alert: ThreadPoolRejecting
        expr: &gt;
          sum by (pool) (
            increase(threadpool_rejected_total[5m])
          ) &gt; 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: &quot;线程池 {{ $labels.pool }} 出现拒绝&quot;
          description: &quot;查看拒绝原因、队列长度、active/max 和下游延迟&quot;

      - alert: ThreadPoolQueueWaitHigh
        expr: &gt;
          histogram_quantile(
            0.99,
            sum by (le, pool) (
              rate(threadpool_queue_wait_seconds_bucket[5m])
            )
          ) &gt; 2
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: &quot;线程池 {{ $labels.pool }} 排队 P99 超过 2 秒&quot;
</code></pre>
<p>Grafana 面板按“入口—排队—执行—拒绝”排。入口看提交速率，排队看队列长度、利用率、剩余容量、等待 P95/P99，执行看 active、pool.size、pool.max、任务耗时，拒绝看拒绝速率、拒绝率、拒绝原因分布、最近拒绝时间。面板顺序跟排障顺序一致，值班的人不用在几个 dashboard 之间跳。<a href="https://grafana.com/docs/grafana/latest/alerting/">Grafana 告警文档</a></p>
<h2>排障路径</h2>
<p>队列涨、拒绝也涨，先看下游耗时和线程池最大线程数。下游变慢，线程被占住，队列很快堆满，拒绝跟着来。线程池 max 太小，CPU 还有余量也接不住。看 <code>active / max</code> 和任务执行时间，能区分“线程不够”和“线程被慢调用占住”。</p>
<p>队列涨、拒绝不涨，看队列是不是无界，或者拒绝策略是不是 <code>CallerRunsPolicy</code>、<code>DiscardPolicy</code>。无界队列会把拒绝推迟到内存或延迟爆掉；CallerRuns 会把压力转给提交线程，表现为接口耗时上涨；Discard 会静默丢任务，业务日志里可能只有“没执行”，监控上拒绝数还是 0。拒绝统计一定要包装 handler，不要只看异常。</p>
<p>队列不涨、拒绝涨，常见于 <code>SynchronousQueue</code>、队列容量很小、线程池已关闭。<code>SynchronousQueue</code> 没有缓冲，任务直接交给线程，线程不够就拒绝。队列容量 10 的池子，突发流量一来就满。线程池关闭期间的拒绝要单独看，发布、优雅下线阶段出现 shutdown 拒绝，和容量饱和不是同一个问题。</p>
<p>active 很低、队列很高，这种情况不常见。先查 worker 是否卡在某个阻塞点、线程工厂是否创建失败、队列消费者是否被暂停。<code>getActiveCount()</code> 是近似值，抓取瞬间可能有偏差，连续几个点都低才有判断价值。不要拿一个瞬时点下结论。</p>
<h2>几个容易踩的坑</h2>
<p><code>queue.size()</code> 不是免费指标。大多数 <code>BlockingQueue</code> 实现取 size 很轻，但自定义队列或特殊队列要确认复杂度。Prometheus 抓取频率通常 15 秒一次，Gauge 每次都调 <code>size()</code>，一般能接受。别在请求链路里高频打日志打印队列长度，那才是真的拖性能。</p>
<p>队列容量用 <code>size + remainingCapacity</code> 推出来，适合大多数有界队列。<code>SynchronousQueue</code> 会得到 0，<code>LinkedBlockingQueue</code> 默认构造会得到 <code>Integer.MAX_VALUE</code>。面板上要给容量为 0 的池子单独处理，或者直接不展示利用率。容量特别大的无界队列，利用率没有意义，改看队列长度和等待时间。</p>
<p>拒绝 Counter 的 tag 不要放异常信息。<code>RejectedExecutionException</code> 的 message 可能带任务信息，放 tag 会让时间序列爆炸。固定 <code>reason=saturated/shutdown</code> 足够。需要定位具体任务，用采样日志，不要用指标标签。</p>
<p><code>submitted</code> 计数放在 <code>execute</code> 入口，<code>rejected</code> 计数放在 handler。<code>submit()</code> 最终也会走 <code>execute</code>，不会漏。<code>invokeAll()</code>、<code>invokeAny()</code> 内部也走 execute，统计口径基本一致。任务被 <code>DiscardPolicy</code> 丢掉时，submitted 会增加，rejected 也会增加，因为 handler 被调用了；任务被 <code>CallerRunsPolicy</code> 接走时，submitted 增加，rejected 不增加，这符合“没有拒绝，只是调用方自己跑”的语义。</p>
<h2>上线顺序</h2>
<p>先埋指标，再上告警。指标跑一周，拿到正常基线，再定阈值。队列利用率 80% 对某些池子可能天天出现，对另一些池子可能从没到过 20%。等待 P99 的阈值从业务 SLA 倒推，不要照抄 2 秒。拒绝告警先配 <code>increase &gt; 0</code>，观察一段时间再决定要不要加 <code>for</code> 和分级。</p>
<p>告警里带 runbook。看到 <code>ThreadPoolRejecting</code>，值班的人要知道先查哪个面板、看哪几个指标、能不能扩容、要不要降级、拒绝策略是什么。只写“线程池拒绝”没有用，半夜没人知道从哪下手。</p>
<p>最后提醒一句，线程池监控的目标不是让面板好看，是提前发现“队列在堆”和“入口在拒”。队列利用率、剩余容量、等待 P99、拒绝速率、拒绝原因，这几个指标放在一起，基本能覆盖大部分线上线程池问题。指标少而准，比堆一堆没人看的曲线更有价值。</p>