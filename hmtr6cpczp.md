<h1>测试覆盖率门禁：增量覆盖率与全量覆盖率，别把它们混成一个开关</h1>
<p>覆盖率门禁最容易踩的坑，是把“全量覆盖率”和“增量覆盖率”当成同一个指标。团队在 PR 上卡一个总覆盖率 80%，老项目永远过不了；改成只看新增代码，又会出现“新增行覆盖 100%，线上照样出问题”。这两个指标回答的不是同一个问题。全量覆盖率看项目存量健康度，增量覆盖率看这次改动有没有被测试碰到。门禁设计要先把这两个问题拆开。</p>
<p>Martin Fowler 很早讨论过 TestCoverage 的边界：覆盖率能说明哪些代码没被执行，不能直接说明测试是否有效。<a href="https://martinfowler.com/bliki/TestCoverage.html">Martin Fowler：TestCoverage</a> 这句话听起来老生常谈。落地时真正难的是，怎么把覆盖率变成一个不烦人、不误伤、还能挡住风险的 CI 检查。</p>
<h2>门禁到底要回答什么问题</h2>
<p>全量覆盖率回答“这个仓库现在整体被测试执行了多少”。它适合做基线、趋势、发布前检查、模块级底线。一个仓库从 0 开始，今天 35%，下个月 42%，这个变化有参考价值。它不适合直接作为每个 PR 的硬门槛。老代码欠债太多，PR 改一行配置也可能因为总覆盖率低于 80% 被卡住。开发者很快学会绕路：加一个没断言的测试、把测试塞进容易覆盖的类、或者干脆把门禁改成 warning。</p>
<p>增量覆盖率回答“这次改动新增或修改的可执行代码，有多少被测试执行”。它更贴近 PR 场景。改动小、反馈快、责任清晰。你改了一个订单计算分支，新增 12 行可执行代码，测试跑了其中 10 行，增量覆盖率 83.3%。这个数字能直接告诉 reviewer：这次改动里有两行没被碰到。它不负责证明整个项目健康，也不负责证明测试断言正确。</p>
<p>Google Testing Blog 在覆盖率实践里反复强调，覆盖率是有用的诊断信号，不是质量本身。<a href="https://testing.googleblog.com/2020/08/code-coverage-best-practices.html">Google Testing Blog：Code Coverage Best Practices</a> 我倾向于把门禁分成两层：PR 看增量，主干或发布看全量趋势。两层都保留，但不要互相替代。</p>
<h2>覆盖率口径先对齐：行、分支、指令、方法</h2>
<p>很多争论不是策略问题，是口径问题。JaCoCo 官方文档把 LINE、BRANCH、INSTRUCTION、METHOD、CLASS 等 counter 分开输出。行覆盖率高，分支覆盖率可能很低。一个 <code>if</code> 只跑 true 分支，行覆盖看起来不错，分支覆盖只到 50%。<a href="https://www.jacoco.org/jacoco/trunk/doc/counters.html">JaCoCo 覆盖率计数器说明</a> 门禁如果只写“覆盖率 80%”，实现方和审查方可能理解成完全不同的东西。</p>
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
<br><a href="https://5vh.9zoytm.cn/" target="_blank">https://5vh.9zoytm.cn/</a>
<br><a href="https://7oa.9oyxpb.cn/" target="_blank">https://7oa.9oyxpb.cn/</a>
<br><a href="https://v7b.9zoytm.cn/" target="_blank">https://v7b.9zoytm.cn/</a>
<br><a href="https://9tb.9zoytm.cn/" target="_blank">https://9tb.9zoytm.cn/</a>
<br><a href="https://7fp.9zoytm.cn/" target="_blank">https://7fp.9zoytm.cn/</a>
<br><a href="https://zw3.9zoytm.cn/" target="_blank">https://zw3.9zoytm.cn/</a>
<br><a href="https://r84.9zoytm.cn/" target="_blank">https://r84.9zoytm.cn/</a>
<br><a href="https://9js.3oynmd.cn/" target="_blank">https://9js.3oynmd.cn/</a>
<br><a href="https://jo8.9zoytm.cn/" target="_blank">https://jo8.9zoytm.cn/</a>
<br><a href="https://2gf.9zoytm.cn/" target="_blank">https://2gf.9zoytm.cn/</a>
<br><a href="https://72s.9zoytm.cn/" target="_blank">https://72s.9zoytm.cn/</a>
<br><a href="https://5hz.9oyxpb.cn/" target="_blank">https://5hz.9oyxpb.cn/</a>
<br><a href="https://07u.9oyxpb.cn/" target="_blank">https://07u.9oyxpb.cn/</a>
<br><a href="https://4kd.3oynmd.cn/" target="_blank">https://4kd.3oynmd.cn/</a>
<br><a href="https://xzct.9oyxpb.cn/" target="_blank">https://xzct.9oyxpb.cn/</a>
<br><a href="https://dy.3oynmd.cn/" target="_blank">https://dy.3oynmd.cn/</a>
<br><a href="https://4r.9oyxpb.cn/" target="_blank">https://4r.9oyxpb.cn/</a>
<br><a href="https://7oi.3oynmd.cn/" target="_blank">https://7oi.3oynmd.cn/</a>
<br><a href="https://3gq.9zoytm.cn/" target="_blank">https://3gq.9zoytm.cn/</a>
<br><a href="https://0d9.7gzpoy.cn/" target="_blank">https://0d9.7gzpoy.cn/</a>
<br><a href="https://055.7gzpoy.cn/" target="_blank">https://055.7gzpoy.cn/</a>
<br><a href="https://272.4xieoy.cn/" target="_blank">https://272.4xieoy.cn/</a>
<br><a href="https://1i0.3oynmd.cn/" target="_blank">https://1i0.3oynmd.cn/</a>
<br><a href="https://0jy.3oynmd.cn/" target="_blank">https://0jy.3oynmd.cn/</a>
<br><a href="https://1a5.3oynmd.cn/" target="_blank">https://1a5.3oynmd.cn/</a>
<br><a href="https://2j3.3oynmd.cn/" target="_blank">https://2j3.3oynmd.cn/</a>
<br><a href="https://14r.9zoytm.cn/" target="_blank">https://14r.9zoytm.cn/</a>
<br><a href="https://1z0.7gzpoy.cn/" target="_blank">https://1z0.7gzpoy.cn/</a>
<br><a href="https://3er.9zoytm.cn/" target="_blank">https://3er.9zoytm.cn/</a>
<br><a href="https://385.7gzpoy.cn/" target="_blank">https://385.7gzpoy.cn/</a>
<br><a href="https://2rn.4xieoy.cn/" target="_blank">https://2rn.4xieoy.cn/</a>
<br><a href="https://7gzpoy.cn/" target="_blank">https://7gzpoy.cn/</a>
<br><a href="https://6kb.7gzpoy.cn/" target="_blank">https://6kb.7gzpoy.cn/</a>
<br><a href="https://3o8.7gzpoy.cn/" target="_blank">https://3o8.7gzpoy.cn/</a>
<br><a href="https://2eb.7gzpoy.cn/" target="_blank">https://2eb.7gzpoy.cn/</a>
<br><a href="https://2gs.7gzpoy.cn/" target="_blank">https://2gs.7gzpoy.cn/</a>
<br><a href="https://2en.9zoytm.cn/" target="_blank">https://2en.9zoytm.cn/</a>
<br><a href="https://3ed.7gzpoy.cn/" target="_blank">https://3ed.7gzpoy.cn/</a>
<br><a href="https://3fs.9zoytm.cn/" target="_blank">https://3fs.9zoytm.cn/</a>
<br><a href="https://3fg.7gzpoy.cn/" target="_blank">https://3fg.7gzpoy.cn/</a>
<br><a href="https://7ijb.9zoytm.cn/" target="_blank">https://7ijb.9zoytm.cn/</a>
<br><a href="https://395.7gzpoy.cn/" target="_blank">https://395.7gzpoy.cn/</a>
<br><a href="https://1i1.9zoytm.cn/" target="_blank">https://1i1.9zoytm.cn/</a>
<br><a href="https://3ai.7gzpoy.cn/" target="_blank">https://3ai.7gzpoy.cn/</a>
<br><a href="https://1x4.9zoytm.cn/" target="_blank">https://1x4.9zoytm.cn/</a>
<br><a href="https://39p.7gzpoy.cn/" target="_blank">https://39p.7gzpoy.cn/</a>
<br><a href="https://2xu.9zoytm.cn/" target="_blank">https://2xu.9zoytm.cn/</a>
<br><a href="https://1k9.4xieoy.cn/" target="_blank">https://1k9.4xieoy.cn/</a>
<br><a href="https://2nh.7gzpoy.cn/" target="_blank">https://2nh.7gzpoy.cn/</a>
<br><a href="https://1ld.4xieoy.cn/" target="_blank">https://1ld.4xieoy.cn/</a>
<br><a href="https://2z5.7gzpoy.cn/" target="_blank">https://2z5.7gzpoy.cn/</a>
<br><a href="https://2aw.9zoytm.cn/" target="_blank">https://2aw.9zoytm.cn/</a>
<br><a href="https://2rd.7gzpoy.cn/" target="_blank">https://2rd.7gzpoy.cn/</a>
<br><a href="https://2tt.9zoytm.cn/" target="_blank">https://2tt.9zoytm.cn/</a>
<br><a href="https://3bz.9zoytm.cn/" target="_blank">https://3bz.9zoytm.cn/</a><br>
<p>Java 项目里，行覆盖率适合做第一道门槛，分支覆盖率适合补第二道。新代码行覆盖 85%，分支覆盖 60%，说明主路径跑了，条件组合没跑全。支付、风控、权限、计价这类分支密集模块，分支覆盖比行覆盖更有意义。CRUD 和 DTO 转换，行覆盖已经够用。不要全仓库一刀切。</p>
<p>SonarQube 的覆盖率文档把 overall coverage 和 coverage on new code 分开呈现，新代码覆盖率可以按分支、按 PR、按新代码周期计算。<a href="https://docs.sonarsource.com/sonarqube-server/latest/analyzing-source-code/test-coverage/overview/">SonarQube 测试覆盖率文档</a> 这类工具的价值不只是算一个百分比，而是把“新代码”定义清楚。新代码是相对哪个基线？是主分支 merge-base，还是上次发布 tag，还是固定日期？定义不同，门禁结果会变。</p>
<h2>全量覆盖率门禁：底线、棘轮、模块化</h2>
<p>全量覆盖率门禁最常见的写法是“总覆盖率不得低于 80%”。这个写法在小项目、新项目上可以。老项目上基本会失败。更稳的做法是棘轮：先记录当前基线，PR 不允许明显下降，再给一个最低底线。比如当前整体 63.2%，门禁要求“整体不低于 62.7%，核心模块不低于 70%”。低于底线失败，轻微波动允许。这样存量债务不会被掩盖，清理代码也不会被误伤。</p>
<p>这里有个细节很容易被忽略：删除已覆盖代码可能让总覆盖率下降。假设原来 100 行覆盖 80 行，覆盖率 80%。删掉 20 行已覆盖代码，剩下 80 行覆盖 60 行，覆盖率变成 75%。代码更少了，测试没变差，总覆盖率却掉了。全量门禁如果机械要求“不得下降”，会把清理死代码的人卡住。实际策略要允许这种下降，或者用“覆盖行数不下降 + 总覆盖率容忍区间”组合判断。</p>
<p>模块化比全仓库一个数字更有效。一个单体仓库里，订单模块 85%，报表模块 20%，总覆盖率 70%。总数字看起来还行，报表模块的风险被平均掉了。门禁可以按模块输出：核心域至少 70%，普通域至少 50%，工具类不设硬门槛。SonarQube、Codecov、GitLab 都支持按路径或组件看覆盖率。工具能力不是问题，问题是团队愿不愿意维护模块清单。<a href="https://docs.codecov.com/docs">Codecov 文档</a> 里对 path、component、flag 的拆分配置很细，适合 monorepo 做分层门禁。</p>
<p>全量覆盖率还有一个用途：发布前检查。PR 阶段看增量，合并到 main 后跑一次全量，发布流水线看基线有没有掉。这样开发者不会在每次小改动时被总覆盖率噪音打断。发布门禁可以更严格，PR 门禁更轻。两层节奏分开，团队接受度高很多。</p>
<h2>增量覆盖率怎么算：diff 行和可执行行取交集</h2>
<p>增量覆盖率的核心不是“新增代码行数”，是“新增或修改的可执行代码行，被覆盖率报告标记为已执行的比例”。注释、空行、import、纯格式化不应该算进去。删除行不参与计算。重命名文件、移动代码、合并提交、rebase 都会影响 diff 结果。工具通常用 git diff 和覆盖率报告做映射。</p>
<p><code>diff-cover</code> 是常用实现。它读取 Cobertura、Clover、JaCoCo、LCOV 等覆盖率报告，和 git diff 比较，输出变更行覆盖率，并支持 <code>--fail-under</code> 直接作为 CI 门禁。<a href="https://github.com/Bachmann1234/diff_cover">diff-cover 项目文档</a> 它的定位很明确：PR 增量覆盖率，不替代全量覆盖率。</p>
<pre><code class="language-bash"># 在 PR 分支上执行，覆盖率报告由测试阶段生成
diff-cover target/site/jacoco/jacoco.xml \
  --compare-branch=origin/main \
  --fail-under=80
