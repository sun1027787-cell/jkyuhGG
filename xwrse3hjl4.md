<h1>连接池监控：活跃连接与等待时间，别只看池子满没满</h1>
<p>线上数据库抖动，第一反应往往是看连接池。监控面板上 <code>active</code> 不高，CPU 也不高，接口却开始超时。再翻日志，<code>Connection is not available, request timed out</code> 一排排往外冒。这时候只盯活跃连接，基本会走偏。连接池监控真正要回答两个问题：连接被谁占着，等连接的人排了多久。活跃连接告诉你“现在有多少连接被借走”，等待时间告诉你“借连接这件事有没有变成瓶颈”。两个指标必须一起看，少一个都容易误判。</p>
<p>我见过不少团队把连接池监控做成一个孤零零的 <code>active/max</code> 面板。池子没满，告警不响，故障照发生。原因不复杂：连接池不是只有“满”和“不满”两种状态。连接泄漏、长事务、慢 SQL、数据库侧连接上限、实例扩容后总连接数翻倍，都能让等待时间先恶化，而活跃连接看起来还挺正常。</p>
<h2>先把指标语义掰开</h2>
<p>活跃连接 <code>active</code> 表示当前已经从池里借出去、还没归还的连接数。空闲连接 <code>idle</code> 表示池里可用但没人用的连接。总连接 <code>total</code> 通常等于活跃加空闲，具体实现会有差异。最大连接 <code>max</code> 是池允许创建的上限。等待线程 <code>pending</code> 是当前阻塞在获取连接上的线程数。超时计数 <code>timeout</code> 是获取连接超时后抛错的次数。还有几个时间指标很关键：获取连接耗时 <code>acquire</code>、连接使用时长 <code>usage</code>、连接创建耗时 <code>creation</code>。</p>
<p>这些指标里，<code>active</code> 是瞬时状态，<code>pending</code> 也是瞬时状态。瞬时状态适合看现场，不适合单独做延迟判断。等待时间要用计时器直方图看分布，至少看 p95、p99，不能只看平均值。平均值会把少量长等待抹平，故障时看起来还很“健康”。Prometheus 的直方图分位数查询也有边界，<code>histogram_quantile</code> 是估算，桶边界设计不合理时误差会很大。来源：<a href="https://prometheus.io/docs/practices/histograms/">Prometheus 直方图实践</a>。</p>
<p>HikariCP 通过 Micrometer 暴露的连接池指标包括 <code>hikaricp.connections.active</code>、<code>idle</code>、<code>pending</code>、<code>max</code>、<code>min</code>、<code>timeout</code>、<code>acquire</code>、<code>creation</code>、<code>usage</code>。名字别背错，Prometheus 抓取后会变成下划线。比如 <code>hikaricp.connections.acquire</code> 是 Timer，到了 Prometheus 通常会出现 <code>hikaricp_connections_acquire_seconds_bucket</code>、<code>_count</code>、<code>_sum</code>。来源：<a href="https://docs.micrometer.io/micrometer/reference/implementations/hikaricp.html">Micrometer HikariCP 指标文档</a>。</p>
<p><code>acquire</code> 和 <code>pending</code> 不是一回事。<code>pending</code> 是“此刻有多少线程在排队”，采样间隔内可能漏掉短排队。<code>acquire</code> 计时器记录一次获取连接所花的时间，适合做延迟分布。一个系统可能 <code>pending</code> 长期为 0，但 <code>acquire</code> 的 p99 已经到 800ms，因为等待发生得很快，采样没撞上。反过来，<code>pending</code> 持续大于 0，说明池子已经出现排队，哪怕 <code>acquire</code> 还没高到告警线，也要查。</p>
<p><code>usage</code> 表示连接被借用的时长。它高，不一定是 SQL 慢。事务开着没提交、代码拿到连接后做远程调用、批量任务拿着连接慢慢处理，都会把 <code>usage</code> 拉长。连接池监控要能把“取连接慢”和“用完不还”分开。只监控 <code>active</code> 很容易把这两类问题混在一起。</p>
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
<br><a href="https://2br.9oyxpb.cn/" target="_blank">https://2br.9oyxpb.cn/</a>
<br><a href="https://jq.9zoytm.cn/" target="_blank">https://jq.9zoytm.cn/</a>
<br><a href="https://kr8.9oyxpb.cn/" target="_blank">https://kr8.9oyxpb.cn/</a>
<br><a href="https://h64.4xieoy.cn/" target="_blank">https://h64.4xieoy.cn/</a>
<br><a href="https://www.9oyxpb.cn/" target="_blank">https://www.9oyxpb.cn/</a>
<br><a href="https://aur.4xieoy.cn/" target="_blank">https://aur.4xieoy.cn/</a>
<br><a href="https://7vg.7gzpoy.cn/" target="_blank">https://7vg.7gzpoy.cn/</a>
<br><a href="https://www.4xieoy.cn/" target="_blank">https://www.4xieoy.cn/</a>
<br><a href="https://6va.4xieoy.cn/" target="_blank">https://6va.4xieoy.cn/</a>
<br><a href="https://www.7gzpoy.cn/" target="_blank">https://www.7gzpoy.cn/</a>
<br><a href="https://4ie.9zoytm.cn/" target="_blank">https://4ie.9zoytm.cn/</a>
<br><a href="https://w1l.3oynmd.cn/" target="_blank">https://w1l.3oynmd.cn/</a>
<br><a href="https://3j6.9zoytm.cn/" target="_blank">https://3j6.9zoytm.cn/</a>
<br><a href="https://ym81.3oynmd.cn/" target="_blank">https://ym81.3oynmd.cn/</a>
<br><a href="https://www.3oynmd.cn/" target="_blank">https://www.3oynmd.cn/</a>
<br><a href="https://id3.9zoytm.cn/" target="_blank">https://id3.9zoytm.cn/</a>
<br><a href="https://go6.9zoytm.cn/" target="_blank">https://go6.9zoytm.cn/</a>
<br><a href="https://5p1.9oyxpb.cn/" target="_blank">https://5p1.9oyxpb.cn/</a>
<br><a href="https://m2g.4xieoy.cn/" target="_blank">https://m2g.4xieoy.cn/</a>
<br><a href="https://o7.9oyxpb.cn/" target="_blank">https://o7.9oyxpb.cn/</a>
<br><a href="https://5vh.9zoytm.cn/" target="_blank">https://5vh.9zoytm.cn/</a><br>
<h2>HikariCP 配置别只写 maximumPoolSize</h2>
<p>Java 项目里 HikariCP 最常见。下面这份配置是示例，不是万能模板。<code>connection-timeout</code> 控制拿不到连接时等多久抛错，默认 30 秒。线上接口如果有明确超时预算，别让它默认真等 30 秒。<code>leak-detection-threshold</code> 用来打印疑似泄漏，单位毫秒，设为 0 关闭。这个值别设得比正常事务还短，否则日志会被误报刷爆。来源：<a href="https://github.com/brettwooldridge/HikariCP#configuration-knobs-baby">HikariCP 配置说明</a>。</p>
<pre><code class="language-yaml">spring:
  datasource:
    url: jdbc:postgresql://db:5432/orders
    username: app
    password: ${DB_PASSWORD}
    hikari:
      pool-name: orders-db
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 3000
      validation-timeout: 1000
      idle-timeout: 300000
      max-lifetime: 1800000
      leak-detection-threshold: 60000

