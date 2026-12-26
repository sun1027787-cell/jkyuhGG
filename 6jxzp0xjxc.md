<h1>JVM 监控指标：堆、GC 与线程数，别把看板当答案</h1>
<p>JVM 监控最容易走偏的地方，是把几个数字做成红绿看板，然后等告警响。堆使用率 80% 就慌，GC 次数多就重启，线程数涨了就加机器。这些动作看起来快，排障时经常把线索弄丢。堆、GC、线程数三个指标要放在一条时间线上看，才知道是流量问题、对象生命周期问题，还是线程池和锁的问题。</p>
<p>这篇文章不打算堆术语。围绕线上最常见的三个问题写：堆到底够不够，GC 有没有拖慢请求，线程数为什么涨。每个指标都给出可落地的采集方式、代码示例、PromQL 写法和排障顺序。看板可以花哨，判断要靠证据。</p>
<h2>堆：先分清 used、committed、max</h2>
<p><code>MemoryUsage</code> 里最常被误读的是 <code>used</code>。<code>used</code> 是当前已分配对象占用的字节数，<code>committed</code> 是 JVM 已经向操作系统申请、当前可用的内存量，<code>max</code> 是堆可扩展的上限。<code>used</code> 高不代表马上 OOM，<code>committed</code> 高也不代表对象都活着，<code>max</code> 为 <code>-1</code> 时表示没有明确上限。把这几个值混在一起看，告警就会失真。Oracle 对这几个字段的定义写得很清楚：<a href="https://docs.oracle.com/javase/8/docs/api/java/lang/management/MemoryUsage.html">来源：Oracle MemoryUsage API</a>。</p>
<p>堆监控第一组指标应该是 <code>used</code>、<code>committed</code>、<code>max</code> 三条线，而不是一条使用率。使用率用 <code>used / max</code> 算，遇到 <code>max</code> 为 <code>-1</code> 会得到负数或者 NaN。容器里还要注意 JVM 是否识别了 cgroup 限制。JDK 8u191 之后 <code>UseContainerSupport</code> 默认开启，堆上限会参考容器内存；老版本 JDK 可能按宿主机内存算，看板上的 <code>max</code> 和容器 limit 对不上。容器场景把 JVM 堆上限、容器 limit、进程 RSS 放一起看，比单看堆使用率靠谱。<a href="https://docs.oracle.com/en/java/javase/17/gctuning/">来源：Oracle JDK 17 GC Tuning Guide</a>。</p>
<p><code>used</code> 要分采样时机。GC 前的 <code>used</code> 包含大量可回收对象，GC 后的 <code>used</code> 才更接近存活集。很多看板只抓 1 分钟瞬时值，GC 刚好发生在采样点前后，曲线会像心电图。更实用的做法是同时记录 <code>jvm_memory_used_bytes</code> 的瞬时值和 GC 后值，至少保留 <code>area=&quot;heap&quot;</code> 与具体内存池 <code>id</code> 标签。Eden、Survivor、Old 分开看，才能判断是分配太快，还是对象晋升太猛。</p>
<p>堆指标不只 Heap。Metaspace、CodeCache、DirectBuffer、线程栈、JVM 自身结构都吃原生内存。堆很稳，进程 RSS 一直涨，最后被 OOM Killer 干掉，这种情况不罕见。Metaspace 看 <code>jvm_memory_used_bytes{area=&quot;nonheap&quot;,id=&quot;Metaspace&quot;}</code>，DirectBuffer 看 <code>jvm_buffer_memory_used_bytes</code>，线程栈用线程数乘 <code>-Xss</code> 粗估。原生内存排查还可以用 <code>jcmd VM.native_memory</code>，需要启动时加 <code>-XX:NativeMemoryTracking=summary</code>。这些指标不替代堆指标，但能解释“堆没满，进程为什么死了”。<a href="https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jcmd.html">来源：Oracle jcmd 文档</a>。</p>
<p>分配速率比堆使用率更早暴露问题。<code>jvm_gc_memory_allocated_bytes_total</code> 是累计分配字节数，做 <code>rate()</code> 得到每秒分配量。分配速率突然翻倍，常见原因是请求量上涨、批量任务启动、日志对象暴增、序列化放大。晋升速率看 <code>jvm_gc_memory_promoted_bytes_total</code>，它表示每次 GC 后从年轻代晋升到老年代的字节数。晋升速率持续走高，老年代增长快，Full GC 频率会跟着上来。只看老年代使用率，往往等对象已经堆满才看到。<a href="https://docs.micrometer.io/micrometer/reference/reference/jvm.html">来源：Micrometer JVM 指标文档</a>。</p>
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
<br><a href="https://32u.3oynmd.cn/" target="_blank">https://32u.3oynmd.cn/</a>
<br><a href="https://25r.3oynmd.cn/" target="_blank">https://25r.3oynmd.cn/</a>
<br><a href="https://24z.3oynmd.cn/" target="_blank">https://24z.3oynmd.cn/</a>
<br><a href="https://2ud.3oynmd.cn/" target="_blank">https://2ud.3oynmd.cn/</a>
<br><a href="https://p7.9zoytm.cn/" target="_blank">https://p7.9zoytm.cn/</a>
<br><a href="https://3wq.3oynmd.cn/" target="_blank">https://3wq.3oynmd.cn/</a>
<br><a href="https://43k.3oynmd.cn/" target="_blank">https://43k.3oynmd.cn/</a>
<br><a href="https://2dg.3oynmd.cn/" target="_blank">https://2dg.3oynmd.cn/</a>
<br><a href="https://jrwb.9zoytm.cn/" target="_blank">https://jrwb.9zoytm.cn/</a>
<br><a href="https://2b5.9zoytm.cn/" target="_blank">https://2b5.9zoytm.cn/</a>
<br><a href="https://2sz.9zoytm.cn/" target="_blank">https://2sz.9zoytm.cn/</a>
<br><a href="https://42z.9zoytm.cn/" target="_blank">https://42z.9zoytm.cn/</a>
<br><a href="https://m5.9zoytm.cn/" target="_blank">https://m5.9zoytm.cn/</a>
<br><a href="https://45r.9zoytm.cn/" target="_blank">https://45r.9zoytm.cn/</a>
<br><a href="https://36k.9zoytm.cn/" target="_blank">https://36k.9zoytm.cn/</a>
<br><a href="https://zx4.9zoytm.cn/" target="_blank">https://zx4.9zoytm.cn/</a>
<br><a href="https://581.9zoytm.cn/" target="_blank">https://581.9zoytm.cn/</a>
<br><a href="https://39x.4xieoy.cn/" target="_blank">https://39x.4xieoy.cn/</a>
<br><a href="https://2br.9oyxpb.cn/" target="_blank">https://2br.9oyxpb.cn/</a><br>
<p>命令行排查堆，<code>jstat</code> 和 <code>jcmd</code> 够用。<code>jstat -gcutil</code> 看各代使用率和 GC 次数，<code>jstat -gccapacity</code> 看容量，<code>jcmd GC.heap_info</code> 看当前堆布局。下面命令里的 <code>12345</code> 换成目标 JVM 进程号。</p>
<pre><code class="language-bash">jstat -gcutil 12345 1000 10
jstat -gccapacity 12345
jcmd 12345 GC.heap_info
jcmd 12345 GC.class_histogram
</code></pre>
<p><code>jstat</code> 的 <code>O</code> 列是老年代使用率，<code>FGC</code> 是 Full GC 次数，<code>FGCT</code> 是 Full GC 总耗时。<code>jcmd GC.class_histogram</code> 会触发一次安全点，线上慎用，先确认能接受短暂停顿。<code>jstat</code> 本身开销低，适合短时间连续采样。Oracle 对 <code>jstat</code> 的输出格式和参数有完整说明：<a href="https://docs.oracle.com/javase/8/docs/technotes/tools/unix/jstat.html">来源：Oracle jstat 文档</a>。</p>
<p>用 Java 代码采集堆和 GC 指标，JMX 是最直接的入口。下面示例读取堆使用量、各 GC 收集器次数与耗时、线程数。生产环境不要每次请求都调，放到定时任务里，采样周期 10 到 30 秒。</p>
<pre><code class="language-java">import java.lang.management.*;
import java.util.List;