</code></pre>
<p><code>--compare-branch=origin/main</code> 很关键。CI 里经常只拉取当前分支，没有 <code>origin/main</code>，diff-cover 会报错或者算出错误 diff。GitHub Actions 默认浅克隆，需要 <code>fetch-depth: 0</code>。GitLab CI 也要注意 <code>GIT_DEPTH</code>。覆盖率门禁失败很多时候不是覆盖率真的低，是 diff 基线不对。</p>
<p>增量覆盖率还要定义“修改行”算不算。只算新增行，老代码改一行没测试也能过；把修改行也算进去，重构和格式化会产生大量噪音。我的建议：新增行必须算，修改行按可执行行算，纯格式化通过工具忽略。<code>diff-cover</code> 有忽略空白变化的选项，具体版本看帮助。团队要在 README 写清楚口径，别让开发者猜。</p>
<p>分支覆盖率在增量场景更麻烦。<code>diff-cover</code> 默认更擅长行覆盖。要看新增分支覆盖，SonarQube 的 coverage on new code 更直接，或者用 JaCoCo XML 自己解析 branch counter。自写脚本不是不行，维护成本要算进去。小团队优先用成熟工具，别一上来造覆盖率平台。</p>
<h2>工具链组合：Java、JS、Python 各一套</h2>
<p>Java 项目常用 JaCoCo + diff-cover。Maven 里配置 JaCoCo agent 和 report，测试后生成 <code>jacoco.xml</code>。下面这段是 Maven 插件骨架，版本按项目实际调整。</p>
<pre><code class="language-xml">&lt;plugin&gt;
  &lt;groupId&gt;org.jacoco&lt;/groupId&gt;
  &lt;artifactId&gt;jacoco-maven-plugin&lt;/artifactId&gt;
  &lt;version&gt;0.8.12&lt;/version&gt;
  &lt;executions&gt;
    &lt;execution&gt;
      &lt;id&gt;prepare-agent&lt;/id&gt;
      &lt;goals&gt;
        &lt;goal&gt;prepare-agent&lt;/goal&gt;
      &lt;/goals&gt;
    &lt;/execution&gt;
    &lt;execution&gt;
      &lt;id&gt;report&lt;/id&gt;
      &lt;phase&gt;test&lt;/phase&gt;
      &lt;goals&gt;
        &lt;goal&gt;report&lt;/goal&gt;
      &lt;/goals&gt;
    &lt;/execution&gt;
  &lt;/executions&gt;