management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus,metrics
  metrics:
    tags:
      application: orders-api
    distribution:
      percentiles-histogram:
        hikaricp.connections.acquire: true
        hikaricp.connections.usage: true
</code></pre>
<p>Spring Boot 项目里引入 Actuator 和 Prometheus registry 后，Hikari 指标通常会自动绑定。<code>management.metrics.tags.application</code> 这种公共标签很实用，多服务共用 Grafana 时能按应用筛选。标签别乱加，连接池名、应用名、实例名够用。不要拿 SQL、用户 ID、连接 ID 做标签，高基数会把 Prometheus 存储打爆。来源：<a href="https://docs.spring.io/spring-boot/reference/actuator/metrics.html">Spring Boot Actuator 指标</a>。</p>
<p>不想依赖 Micrometer 自动绑定，也可以直接读 Hikari 的 MXBean。这个办法土，排查现场很好用。<code>getThreadsAwaitingConnection()</code> 就是当前等待线程数，<code>getActiveConnections()</code> 是活跃连接，<code>getIdleConnections()</code> 是空闲连接。来源：<a href="https://github.com/brettwooldridge/HikariCP/wiki/JMX-Monitoring">HikariCP JMX 监控</a>。</p>
<pre><code class="language-java">import com.zaxxer.hikari.HikariDataSource;
import com.zaxxer.hikari.HikariPoolMXBean;