public class JvmSnapshot {
    public static void main(String[] args) {
        MemoryMXBean memory = ManagementFactory.getMemoryMXBean();
        MemoryUsage heap = memory.getHeapMemoryUsage();
        MemoryUsage nonHeap = memory.getNonHeapMemoryUsage();

        System.out.printf(&quot;heap used=%d committed=%d max=%d%n&quot;,
                heap.getUsed(), heap.getCommitted(), heap.getMax());
        System.out.printf(&quot;nonheap used=%d committed=%d max=%d%n&quot;,
                nonHeap.getUsed(), nonHeap.getCommitted(), nonHeap.getMax());

        List&lt;GarbageCollectorMXBean&gt; gcBeans =
                ManagementFactory.getGarbageCollectorMXBeans();
        for (GarbageCollectorMXBean gc : gcBeans) {
            System.out.printf(&quot;gc=%s count=%d timeMs=%d%n&quot;,
                    gc.getName(), gc.getCollectionCount(), gc.getCollectionTime());
        }

        ThreadMXBean threads = ManagementFactory.getThreadMXBean();
        System.out.printf(&quot;threads live=%d daemon=%d peak=%d%n&quot;,
                threads.getThreadCount(),
                threads.getDaemonThreadCount(),
                threads.getPeakThreadCount());
    }
}
</code></pre>
<p>这段代码只解决“能采到”。要做告警，还得把指标打上标签：实例、环境、内存池、GC 收集器。Micrometer 已经封装了 JVM 绑定器，Spring Boot Actuator 默认也会暴露一部分。下面代码把堆、GC、线程指标绑到 Prometheus Registry。</p>
<pre><code class="language-java">import io.micrometer.core.instrument.binder.jvm.*;
import io.micrometer.prometheusmetrics.PrometheusConfig;
import io.micrometer.prometheusmetrics.PrometheusMeterRegistry;