&lt;/plugin&gt;
</code></pre>
<p>多模块项目要确认报告路径。常见路径是每个模块的 <code>target/site/jacoco/jacoco.xml</code>，或者聚合报告 <code>target/site/jacoco-aggregate/jacoco.xml</code>。diff-cover 一次可以传多个报告，也可以先合并。路径对不上，门禁会显示 0% 或者找不到文件。CI 日志里要打印报告路径和文件大小，排查成本低很多。</p>
<p>JavaScript 项目常用 nyc 或 c8 生成 lcov，再交给 diff-cover。命令大概这样：</p>
<pre><code class="language-bash">npx nyc --reporter=lcov --reporter=json-summary npm test
npx diff-cover coverage/lcov.info \
  --compare-branch=origin/main \
  --fail-under=80
</code></pre>
<p>Python 项目用 coverage.py 生成 XML：</p>
<pre><code class="language-bash">coverage run -m pytest
coverage xml -o coverage.xml
diff-cover coverage.xml \
  --compare-branch=origin/main \
  --fail-under=80
</code></pre>
<p>Go 项目可以用 <code>go test -coverprofile=coverage.out</code>，再转成 diff-cover 支持的格式，或者用 SonarQube、Codecov 接收。工具选型不要追求统一语言，追求报告格式统一。CI 门禁只认一种或两种报告格式，维护成本最低。</p>
<p>GitHub Actions 里的 PR 门禁可以这样写。注意 <code>fetch-depth: 0</code>、base 分支 fetch、权限和失败信息。</p>
<pre><code class="language-yaml">name: coverage-gate