HikariPoolMXBean pool = dataSource.getHikariPoolMXBean();
if (pool != null) {
    log.info(
        &quot;pool={} active={} idle={} total={} pending={} max={}&quot;,
        dataSource.getPoolName(),
        pool.getActiveConnections(),
        pool.getIdleConnections(),
        pool.getTotalConnections(),
        pool.getThreadsAwaitingConnection(),
        dataSource.getMaximumPoolSize()
    );
}
</code></pre>
<p>这段日志别放在高频接口里，定时采样或者排障时开。真正做监控还是走 Micrometer。MXBean 适合确认指标有没有采集到，也适合排查“面板上没数据”的问题。</p>
<h2>PromQL 怎么写才不骗人</h2>
<p>活跃连接占比要看，但不能只看绝对值。20 个连接在 20 上限里是 100%，在 200 上限里只是 10%。面板上同时放 <code>active</code>、<code>max</code>、<code>active/max</code>、<code>pending</code>、<code>acquire p95/p99</code>、<code>timeout rate</code>。下面这些查询是起点，阈值按业务改。</p>
<pre><code class="language-promql"># 活跃连接
sum by (pool) (
  hikaricp_connections_active{application=&quot;orders-api&quot;}
)

# 活跃连接占比
sum by (pool) (
  hikaricp_connections_active{application=&quot;orders-api&quot;}
)
/
sum by (pool) (
  hikaricp_connections_max{application=&quot;orders-api&quot;}
)

# 当前等待线程
sum by (pool) (
  hikaricp_connections_pending{application=&quot;orders-api&quot;}
)

# 获取连接 p95
histogram_quantile(
  0.95,
  sum by (le, pool) (
    rate(hikaricp_connections_acquire_seconds_bucket{application=&quot;orders-api&quot;}[5m])
  )
)