public class MetricsConfig {
    public static PrometheusMeterRegistry registry() {
        PrometheusMeterRegistry registry =
                new PrometheusMeterRegistry(PrometheusConfig.DEFAULT);
        new JvmMemoryMetrics().bindTo(registry);
        new JvmGcMetrics().bindTo(registry);
        new JvmThreadMetrics().bindTo(registry);
        return registry;
    }
}
</code></pre>
<p>Micrometer 的指标命名和标签在不同版本、不同 registry 下会有差异。Prometheus 侧常见的是 <code>jvm_memory_used_bytes</code>、<code>jvm_gc_pause_seconds_count</code>、<code>jvm_threads_live_threads</code>。写 PromQL 前先看 <code>/actuator/prometheus</code> 或 <code>/metrics</code> 实际输出，别凭记忆写。Micrometer 官方对 JVM 指标有说明：<a href="https://docs.micrometer.io/micrometer/reference/reference/jvm.html">来源：Micrometer JVM Metrics</a>。</p>
<h2>GC：暂停、频率、吞吐，三个视角</h2>
<p>GC 指标最怕只看次数。次数多不等于有问题，一次 2 秒的 Full GC 比 100 次 5 毫秒的 Young GC 更伤。<code>GarbageCollectorMXBean</code> 提供 <code>getCollectionCount()</code> 和 <code>getCollectionTime()</code>，前者是累计次数，后者是累计耗时，单位毫秒。注意某些收集器或阶段可能返回 <code>-1</code>，表示未定义，代码里要处理。Oracle 的接口文档写了这些边界：<a href="https://docs.oracle.com/javase/8/docs/api/java/lang/management/GarbageCollectorMXBean.html">来源：Oracle GarbageCollectorMXBean API</a>。</p>
<p>GC 看三组指标：暂停时间分布、GC 频率、GC 时间占比。暂停时间看 P50、P95、P99 和最大值，不能只看平均值。平均值会被大量短暂停拉低，P99 才接近用户感知。频率看每分钟 Young GC 次数和 Full GC 次数。时间占比用 <code>GC 总耗时 / 采样窗口</code>，常见经验阈值是 5% 到 10%，超过就要看分配速率和堆配置。这个阈值不是标准，业务 SLO 不同，容忍度也不同。</p>
<p>GC cause 和 action 很重要。<code>System.gc()</code>、Allocation Failure、Metadata GC Threshold、G1 Humongous Allocation、Ergonomics 这些 cause 指向不同问题。Allocation Failure 多，说明年轻代不够或者分配太快；Metadata GC Threshold 多，查 Metaspace 和类加载；Humongous Allocation 多，查大对象和 G1 region 大小。Micrometer 的 <code>jvm.gc.pause</code> 带 <code>cause</code> 和 <code>action</code> 标签，Prometheus 里可以做分组统计。标签值有限，别把请求 ID 这类高基数字段塞进去。</p>
<p>GC 日志是排障底牌。JDK 9 之后统一用 <code>-Xlog</code>，JDK 8 用 <code>-XX:+PrintGCDetails</code>。下面两个配置分别对应新老版本。日志文件要带时间戳，最好滚动，别把磁盘打满。</p>
<pre><code class="language-bash"># JDK 9+
-Xlog:gc*,gc+phases=debug:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=10,filesize=50m