on:
  pull_request:

jobs:
  coverage:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write

    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Run tests and generate JaCoCo report
        run: mvn -B clean verify

      - name: Fetch base branch
        run: |
          git fetch origin \
            ${{ github.base_ref }}:refs/remotes/origin/${{ github.base_ref }}

      - name: Install diff-cover
        run: pipx install diff-cover

      - name: Incremental coverage gate
        run: |
          diff-cover target/site/jacoco/jacoco.xml \
            --compare-branch=origin/${{ github.base_ref }} \
            --fail-under=80
</code></pre>
<p>GitHub Actions 的拉取深度、事件触发和权限配置在官方文档里有完整说明。<a href="https://docs.github.com/en/actions">GitHub Actions 文档</a> 这段 workflow 只是骨架。真实项目还要加缓存、测试并行、报告上传、PR 评论。门禁失败时最好把未覆盖行号和文件路径贴到 PR 评论里。只显示“覆盖率低于 80%”，开发者会骂人。</p>
<h2>SonarQube 的新代码门禁更适合中大型团队</h2>
<p>SonarQube 把“新代码”作为一等概念。你可以设置新代码周期，定义质量门禁条件，比如“新代码覆盖率低于 80% 失败”“整体覆盖率低于基线失败”。它不依赖你在 CI 里手写 diff-cover，分析器会把覆盖率报告和代码 diff 关联起来。代价是 SonarQube 服务和扫描配置要维护。</p>
<p>一个常见的质量门禁组合是这样：</p>
<table>
<thead>
<tr>
<th>条件</th>
<th>建议值</th>
<th>作用</th>
</tr>
</thead>
<tbody>
<tr>
<td>新代码行覆盖率</td>
<td>80%</td>
<td>PR 主门槛</td>
</tr>
<tr>
<td>新代码分支覆盖率</td>
<td>60%</td>
<td>分支密集模块补强</td>
</tr>
<tr>
<td>整体覆盖率</td>
<td>不低于基线 0.5%</td>
<td>防止存量明显恶化</td>
</tr>
<tr>
<td>重复率</td>
<td>不高于基线</td>
<td>防止复制粘贴</td>
</tr>
<tr>
<td>阻断问题</td>
<td>0</td>
<td>安全与严重缺陷</td>
</tr>
</tbody>
</table>
<p>这些数字不是标准答案。团队刚开始可以设“新代码覆盖率 60% 警告，70% 失败”，跑两周看误报率，再调整。SonarQube 的质量门禁适合做统一平台，尤其多语言、多仓库。小团队只有一个 Java 仓库，JaCoCo + diff-cover 更轻。</p>
<p>SonarQube 的新代码覆盖率还有一个好处：它能看到新增分支覆盖。行覆盖 100%、分支覆盖 50% 的新代码，在 Sonar 里会暴露出来。支付类项目可以单独给核心模块加严条件。配置入口在 Quality Gate 和 New Code 设置里，别把全局阈值设得太死，按项目或模块覆盖更实际。</p>
<h2>排除项是门禁最大的噪音源</h2>
<p>生成代码、DTO、配置类、迁移脚本、main 方法、注解处理器输出，这些代码要不要算覆盖率？不算。怎么排除？在 JaCoCo 配置里排除，或者在 SonarQube 里排除，或者在 diff-cover 里排除。关键是口径一致。测试报告排除了，diff 没排除，增量覆盖率会被生成代码拉低。反过来，diff 排除了，报告没排除，全量覆盖率会虚高。</p>
<pre><code class="language-xml">&lt;configuration&gt;
  &lt;excludes&gt;
    &lt;exclude&gt;/generated/&lt;/exclude&gt;
    &lt;exclude&gt;/dto/&lt;/exclude&gt;
    &lt;exclude&gt;/*Config.java&lt;/exclude&gt;
  &lt;/excludes&gt;
&lt;/configuration&gt;
</code></pre>
<p>排除项要 code review。今天排除 <code>generated</code>，明天有人把业务代码放进 <code>generated</code>，门禁就瞎了。排除规则最好放在仓库根目录的配置文件里，和代码一起评审。不要在每个模块的 pom 里各写一套。规则越分散，越容易漂移。</p>
<p>Lombok、Kotlin 内联函数、lambda、合成方法、try-with-resources 的隐式分支，都会让覆盖率报告出现“看起来不可测”的行。JaCoCo 对部分编译器生成代码有过滤能力，具体行为跟版本和编译器有关。<a href="https://www.jacoco.org/jacoco/trunk/doc/">JaCoCo 文档</a> 遇到这类行，先确认报告是否把合成代码算进去，再决定排除。不要一看到低覆盖率就加 <code>@Generated</code>。排除注解会变成新的技术债。</p>
<h2>门禁策略落地：先观察，再警告，最后阻断</h2>
<p>覆盖率门禁上线最怕“突然阻断”。周一早上全团队 PR 全红，开发者第一反应是关掉门禁。稳妥路径分三步。第一步只出报告，不阻断，跑一周，收集数据：新增代码平均覆盖率、误报来源、哪些模块低。第二步 warning，PR 评论提示，不阻塞合并。第三步对新增代码设硬门槛，先从 60% 或 70% 开始，核心模块单独提高。</p>
<p>门禁条件要少。一个 PR 上同时卡行覆盖、分支覆盖、总覆盖率、重复率、复杂度，开发者会失去重点。PR 阶段最值得卡的是新增可执行行覆盖率和新增分支覆盖率。总覆盖率放主干或发布流水线。复杂度、重复率放 SonarQube 质量门禁，别全塞进覆盖率脚本。</p>
<p>允许合理豁免。热修复、回滚、纯配置变更、紧急安全补丁，应该有 bypass 流程。豁免要留记录：谁批的、为什么、补测试的 issue 号。没有豁免机制，团队会找更隐蔽的绕过方式。门禁是工程约束，不是道德审判。</p>
<p>PR 大小也影响增量覆盖率。一个 2000 行改动的 PR，新增覆盖率 70%，reviewer 很难判断哪 30% 没测。小 PR 的增量覆盖率更有意义。团队可以把“新增代码超过 500 行需要拆分”写进规范，和覆盖率门禁配合。工具解决不了 review 疲劳，流程要一起改。</p>
<h2>覆盖率高不等于测试有效</h2>
<p>增量覆盖率 100% 的 PR，测试可能全是 <code>assertTrue(true)</code>。覆盖率只证明代码被执行，不证明断言能抓住错误。Google Testing Blog 建议把覆盖率和其他信号一起看，比如缺陷逃逸、测试有效性、变更风险。<a href="https://testing.googleblog.com/2020/08/code-coverage-best-practices.html">Google Testing Blog：Code Coverage Best Practices</a> 门禁负责防“完全没测”，不负责防“测了但没用”。</p>
<p>高风险模块可以加 mutation testing。PIT、Stryker 这类工具会改代码看测试能不能杀掉变异体。mutation score 比覆盖率贵很多，不适合每个 PR 全量跑。核心模块每周跑一次，或者发布前跑一次，够了。覆盖率门禁和 mutation 门禁分工明确：前者便宜、快、适合 PR；后者贵、深、适合关键路径。</p>
<p>测试断言质量还要靠 review。Reviewer 看到新增覆盖率 90%，要顺手看测试有没有断言业务结果。只断言“方法没抛异常”的测试，覆盖率再高也挡不住计价错误。门禁给出信号，人做判断。这个边界要写进团队规范，否则大家会把覆盖率当护身符。</p>
<h2>多模块、monorepo 的坑</h2>
<p>monorepo 里 diff 路径和覆盖率报告路径经常对不上。报告里是 <code>module-a/src/main/java/com/acme/OrderService.java</code>，diff 里是 <code>services/module-a/src/main/java/...</code>。diff-cover 算不到，增量覆盖率变成 0。解决方式有三种：在 CI 里切到模块目录执行，用 <code>--src-roots</code> 调整路径，或者用 SonarQube 统一分析。选一种，别混。</p>
<p>多模块覆盖率报告要合并。JaCoCo 有 <code>report-aggregate</code>，Maven 多模块可以生成聚合报告。合并报告时注意同名类、测试类、生成类。聚合报告里出现重复类，覆盖率会虚高或虚低。SonarQube 多模块项目要确认每个模块的 <code>sonar.coverage.jacoco.xmlReportPaths</code> 指向正确报告。路径写错，Sonar 会显示 0%，质量门禁直接失败。</p>
<p>monorepo 只跑受影响模块的测试，覆盖率报告只包含受影响模块。全量覆盖率门禁如果拿局部报告和全仓库基线比，必然失败。做法是：PR 增量覆盖率用受影响模块报告；全量覆盖率在 main 分支定时跑全量。CI 里判断“这次改了哪些模块”，再决定跑哪些测试。这个逻辑要写清楚，别让开发者以为门禁坏了。</p>
<p>GitLab CI 的覆盖率解析和 MR 门禁也有类似能力。GitLab 文档里 coverage regex 可以从 job log 提取覆盖率，配合 <code>coverage</code> 关键字显示在 MR 上。<a href="https://docs.gitlab.com/ee/ci/testing/code_coverage.html">GitLab 代码覆盖率文档</a> 用 regex 提取总覆盖率适合展示，不适合做精确增量门禁。增量门禁还是用报告文件更稳。</p>
<h2>一个可执行的团队规范模板</h2>
<p>我见过比较顺手的一套规范，写出来不复杂：</p>
<ul>
<li>PR 必须跑新增可执行行覆盖率，门槛 75%，核心模块 85%。</li>
<li>新增分支覆盖率看 SonarQube，核心模块不低于 60%，普通模块先 warning。</li>
<li>全量覆盖率在 main 分支每日跑，整体不低于基线 0.5%，低于基线发告警，不阻塞 PR。</li>
<li>生成代码、DTO、配置类排除规则放根目录 <code>coverage-excludes.yaml</code>，改动需要 review。</li>
<li>热修复豁免由 tech lead 批准，PR 里贴 issue 号，48 小时内补测试。</li>
<li>门禁失败评论必须包含未覆盖文件、行号、当前覆盖率、基线覆盖率。</li>
<li>新项目从第一天设 80%；老项目按模块逐步提高，不搞全仓库一刀切。</li>
</ul>
<p>这套规范能跑起来，靠的不是阈值多漂亮，是反馈清楚。开发者知道为什么失败、改哪里、找谁豁免。门禁变成工具，不是警察。</p>
<h2>常见问题</h2>
<p><strong>全量覆盖率 80%，PR 一行测试没加也能过，为什么？</strong> 因为总覆盖率被存量覆盖好的代码平均了。PR 门禁要看增量覆盖率，不能只看总覆盖率。总覆盖率适合做基线，不适合做单次改动的主门槛。</p>
<p><strong>增量覆盖率 100%，为什么测试还是没抓到 bug？</strong> 覆盖率只看执行，不看断言。新增代码被执行不等于业务结果被验证。关键路径补 mutation testing，review 看断言质量。</p>
<p><strong>老项目总覆盖率 30%，是不是没法上门禁？</strong> 可以上。先记录基线，PR 看增量，全量只做“不显著下降”告警。模块逐个提，先把核心域拉到 60%，再谈全局。别一上来设 80% 硬阻断。</p>
<p><strong>格式化 PR 导致增量覆盖率很低怎么办？</strong> 纯格式化不应该算可执行行变更。用工具忽略空白变化，或者把格式化提交和逻辑提交分开。CI 里识别纯格式化 PR，走单独检查。团队约定比工具更重要。</p>
<p><strong>多模块报告路径对不上，增量覆盖率 0% 怎么办？</strong> 先看报告里的文件路径和 git diff 路径是否一致。切模块目录执行、配置 <code>--src-roots</code>、用聚合报告，三种方式选一种。CI 日志打印报告路径和 diff 文件列表，排查很快。</p>
<p><strong>覆盖率门禁要不要卡分支覆盖率？</strong> 核心模块要，普通模块看情况。行覆盖 100%、分支覆盖 50% 的代码，条件组合没测全。分支覆盖在 Java、Kotlin、TypeScript 项目里更有价值，配置类和 DTO 不必强求。</p>
<h2>收尾：门禁是分层信号，不是单一数字</h2>
<p>测试覆盖率门禁的目标不是把数字刷到 100%。目标是让新增代码有基本测试保护，让存量债务可见，让发布风险可控。增量覆盖率负责 PR，全量覆盖率负责基线，分支覆盖率负责关键条件，mutation testing 负责测试有效性。每一层解决不同问题，混在一起就会互相打架。</p>
<p>工具链可以从 JaCoCo + diff-cover 开始，团队大了再上 SonarQube。阈值可以从 warning 开始，数据稳定后再阻断。排除规则、diff 基线、报告路径、豁免流程，这些“脏活”决定门禁能不能长期跑下去。覆盖率数字只是结果，工程习惯才是门禁的地基。</p>