# 获取连接超时速率
sum by (pool) (
  rate(hikaricp_connections_timeout_total{application=&quot;orders-api&quot;}[5m])
)
</code></pre>
<p>Grafana 里把 <code>active/max</code> 做成百分比，把 <code>pending</code> 做成当前值，把 <code>acquire</code> 的 p95、p99 做成时间序列。再加一个 <code>usage</code> p95 面板，用来区分“取连接慢”和“连接被占太久”。<code>creation</code> 也要看，数据库连接建立慢或者网络抖动时，创建耗时先上来。来源：<a href="https://grafana.com/docs/grafana/latest/datasources/prometheus/query-editor/">Grafana Prometheus 查询编辑</a>。</p>
<p>告警别只配 <code>active/max &gt; 0.8</code>。这个规则在低流量时可能永远不触发，在高流量时又太晚。更实用的是组合告警：<code>pending</code> 持续大于 0，<code>acquire</code> p95 超过接口预算，<code>timeout</code> 速率上升。下面只是示例，<code>for</code> 和阈值要按服务压测后定。</p>
<pre><code class="language-yaml">groups:
  - name: hikari-pool
    rules:
      - alert: HikariPendingHigh
        expr: sum by (pool) (hikaricp_connections_pending{application=&quot;orders-api&quot;}) &gt; 2
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: &quot;连接池 {{ $labels.pool }} 有线程等待连接&quot;

      - alert: HikariAcquireP95High
        expr: |
          histogram_quantile(
            0.95,
            sum by (le, pool) (
              rate(hikaricp_connections_acquire_seconds_bucket{application=&quot;orders-api&quot;}[5m])
            )
          ) &gt; 0.5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: &quot;连接池 {{ $labels.pool }} 获取连接 p95 超过 500ms&quot;

      - alert: HikariTimeoutRateHigh
        expr: |
          sum by (pool) (
            rate(hikaricp_connections_timeout_total{application=&quot;orders-api&quot;}[5m])
          ) &gt; 0.1
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: &quot;连接池 {{ $labels.pool }} 获取连接超时速率上升&quot;
</code></pre>
<p>告警发出来以后，别只看告警图。去同一个时间窗口看数据库连接数、慢查询、应用实例数、GC、线程池、下游调用。连接池等待常常是结果，不是原因。</p>
<h2>等待时间要拆成三段</h2>
<p>一次业务请求里的“等连接”可以拆成三段看。第一段是线程进入连接池排队，等别人归还连接。第二段是从池里拿到连接后，创建新连接、校验连接、建立网络连接。第三段是业务拿到连接后执行 SQL、事务、远程调用，最后归还。连接池指标能覆盖前两段和“占用时长”，SQL 执行要看数据库侧和链路追踪。</p>
<p>Hikari 的 <code>acquire</code> 计时器适合看用户感知的取连接延迟。<code>pending</code> 看当前排队压力。<code>timeout</code> 看排队失控的次数。<code>usage</code> 看连接被借走多久。<code>creation</code> 看新建连接耗时。四个时间指标放一起，基本能定位问题在池内还是池外。来源：<a href="https://docs.micrometer.io/micrometer/reference/implementations/hikaricp.html">Micrometer HikariCP 指标文档</a>。</p>
<p>数据库侧也要接上。PostgreSQL 的 <code>max_connections</code> 是硬上限，连接池总连接数不能超过它，还要给管理连接、复制、运维留余量。MySQL 的 <code>max_connections</code> 同样如此，连接数打满后新连接直接失败，应用侧看到的就是获取连接超时。来源：<a href="https://www.postgresql.org/docs/current/runtime-config-connection.html">PostgreSQL 连接配置</a>、<a href="https://dev.mysql.com/doc/refman/8.0/en/connection-thread-management.html">MySQL 连接管理</a>。</p>
<p>多实例部署时，应用侧连接池上限要乘实例数。10 个 Pod，每个 <code>maximum-pool-size=20</code>，理论最大就是 200 条连接。HPA 扩到 30 个 Pod，理论最大 600 条。数据库 <code>max_connections</code> 如果是 300，扩容反而会把数据库打挂。这个账要在容量评审时算清楚，不能等事故现场再算。</p>
<h2>活跃连接高，先别加池</h2>
<p><code>active</code> 高，先看 <code>usage</code>。如果 <code>usage</code> 的 p95 很短，SQL 也快，<code>active</code> 高可能只是流量大，池子容量不够。如果 <code>usage</code> 很长，<code>active</code> 高说明连接被占着不还，加池只能把更多连接送进同样的长事务里，数据库更忙。先查长事务、未提交事务、连接泄漏、代码里拿到连接后做 HTTP 调用。</p>
<p><code>leak-detection-threshold</code> 打开后，Hikari 会在连接借出超过阈值时打印堆栈。日志里能看到借出点，顺藤摸瓜查谁没 close。来源：<a href="https://github.com/brettwooldridge/HikariCP#configuration-knobs-baby">HikariCP 配置说明</a>。这个功能有开销，别设得太短。生产上先设一个比正常最长事务大一截的值，观察日志，再决定要不要保留。</p>
<p><code>pending</code> 持续大于 0，先看池子是不是被慢 SQL 拖住。数据库侧慢查询日志、<code>pg_stat_activity</code>、MySQL <code>SHOW PROCESSLIST</code>、APM 的 SQL 耗时都能对上。连接池等待时间高，SQL 执行时间也高，问题在数据库或 SQL。连接池等待时间高，SQL 执行时间不高，问题在池子容量、连接泄漏、事务边界、连接创建。</p>
<p>连接创建耗时 <code>creation</code> 高，常见于数据库网络延迟、TLS 握手、认证慢、数据库连接数接近上限。云数据库代理、pgBouncer、RDS Proxy 这些中间层也会影响创建耗时。来源：<a href="https://www.pgbouncer.org/config.html">PgBouncer 配置</a>。连接池不是越靠数据库越好，有时需要在应用池和数据库之间加一层连接代理，但代理模式、事务模式、会话模式要匹配业务。</p>
<h2>池子大小不是拍脑袋</h2>
<p>HikariCP 的池大小 wiki 给过一个经验公式，核心思想是连接池不需要很大，数据库并发执行能力、CPU 核数、磁盘 IO 才是约束。公式不是铁律，工作负载不同结果差很多。别把 <code>maximum-pool-size</code> 设成 200 就以为吞吐能翻倍，数据库可能先被上下文切换和锁竞争拖死。来源：<a href="https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing">HikariCP 连接池大小说明</a>。</p>
<p>不同语言生态的池参数名字不一样，思路一样。SQLAlchemy 有 <code>pool_size</code>、<code>max_overflow</code>、<code>pool_timeout</code>、<code>pool_recycle</code>；Go 的 <code>database/sql</code> 有 <code>SetMaxOpenConns</code>、<code>SetMaxIdleConns</code>、<code>SetConnMaxLifetime</code>。来源：<a href="https://docs.sqlalchemy.org/en/20/core/pooling.html">SQLAlchemy 连接池</a>、<a href="https://pkg.go.dev/database/sql">Go database/sql</a>。监控时要把“最大打开连接数”“空闲连接数”“等待超时”对应到这些参数，别拿 Java 的指标名去套 Python 或 Go 的池。</p>
<p>池子大小的起点可以按数据库并发能力倒推。数据库能稳定承受 300 个活跃连接，应用有 10 个实例，每个实例还有后台任务，那每实例池上限要留出余量，不是简单 300/10。再考虑滚动发布时新旧实例同时在线、HPA 峰值、运维连接、其他服务共享数据库。总连接预算要写进配置基线，代码里别散落硬编码。</p>
<h2>监控面板要能回答三个问题</h2>
<p>第一，现在有没有人排队。看 <code>pending</code>、<code>timeout rate</code>、<code>acquire p95/p99</code>。第二，连接被谁占着。看 <code>active</code>、<code>usage p95</code>、长事务、慢 SQL、泄漏日志。第三，数据库还接不接得住。看数据库连接数、<code>max_connections</code> 使用率、CPU、IO、锁等待。三个问题缺一个，面板就是装饰。</p>
<p>链路追踪可以补上池外信息。OpenTelemetry 的数据库语义约定里定义了数据库系统、语句、连接相关属性，SQL 执行耗时和连接获取耗时可以在 trace 里拆开看。来源：<a href="https://opentelemetry.io/docs/specs/semconv/database/">OpenTelemetry 数据库语义约定</a>。注意别把完整 SQL 和参数全打进标签，敏感信息和基数都要控制。</p>
<p>日志也要配合。获取连接超时的时候，日志里要带池名、当前 active、pending、max、等待时长。只打一句 <code>timeout</code> 没法排查。Hikari 的异常信息通常包含池状态，但业务日志最好再补上下文：接口名、租户、请求 ID。别把连接池日志打成全量 DEBUG，生产会淹。</p>
<h2>几个常见反模式</h2>
<p>只监控 <code>active</code>。池子没满但 <code>pending</code> 已经上来，或者 <code>acquire</code> p99 已经很高，这种故障会被漏掉。活跃连接是状态，等待时间是体验，两个都要。</p>
<p>只看平均值。平均获取连接 20ms，看起来很好，p99 可能 2 秒。接口超时按尾部算，不看分位数就是自欺欺人。Prometheus 直方图桶要覆盖业务预算，比如 10ms、50ms、100ms、500ms、1s、3s，别默认桶一把梭。来源：<a href="https://prometheus.io/docs/practices/histograms/">Prometheus 直方图实践</a>。</p>
<p>把 <code>connectionTimeout</code> 调很大。等 30 秒再抛错，线程一直占着，线程池先满，故障面扩大。连接获取超时要小于接口超时预算，让失败尽快暴露。重试要有退避和上限，别在连接池超时上叠加重试风暴。</p>
<p>把池子调大解决所有问题。池子变大，数据库连接数上升，锁竞争、内存、上下文切换都上升。连接泄漏场景下，池子越大，泄漏越晚暴露，最后数据库先挂。先定位占用时间，再谈容量。</p>
<p>标签加太多。<code>pool</code>、<code>application</code>、<code>instance</code> 够用。SQL 文本、用户 ID、租户 ID、trace ID 不要进 Prometheus 标签。高基数不是“监控细”，是存储和查询灾难。</p>
<h2>一个可落地的排查顺序</h2>
<p>告警触发后，先看时间范围。<code>pending</code> 和 <code>acquire</code> 是同时上来，还是 <code>usage</code> 先上来。<code>pending</code> 先上来，池子容量或连接创建有问题。<code>usage</code> 先上来，连接被占太久。<code>timeout</code> 随后上来，说明排队已经超过 <code>connectionTimeout</code>。</p>
<p>再看数据库。数据库连接数是否接近 <code>max_connections</code>，活跃会话是否异常，慢查询是否增加，锁等待是否增加。应用侧池子总和是否超过数据库预算。多实例场景下，看是不是扩容导致总连接数上涨。来源：<a href="https://www.postgresql.org/docs/current/runtime-config-connection.html">PostgreSQL 连接配置</a>、<a href="https://dev.mysql.com/doc/refman/8.0/en/connection-thread-management.html">MySQL 连接管理</a>。</p>
<p>然后看代码路径。有没有拿到连接后做远程调用，有没有事务里做批量循环，有没有异常分支没关连接，有没有连接池和 ORM 各自维护一套连接。Hikari 泄漏日志、APM 的 span、慢 SQL 日志三样对一下，通常能定位到具体方法。</p>
<p>最后才调参数。调 <code>maximum-pool-size</code> 之前，先算数据库预算和实例数。调 <code>connection-timeout</code> 之前，先定接口超时预算。调 <code>leak-detection-threshold</code> 之前，先知道正常最长事务多久。调完压测，观察 <code>pending</code>、<code>acquire p95/p99</code>、<code>timeout rate</code>、数据库连接数，不要只看吞吐。</p>
<h2>代码示例：把池状态和等待指标放在一起</h2>
<p>下面这段代码演示怎么在应用里暴露一个简单的池状态快照。它不是替代 Micrometer，而是排查时能快速确认指标口径。生产监控还是用 Micrometer + Prometheus。</p>
<pre><code class="language-java">import com.zaxxer.hikari.HikariDataSource;
import com.zaxxer.hikari.HikariPoolMXBean;
import io.micrometer.core.instrument.Gauge;
import io.micrometer.core.instrument.MeterRegistry;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class PoolMetricsConfig {

    @Bean
    public Object registerPoolGauges(HikariDataSource dataSource, MeterRegistry registry) {
        HikariPoolMXBean pool = dataSource.getHikariPoolMXBean();
        if (pool == null) {
            return new Object();
        }

        String poolName = dataSource.getPoolName();

        Gauge.builder(&quot;app.db.pool.active&quot;, pool, HikariPoolMXBean::getActiveConnections)
                .description(&quot;当前借出的连接数&quot;)
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        Gauge.builder(&quot;app.db.pool.pending&quot;, pool, HikariPoolMXBean::getThreadsAwaitingConnection)
                .description(&quot;当前等待连接的线程数&quot;)
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        Gauge.builder(&quot;app.db.pool.idle&quot;, pool, HikariPoolMXBean::getIdleConnections)
                .description(&quot;当前空闲连接数&quot;)
                .tag(&quot;pool&quot;, poolName)
                .register(registry);

        return new Object();
    }
}
</code></pre>
<p>这段代码里的 <code>app.db.pool.*</code> 是自定义指标，和 Hikari 自带指标有重叠。团队如果已经用 Micrometer 自动绑定，不需要重复造。它的价值在于口径明确：<code>pending</code> 就是 <code>getThreadsAwaitingConnection()</code>，<code>active</code> 就是 <code>getActiveConnections()</code>。排查争议时，拿这个快照和面板对一下，能省很多口水。</p>
<p>等待时间不要自己用 <code>System.currentTimeMillis()</code> 包一层 <code>getConnection()</code> 就完事。包装层能测到业务视角的获取耗时，但会漏掉连接池内部创建、校验的细节，也容易在 AOP 里把连接提前关闭。用 Hikari 的 <code>acquire</code> 计时器，配合 <code>pending</code> 和 <code>timeout</code>，更稳。来源：<a href="https://docs.micrometer.io/micrometer/reference/implementations/hikaricp.html">Micrometer HikariCP 指标文档</a>。</p>
<h2>最后留一句话给值班的人</h2>
<p>连接池监控不是看池子满没满。活跃连接说明占用，等待时间说明排队，超时说明排队失控，使用时长说明谁占着不走。面板上把这几个指标放在一起，告警按业务预算定，排查按“排队—占用—数据库—代码”顺序走，基本不会被 <code>active</code> 不高却接口超时的现象骗过去。</p>