# JDK 8
-XX:+PrintGCDetails -XX:+PrintGCDateStamps -Xloggc:/var/log/app/gc.log
-XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=10 -XX:GCLogFileSize=50M
</code></pre>
<p>GC 日志里重点看停顿前后的堆变化、各阶段耗时、晋升失败、Humongous 分配、并发标记周期。G1 的 <code>Pause Young</code>、<code>Pause Remark</code>、<code>Pause Cleanup</code>、<code>Pause Full</code> 要分开统计。ZGC 和 Shenandoah 的停顿通常很短，但并发阶段会吃 CPU，监控要补上 CPU 使用率和分配速率。Oracle 的 GC 调优指南对不同收集器的目标有说明：<a href="https://docs.oracle.com/en/java/javase/17/gctuning/">来源：Oracle JDK 17 GC Tuning Guide</a>。</p>
<p>Prometheus 里常用这些查询。<code>jvm_gc_pause_seconds_count</code> 是暂停次数，<code>_sum</code> 是累计暂停秒数。做 5 分钟窗口的速率，可以看 GC 频率和平均暂停。</p>
<pre><code class="language-promql"># 每分钟 GC 次数，按 cause 分组
sum by (cause) (rate(jvm_gc_pause_seconds_count[5m])) * 60

# 平均暂停时间，按 cause 分组
sum by (cause) (rate(jvm_gc_pause_seconds_sum[5m]))
/
sum by (cause) (rate(jvm_gc_pause_seconds_count[5m]))

# Full GC 次数增长
increase(jvm_gc_pause_seconds_count{cause=~&quot;.*Full.*&quot;}[10m])

# GC 时间占比
sum(rate(jvm_gc_pause_seconds_sum[5m]))
/
sum(rate(jvm_gc_pause_seconds_count[5m]))
</code></pre>
<p>平均暂停时间会被短暂停稀释。更接近用户感知的是分位数。Micrometer 的 Timer 如果开启了百分位或直方图，Prometheus 里可以用 <code>histogram_quantile</code>。没开直方图时，<code>_max</code> 只能反映最近一次采样的最大值，不能当 P99。要看 P99，得在客户端开 distribution summary 或 percentile histogram，代价是内存和基数上升。别为了一个看板把指标基数打爆。</p>
<p>GC 吞吐和延迟要一起看。吞吐是应用线程工作时间占总时间的比例，延迟是单次停顿。堆调大可以减少 GC 频率，但单次暂停可能变长；堆调小暂停短，GC 更频繁。G1 的 <code>MaxGCPauseMillis</code> 是目标，不是硬保证。ZGC 和 Shenandoah 把停顿压得很低，但并发阶段占用 CPU，吞吐可能下降。没有放之四海皆准的参数，压测和线上观测要结合。</p>
<h2>线程数：不是越少越好</h2>
<p>线程数指标第一层看 live、daemon、peak。<code>ThreadMXBean.getThreadCount()</code> 返回当前存活线程数，<code>getDaemonThreadCount()</code> 返回守护线程数，<code>getPeakThreadCount()</code> 返回峰值。守护线程包含 GC、JIT 编译、信号处理等 JVM 内部线程，所以线程数不是应用线程数。线程数上涨先别急着加机器，先看是业务线程池涨了，还是 JVM 内部线程涨了。Oracle 对 <code>ThreadMXBean</code> 的字段和状态有定义：<a href="https://docs.oracle.com/javase/8/docs/api/java/lang/management/ThreadMXBean.html">来源：Oracle ThreadMXBean API</a>。</p>
<p>线程状态比总数更有用。<code>jvm_threads_states_threads{state=&quot;blocked&quot;}</code> 持续上涨，说明锁竞争或临界区太慢；<code>waiting</code> 多，可能是线程池空闲或者条件等待；<code>timed-waiting</code> 多，查连接池、HTTP 客户端、sleep 和超时配置。<code>runnable</code> 多不等于 CPU 打满，JVM 的 runnable 包含正在运行和等待 CPU 的线程。要结合 CPU 使用率、负载、上下文切换看。</p>
<p>线程池指标要单独采。活跃线程数、队列长度、完成任务数、拒绝次数、最大线程数，比 JVM 总线程数更接近业务。线程池队列无限增长，线程数看起来稳定，内存和延迟会先炸。队列长度突然上涨，活跃线程数打满，拒绝策略开始触发，这时候看 JVM 线程总数可能还没明显变化。线程池指标和 JVM 线程指标要放在同一个看板。</p>
<p>死锁检测用 <code>ThreadMXBean.findDeadlockedThreads()</code>，返回线程 ID 数组，空值表示没发现。线上定期跑，发现后把栈打出来。<code>jstack</code> 和 <code>jcmd Thread.print</code> 也能看线程栈，但会触发安全点，频繁执行会影响延迟。线程栈里重点看 <code>BLOCKED</code> 后面的 <code>waiting to lock</code>、<code>waiting on condition</code>、<code>parking to wait for</code>。下面命令导出线程栈。</p>
<pre><code class="language-bash">jstack -l 12345 &gt; /tmp/thread-12345.txt
jcmd 12345 Thread.print -l &gt; /tmp/thread-12345.txt
</code></pre>
<p><code>jstack -l</code> 会额外打印锁信息，适合查死锁和锁竞争。导出的栈要连续采几次，间隔 5 到 10 秒，单次栈只能看到瞬间。线程数上涨但栈里大量线程卡在同一方法，通常是下游超时、连接池耗尽、锁竞争或正则回溯。线程数上涨且栈里线程在跑业务代码，才更像流量上涨。</p>
<p>Java 代码采集线程指标，除了总数，还可以遍历线程状态。下面示例统计各状态线程数，并检查死锁。遍历所有线程有开销，采样周期别太短。</p>
<pre><code class="language-java">import java.lang.management.*;
import java.util.*;

public class ThreadSnapshot {
    public static void main(String[] args) {
        ThreadMXBean bean = ManagementFactory.getThreadMXBean();
        System.out.printf(&quot;live=%d daemon=%d peak=%d%n&quot;,
                bean.getThreadCount(),
                bean.getDaemonThreadCount(),
                bean.getPeakThreadCount());

        long[] ids = bean.getAllThreadIds();
        ThreadInfo[] infos = bean.getThreadInfo(ids);
        Map&lt;Thread.State, Integer&gt; states = new EnumMap&lt;&gt;(Thread.State.class);
        for (ThreadInfo info : infos) {
            if (info == null) continue;
            states.merge(info.getThreadState(), 1, Integer::sum);
        }
        System.out.println(states);

        long[] deadlocked = bean.findDeadlockedThreads();
        if (deadlocked != null) {
            for (ThreadInfo info : bean.getThreadInfo(deadlocked)) {
                System.out.println(info);
            }
        }
    }
}
</code></pre>
<p>Prometheus 侧常用线程查询如下。<code>jvm_threads_live_threads</code> 是当前存活线程数，<code>jvm_threads_daemon_threads</code> 是守护线程数，<code>jvm_threads_peak_threads</code> 是峰值，<code>jvm_threads_states_threads</code> 按状态分组。</p>
<pre><code class="language-promql"># 当前线程数
jvm_threads_live_threads

# 5 分钟内线程数增长
increase(jvm_threads_live_threads[5m])

# 阻塞线程数
jvm_threads_states_threads{state=&quot;blocked&quot;}

# 线程峰值与当前值差距
jvm_threads_peak_threads - jvm_threads_live_threads
</code></pre>
<p>线程数告警不要只设绝对值。不同应用基线差异太大，一个服务 50 个线程就紧张，另一个服务 500 个线程是常态。用同比或环比更稳：当前线程数比 7 天同时段高 50%，或者 10 分钟内增长超过基线 30%。再叠加阻塞线程数、线程池队列长度、拒绝次数。单看线程总数，误报会很多。</p>
<h2>指标落地：采集、标签、存储</h2>
<p>JMX 是最底层入口，Micrometer 是应用层封装，Prometheus 是存储和查询。三层不要混。JMX 适合本地排查和临时采样，Micrometer 适合统一埋点，Prometheus 适合趋势和告警。Spring Boot 项目接 Actuator 最省事，非 Spring 项目用 Micrometer 绑定 Prometheus Registry 也不复杂。OpenTelemetry 也能采 JVM 指标，语义约定和 Micrometer 不完全一样，迁移时要以实际指标名为准。</p>
<p>指标标签要克制。<code>instance</code>、<code>application</code>、<code>env</code>、<code>memory_pool</code>、<code>gc_cause</code> 这些维度有用。<code>request_id</code>、<code>user_id</code>、<code>trace_id</code> 不能进标签，基数会爆炸。Prometheus 的 series 数量一高，内存和查询都会受影响。Micrometer 的 <code>MeterFilter</code> 可以限制标签和指标，别等存储炸了再删。Prometheus 客户端文档对指标命名和类型有规范：<a href="https://prometheus.github.io/client_java/">来源：Prometheus Client Java 文档</a>。</p>
<p>采样周期要分层。JVM 堆、GC、线程指标 10 到 30 秒一次足够。GC 日志是事件流，单独落盘。线程栈和 heap dump 是排障动作，不是常规采集。高频采集 JMX 会带来额外开销，尤其是遍历线程和类直方图。生产环境先小流量验证采集开销，再全量。</p>
<p>看板布局按排障顺序来。第一行放请求量、错误率、延迟。第二行放堆 used/committed/max、老年代使用率、分配速率、晋升速率。第三行放 GC 暂停 P99、GC 频率、GC 时间占比、Full GC 次数。第四行放线程 live、blocked、线程池活跃数、队列长度、拒绝次数。最下面放 CPU、容器内存、RSS、网络。排障时从请求异常往下钻，比一屏几十个曲线更有效。</p>
<h2>告警：组合条件，别单点阈值</h2>
<p>堆告警用“GC 后老年代使用率持续高于阈值”比“堆使用率高于 80%”稳。GC 后老年代使用率连续 10 分钟超过 85%，同时 Full GC 次数增长，说明存活集接近上限。只有堆使用率高，GC 后能降下来，可能只是分配快。再加分配速率和晋升速率，能区分流量问题和内存泄漏。泄漏的曲线通常 GC 后老年代台阶式上升，不回落。</p>
<p>GC 告警看 SLO。暂停 P99 超过 200 毫秒持续 5 分钟，或者 GC 时间占比超过 10%，值得告警。Full GC 次数在 10 分钟内增长超过 1 次，也要看。不同收集器基线不同，G1 的 Young GC 频繁但短，ZGC 的并发周期长但停顿短。告警规则要按收集器类型调，别一套规则套所有 JVM。</p>
<p>线程告警看阻塞和队列。<code>blocked</code> 线程数持续高于基线，线程池队列长度持续上涨，拒绝次数增长，这三个同时出现，基本可以认定线程池或下游有问题。线程总数突然翻倍，同时 CPU 上涨，查线程创建风暴。线程总数下降但请求延迟上涨，查线程池是否被压满、连接池是否耗尽。线程数不是独立指标，要和请求量、CPU、锁竞争一起看。</p>
<p>告警要能定位。只发“堆高”没用，消息里带实例、应用、当前值、GC 后值、最近 10 分钟 Full GC 次数、线程池队列长度。最好带看板链接和日志查询链接。告警疲劳通常来自不可行动告警。阈值设得太敏感，值班人员会忽略。宁可少而准，不要多而虚。</p>
<h2>排障顺序：从现象回到指标</h2>
<p>线上出现延迟上涨，先看请求量和错误率有没有变。请求量没变，延迟涨，查 GC 暂停和线程阻塞。GC 暂停 P99 涨，看 GC 日志和堆使用；线程阻塞涨，导线程栈。请求量涨，延迟涨，先看容量和下游，再看 JVM。JVM 指标能解释一部分问题，不能替代全链路。</p>
<p>堆 OOM 排查顺序：先确认 OOM 类型。<code>Java heap space</code> 查堆 dump 和老年代；<code>Metaspace</code> 查类加载和动态代理；<code>Direct buffer memory</code> 查 NIO 和 Netty；<code>unable to create new native thread</code> 查线程数和系统限制；<code>GC overhead limit exceeded</code> 查 GC 时间和存活集。不同 OOM 看不同指标，别都归因于堆不够。堆 dump 用 <code>jcmd GC.heap_dump</code> 或 <code>jmap -dump</code>，线上先评估停顿和磁盘。</p>
<p>GC 慢排查顺序：先看是 Young GC 还是 Full GC，再看 cause。Young GC 频繁且短，查分配速率和 Eden 大小。Full GC 频繁，查老年代晋升、大对象、元空间、显式 <code>System.gc()</code>。G1 Humongous 分配多，查大数组和 region 大小。ZGC 并发周期长，查分配速率和 CPU。GC 日志里时间戳和业务日志对齐，能看出暂停是否对应接口超时。</p>
<p>线程问题排查顺序：先看线程总数和状态分布，再看线程池指标，最后导栈。线程数涨、blocked 涨，查锁和临界区。线程数涨、timed-waiting 涨，查下游超时和连接池。线程数涨、runnable 涨，查 CPU 和死循环。线程数不涨、队列涨，查线程池核心线程数和拒绝策略。线程栈要对比多次，单次栈容易误判。</p>
<p>JFR 适合做补充。JFR 可以记录 GC、线程、锁、分配、方法采样，开销比 heap dump 低。线上可以开短时录制，出问题后分析。Oracle 的 JFR 文档有录制参数和事件说明：<a href="https://docs.oracle.com/javase/8/docs/technotes/guides/jfr/">来源：Oracle JFR 文档</a>。</p>
<h2>一个可复用的最小指标集</h2>
<p>如果只能保留一组 JVM 指标，我会留这些：堆 <code>used/committed/max</code>，老年代 GC 后使用率，分配速率，晋升速率；GC 暂停次数、暂停总时间、暂停最大值、Full GC 次数；线程 live、daemon、peak、blocked 状态数、线程池活跃数、队列长度、拒绝次数；再加 CPU 和容器内存。这组指标能覆盖大部分堆、GC、线程问题。</p>
<p>指标名不必和本文完全一致。Micrometer、Prometheus、OpenTelemetry 的命名有差异，关键是语义清楚。看板上的每个曲线都要能回答一个问题：它涨了说明什么，下一步查哪里。回答不了，就删掉。JVM 监控不是收集越多越好，是能在故障时快速缩小范围。</p>
<p>最后提醒一句：堆、GC、线程数要和时间对齐。GC 暂停发生在 10:01:23，线程阻塞发生在 10:01:25，请求超时从 10:01:24 开始，这三条线对上了，结论才站得住。指标是证据，不是结论。</p>