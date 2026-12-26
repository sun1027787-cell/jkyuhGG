<h1>变异测试入门：测试有效性的验证手段</h1>
<p>去年我们做过一次事后复盘。一个运费计算的服务上线两周后出问题：会员的下单金额刚好等于 199 元时，系统免了运费，按业务规则本该照常收费。查下来代码只改了一行，<code>&gt;=</code> 写成了 <code>&gt;</code>。单元测试的覆盖率是 92%，JaCoCo 报告一片绿色，问题代码所在的每一行都被测试执行过。测试确实跑了，只是没人真的验证过 199 这个数。</p>
<p>这个故事在工程团队里几乎是标准剧本。覆盖率工具告诉你&quot;这段代码被执行了&quot;，它不会告诉你&quot;这段代码的行为被断言检验了&quot;。变异测试补的正是这个缺口，它把被测代码故意改坏，看测试能不能发现。发现不了，说明测试对这段逻辑没有话语权。</p>
<h2>覆盖率数字的安慰剂效应</h2>
<p>行覆盖率是最容易获得的测试指标，也是最容易被误读的指标。它统计的是执行路径，测量的是&quot;测试跑到了哪些语句&quot;。一句 <code>assertEquals(0, calculate(200))</code> 能让一整段方法覆盖率达到 100%，但这段测试对分支边界、负数输入、异常路径一无所知。</p>
<p>断言缺失的测试更常见。很多团队的测试长这样：调用方法，<code>assertNotNull(result)</code>，收工。这类测试证明了代码不抛异常，仅此而已。变异测试对它的评价是 0 分，因为不管你怎么改坏返回值，<code>assertNotNull</code> 都不会失败。</p>
<p>偶然正确性是另一层问题。某个测试输入刚好绕过了有 bug 的分支，或者测试之间互相&quot;救场&quot;——A 测试没抓到，B 测试因为别的副作用抓到了。整体看测试全绿，实际每个测试的可辨别力都很弱。</p>
<p>Martin Fowler 在讨论这个主题时说得直白：覆盖率回答&quot;测试执行了哪些代码&quot;，变异测试回答&quot;测试能否发现代码的变化&quot;。两者测的是完全不同的问题，一个看触达，一个看辨别力。<br>参考来源：<a href="https://martinfowler.com/bliki/MutationTesting.html">Martin Fowler: Mutation Testing</a></p>
<h2>变异测试在做什么</h2>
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
<br><a href="https://3bz.9zoytm.cn/" target="_blank">https://3bz.9zoytm.cn/</a>
<br><a href="https://2rv.7gzpoy.cn/" target="_blank">https://2rv.7gzpoy.cn/</a>
<br><a href="https://439.9zoytm.cn/" target="_blank">https://439.9zoytm.cn/</a>
<br><a href="https://2us.4xieoy.cn/" target="_blank">https://2us.4xieoy.cn/</a>
<br><a href="https://27h.9zoytm.cn/" target="_blank">https://27h.9zoytm.cn/</a>
<br><a href="https://31g.4xieoy.cn/" target="_blank">https://31g.4xieoy.cn/</a>
<br><a href="https://2y3.7gzpoy.cn/" target="_blank">https://2y3.7gzpoy.cn/</a>
<br><a href="https://46c.9zoytm.cn/" target="_blank">https://46c.9zoytm.cn/</a>
<br><a href="https://0q0.4xieoy.cn/" target="_blank">https://0q0.4xieoy.cn/</a>
<br><a href="https://2yw.9zoytm.cn/" target="_blank">https://2yw.9zoytm.cn/</a>
<br><a href="https://1bb.4xieoy.cn/" target="_blank">https://1bb.4xieoy.cn/</a>
<br><a href="https://4gx.7gzpoy.cn/" target="_blank">https://4gx.7gzpoy.cn/</a>
<br><a href="https://23x.9zoytm.cn/" target="_blank">https://23x.9zoytm.cn/</a>
<br><a href="https://2jt.4xieoy.cn/" target="_blank">https://2jt.4xieoy.cn/</a>
<br><a href="https://28t.9zoytm.cn/" target="_blank">https://28t.9zoytm.cn/</a>
<br><a href="https://10v.4xieoy.cn/" target="_blank">https://10v.4xieoy.cn/</a>
<br><a href="https://1zz.7gzpoy.cn/" target="_blank">https://1zz.7gzpoy.cn/</a>
<br><a href="https://3ud.9zoytm.cn/" target="_blank">https://3ud.9zoytm.cn/</a>
<br><a href="https://386.4xieoy.cn/" target="_blank">https://386.4xieoy.cn/</a>
<br><a href="https://3xe.7gzpoy.cn/" target="_blank">https://3xe.7gzpoy.cn/</a>
<br><a href="https://3ig.9zoytm.cn/" target="_blank">https://3ig.9zoytm.cn/</a>
<br><a href="https://3af.9zoytm.cn/" target="_blank">https://3af.9zoytm.cn/</a>
<br><a href="https://33n.4xieoy.cn/" target="_blank">https://33n.4xieoy.cn/</a>
<br><a href="https://2mr.7gzpoy.cn/" target="_blank">https://2mr.7gzpoy.cn/</a>
<br><a href="https://25q.9zoytm.cn/" target="_blank">https://25q.9zoytm.cn/</a>
<br><a href="https://1y2.4xieoy.cn/" target="_blank">https://1y2.4xieoy.cn/</a>
<br><a href="https://3n8.7gzpoy.cn/" target="_blank">https://3n8.7gzpoy.cn/</a>
<br><a href="https://2kn.9zoytm.cn/" target="_blank">https://2kn.9zoytm.cn/</a>
<br><a href="https://39w.4xieoy.cn/" target="_blank">https://39w.4xieoy.cn/</a>
<br><a href="https://2wi.9zoytm.cn/" target="_blank">https://2wi.9zoytm.cn/</a>
<br><a href="https://2ts.4xieoy.cn/" target="_blank">https://2ts.4xieoy.cn/</a>
<br><a href="https://3gn.4xieoy.cn/" target="_blank">https://3gn.4xieoy.cn/</a>
<br><a href="https://375.9zoytm.cn/" target="_blank">https://375.9zoytm.cn/</a>
<br><a href="https://3we.4xieoy.cn/" target="_blank">https://3we.4xieoy.cn/</a>
<br><a href="https://3mh.9zoytm.cn/" target="_blank">https://3mh.9zoytm.cn/</a>
<br><a href="https://2z2.9zoytm.cn/" target="_blank">https://2z2.9zoytm.cn/</a>
<br><a href="https://3ad.9zoytm.cn/" target="_blank">https://3ad.9zoytm.cn/</a>
<br><a href="https://3bb.9zoytm.cn/" target="_blank">https://3bb.9zoytm.cn/</a>
<br><a href="https://2qf.4xieoy.cn/" target="_blank">https://2qf.4xieoy.cn/</a>
<br><a href="https://2vw.7gzpoy.cn/" target="_blank">https://2vw.7gzpoy.cn/</a>
<br><a href="https://2u4.9zoytm.cn/" target="_blank">https://2u4.9zoytm.cn/</a>
<br><a href="https://3p3.4xieoy.cn/" target="_blank">https://3p3.4xieoy.cn/</a>
<br><a href="https://2n4.7gzpoy.cn/" target="_blank">https://2n4.7gzpoy.cn/</a>
<br><a href="https://3p8.9zoytm.cn/" target="_blank">https://3p8.9zoytm.cn/</a>
<br><a href="https://3jd.4xieoy.cn/" target="_blank">https://3jd.4xieoy.cn/</a>
<br><a href="https://2vd.7gzpoy.cn/" target="_blank">https://2vd.7gzpoy.cn/</a>
<br><a href="https://2e2.9zoytm.cn/" target="_blank">https://2e2.9zoytm.cn/</a>
<br><a href="https://3j3.7gzpoy.cn/" target="_blank">https://3j3.7gzpoy.cn/</a>
<br><a href="https://2zm.9zoytm.cn/" target="_blank">https://2zm.9zoytm.cn/</a>
<br><a href="https://282.9zoytm.cn/" target="_blank">https://282.9zoytm.cn/</a>
<br><a href="https://3ue.7gzpoy.cn/" target="_blank">https://3ue.7gzpoy.cn/</a>
<br><a href="https://2xz.7gzpoy.cn/" target="_blank">https://2xz.7gzpoy.cn/</a>
<br><a href="https://4hv.9zoytm.cn/" target="_blank">https://4hv.9zoytm.cn/</a>
<br><a href="https://2my.4xieoy.cn/" target="_blank">https://2my.4xieoy.cn/</a>
<br><a href="https://2mb.9zoytm.cn/" target="_blank">https://2mb.9zoytm.cn/</a>
<br><a href="https://2p2.4xieoy.cn/" target="_blank">https://2p2.4xieoy.cn/</a>
<br><a href="https://h78.7gzpoy.cn/" target="_blank">https://h78.7gzpoy.cn/</a>
<br><a href="https://24r.9zoytm.cn/" target="_blank">https://24r.9zoytm.cn/</a>
<br><a href="https://3x6.7gzpoy.cn/" target="_blank">https://3x6.7gzpoy.cn/</a>
<br><a href="https://3nv.9zoytm.cn/" target="_blank">https://3nv.9zoytm.cn/</a>
<br><a href="https://3it.4xieoy.cn/" target="_blank">https://3it.4xieoy.cn/</a>
<br><a href="https://2ps.7gzpoy.cn/" target="_blank">https://2ps.7gzpoy.cn/</a>
<br><a href="https://276.9zoytm.cn/" target="_blank">https://276.9zoytm.cn/</a>
<br><a href="https://3br.4xieoy.cn/" target="_blank">https://3br.4xieoy.cn/</a>
<br><a href="https://3i4.7gzpoy.cn/" target="_blank">https://3i4.7gzpoy.cn/</a>
<br><a href="https://3rg.9zoytm.cn/" target="_blank">https://3rg.9zoytm.cn/</a>
<br><a href="https://1l4.4xieoy.cn/" target="_blank">https://1l4.4xieoy.cn/</a>
<br><a href="https://4hu.7gzpoy.cn/" target="_blank">https://4hu.7gzpoy.cn/</a>
<br><a href="https://25f.9zoytm.cn/" target="_blank">https://25f.9zoytm.cn/</a>
<br><a href="https://2im.4xieoy.cn/" target="_blank">https://2im.4xieoy.cn/</a>
<br><a href="https://28d.7gzpoy.cn/" target="_blank">https://28d.7gzpoy.cn/</a>
<br><a href="https://3fn.9zoytm.cn/" target="_blank">https://3fn.9zoytm.cn/</a>
<br><a href="https://2ja.7gzpoy.cn/" target="_blank">https://2ja.7gzpoy.cn/</a>
<br><a href="https://2xp.9zoytm.cn/" target="_blank">https://2xp.9zoytm.cn/</a>
<br><a href="https://02u.9zoytm.cn/" target="_blank">https://02u.9zoytm.cn/</a>
<br><a href="https://2zq.4xieoy.cn/" target="_blank">https://2zq.4xieoy.cn/</a>
<br><a href="https://26n.7gzpoy.cn/" target="_blank">https://26n.7gzpoy.cn/</a>
<br><a href="https://0it.9zoytm.cn/" target="_blank">https://0it.9zoytm.cn/</a>
<br><a href="https://14r.4xieoy.cn/" target="_blank">https://14r.4xieoy.cn/</a>
<br><a href="https://273.9zoytm.cn/" target="_blank">https://273.9zoytm.cn/</a>
<br><a href="https://279.9zoytm.cn/" target="_blank">https://279.9zoytm.cn/</a>
<br><a href="https://3bg.7gzpoy.cn/" target="_blank">https://3bg.7gzpoy.cn/</a>
<br><a href="https://3gp.9zoytm.cn/" target="_blank">https://3gp.9zoytm.cn/</a>
<br><a href="https://0bo.4xieoy.cn/" target="_blank">https://0bo.4xieoy.cn/</a>
<br><a href="https://334.9zoytm.cn/" target="_blank">https://334.9zoytm.cn/</a>
<br><a href="https://2qu.4xieoy.cn/" target="_blank">https://2qu.4xieoy.cn/</a>
<br><a href="https://3cz.9zoytm.cn/" target="_blank">https://3cz.9zoytm.cn/</a>
<br><a href="https://3xb.9zoytm.cn/" target="_blank">https://3xb.9zoytm.cn/</a>
<br><a href="https://4ar.4xieoy.cn/" target="_blank">https://4ar.4xieoy.cn/</a>
<br><a href="https://3tt.9zoytm.cn/" target="_blank">https://3tt.9zoytm.cn/</a>
<br><a href="https://2xn.4xieoy.cn/" target="_blank">https://2xn.4xieoy.cn/</a>
<br><a href="https://38x.7gzpoy.cn/" target="_blank">https://38x.7gzpoy.cn/</a>
<br><a href="https://3s9.9zoytm.cn/" target="_blank">https://3s9.9zoytm.cn/</a>
<br><a href="https://2k8.4xieoy.cn/" target="_blank">https://2k8.4xieoy.cn/</a>
<br><a href="https://24e.9zoytm.cn/" target="_blank">https://24e.9zoytm.cn/</a>
<br><a href="https://2ah.4xieoy.cn/" target="_blank">https://2ah.4xieoy.cn/</a>
<br><a href="https://3ru.9zoytm.cn/" target="_blank">https://3ru.9zoytm.cn/</a>
<br><a href="https://2dt.4xieoy.cn/" target="_blank">https://2dt.4xieoy.cn/</a>
<br><a href="https://3go.4xieoy.cn/" target="_blank">https://3go.4xieoy.cn/</a>
<br><a href="https://2ur.9zoytm.cn/" target="_blank">https://2ur.9zoytm.cn/</a>
<br><a href="https://3a6.4xieoy.cn/" target="_blank">https://3a6.4xieoy.cn/</a>
<br><a href="https://25r.4xieoy.cn/" target="_blank">https://25r.4xieoy.cn/</a>
<br><a href="https://1l9.3oynmd.cn/" target="_blank">https://1l9.3oynmd.cn/</a>
<br><a href="https://293.9zoytm.cn/" target="_blank">https://293.9zoytm.cn/</a>
<br><a href="https://3kn.4xieoy.cn/" target="_blank">https://3kn.4xieoy.cn/</a>
<br><a href="https://36i.9zoytm.cn/" target="_blank">https://36i.9zoytm.cn/</a>
<br><a href="https://48p.4xieoy.cn/" target="_blank">https://48p.4xieoy.cn/</a>
<br><a href="https://070.3oynmd.cn/" target="_blank">https://070.3oynmd.cn/</a>
<br><a href="https://2qk.4xieoy.cn/" target="_blank">https://2qk.4xieoy.cn/</a><br>
<p>定义不复杂。在程序里制造一个小的、语法合法的改动，得到一个&quot;变异体&quot;（mutant）。用测试集去跑这个变异体。测试失败，变异体被&quot;杀死&quot;（killed），说明测试集能感知这个变化。测试全绿，变异体&quot;存活&quot;（survived），说明测试对此处变化无感。</p>
<p>制造改动的手法叫变异算子（mutation operator）。<code>&gt;</code> 变 <code>&gt;=</code>，<code>+</code> 变 <code>-</code>，<code>true</code> 变 <code>false</code>，删掉一次方法调用，把 <code>return x</code> 改成 <code>return null</code>。这些都是标准算子，各工具的实现略有出入。</p>
<p>变异分数（mutation score）是核心指标：<code>killed / (total - equivalent - stillborn)</code>。等价变异体是改了但行为没变的那些，无法被任何测试杀死；stillborn 是编译期就被干掉、根本跑不起来的变异体。具体口径各工具略有不同，PIT 会把超时、内存溢出、运行错误都算作 killed，因为它证明了测试集能够感受到差异。</p>
<p>这个指标有个很有意思的性质：它不依赖外部知识，完全从被测代码和测试集的交互中推导。你不需要事先知道正确实现是什么，只要有一个能变异的版本和一套测试，就能得到量化结果。它是&quot;测试质量的元测试&quot;——用代码去检验代码，用循环去检验循环。</p>
<h2>常见变异算子拆解</h2>
<p>PIT 把默认算子集分成 <code>DEFAULTS</code> 和 <code>STRONGER</code> 两档，后者更激进、覆盖面更广、误报也更多。核心算子大致是这几类：</p>
<ul>
<li>条件边界类：<code>&lt;</code> ↔ <code>&lt;=</code>，<code>&gt;</code> ↔ <code>&gt;=</code>，这是最能暴露&quot;边界没测&quot;的算子</li>
<li>条件取反：<code>==</code> ↔ <code>!=</code>，<code>if (cond)</code> → <code>if (!cond)</code></li>
<li>算术类：<code>+</code> ↔ <code>-</code>，<code>*</code> ↔ <code>/</code>，<code>%</code> 相关</li>
<li>常量替换：<code>0</code> → <code>1</code>，<code>1</code> → <code>0</code>，整数字面量 ±1</li>
<li>返回值替换：<code>return x</code> → <code>return null</code> / <code>return 0</code> / <code>return true</code></li>
<li>void 方法调用删除：整句 <code>logger.info(...)</code> 或 <code>list.add(x)</code> 被删掉</li>
<li>逻辑运算符：<code>&amp;&amp;</code> ↔ <code>||</code></li>
<li>分支删除：<code>if (cond) { ... }</code> 直接掏空</li>
</ul>
<p>拿之前的运费代码举例：</p>
<pre><code class="language-java">private static final int FREE_SHIPPING_THRESHOLD = 199_00;

public int calculate(int subtotal, boolean member, int weightInGrams) {
    if (subtotal &lt;= 0) {
        throw new IllegalArgumentException(&quot;subtotal must be positive&quot;);
    }
    if (member) {
        return MEMBER_BASE_FEE;
    }
    if (subtotal &gt;= FREE_SHIPPING_THRESHOLD) {
        return 0;
    }
    int base = 15_00;
    int overweight = weightInGrams / 500;
    return base + overweight * 1_00;
}
</code></pre>
<p>PIT 会在 <code>subtotal &gt;= FREE_SHIPPING_THRESHOLD</code> 这一行生成 <code>&gt;</code> 版本的变异体。它的测试集里有一条 <code>calculate(200_00, false, 300)</code>，期望返回 0。20000 &gt; 19900，变异和原版都返回 0，测试照过。这就是存活变异体，指向一个具体的测试缺口：没人测 199 这个精确边界。</p>
<p>同一段代码还会被生成 <code>subtotal &lt;= 0</code> → <code>&lt; 0</code> 的变异体，<code>weightInGrams / 500</code> → <code>/ 501</code> 的变异体，<code>overweight * 1_00</code> → <code>+ 1_00</code> 的变异体。每一条都对应一种&quot;改坏它的方式&quot;。测试集能覆盖多少种改坏方式，就体现了多少判别力。<br>参考来源：<a href="https://pitest.org/quickstart/mutators/">PIT Quickstart: Mutators</a></p>
<h2>等价变异体：分数永远到不了 100%</h2>
<p>有一些变异体，从语义上看和原程序完全等价，任何输入都区分不出差异。改了一行，行为一模一样。这种变异体叫等价变异体，它们无法被杀死。</p>
<p>经典例子是死代码：变异发生在不可达分支上，永远执行不到。再比如 <code>if (a) { return true; } else { return true; }</code> 里把 <code>a</code> 取反，两个分支返回的都是 true，程序行为不动。整数取绝对值时 <code>x &lt; 0 ? -x : x</code>，把 <code>&lt;</code> 改成 <code>&lt;=</code> 在 x=0 时也等价——<code>-0 == 0</code>。</p>
<p>API 契约的边界也是等价变异体的常见来源。循环写法 <code>for (int i = 0; i &lt; list.size(); i++)</code> 与 <code>for (int i = 0; i &lt;= list.size() - 1; i++)</code> 在 list 非空时完全一致，只有空列表才会分出胜负，而很多代码路径根本不会遇到空列表。</p>
<p>工程上怎么处理？三条路。标记忽略：PIT 有 <code>@SuppressMutation</code> 注解，Stryker 有 <code>// Stryker disable</code> 注释。调整阈值：把 <code>mutationThreshold</code> 定在 80 而不是 100，给等价变异体留出空间。人工复核：定期看存活的变异体列表，把确实等价的标注掉，剩下的补测试。</p>
<p>追求 100% 变异分数是一条死路。一个中等规模的服务有几百个方法，生成的变异体动辄数万个，等价变异体占 2%–5% 是常态。这个数字来自 Jia 和 Harman 在 2011 年做的综述，他们统计了多个研究后给出的范围。<br>参考来源：<a href="https://ieeexplore.ieee.org/document/5666969">An Analysis and Survey of the Development of Mutation Testing</a></p>
<p>还有一个常被忽略的细节：变异分数和测试集大小不是单调关系。加五条重复测试不会提升分数，加一条精准的边界断言可能让分数跳十几个点。这恰恰是它的价值——它奖励&quot;有效测试&quot;而不是&quot;更多测试&quot;。</p>
<h2>动手：Maven 项目接入 PIT</h2>
<p>PIT 是 Java 生态里最成熟的变异测试工具，Maven 插件版本 1.15.0 起配置相当稳定。先配 pom.xml：</p>
<pre><code class="language-xml">&lt;plugin&gt;
  &lt;groupId&gt;org.pitest&lt;/groupId&gt;
  &lt;artifactId&gt;pitest-maven&lt;/artifactId&gt;
  &lt;version&gt;1.15.0&lt;/version&gt;
  &lt;configuration&gt;
    &lt;targetClasses&gt;
      &lt;param&gt;com.example.shipping.*&lt;/param&gt;
    &lt;/targetClasses&gt;
    &lt;targetTests&gt;
      &lt;param&gt;com.example.shipping.*&lt;/param&gt;
    &lt;/targetTests&gt;
    &lt;mutators&gt;
      &lt;mutator&gt;DEFAULTS&lt;/mutator&gt;
    &lt;/mutators&gt;
    &lt;mutationThreshold&gt;75&lt;/mutationThreshold&gt;
    &lt;coverageThreshold&gt;80&lt;/coverageThreshold&gt;
    &lt;outputFormats&gt;
      &lt;outputFormat&gt;HTML&lt;/outputFormat&gt;
      &lt;outputFormat&gt;XML&lt;/outputFormat&gt;
    &lt;/outputFormats&gt;
    &lt;timestampedReports&gt;false&lt;/timestampedReports&gt;
  &lt;/configuration&gt;
&lt;/plugin&gt;
</code></pre>
<p><code>targetClasses</code> 和 <code>targetTests</code> 一定要写，否则 PIT 会默认扫整个 classpath，包括测试框架自己的类，跑起来又慢又乱。第一次上手的项目建议先用窄范围，跑通再往外扩。</p>
<p>跑起来：</p>
<pre><code class="language-bash">mvn test-compile org.pitest:pitest-maven:mutationCoverage
</code></pre>
<p><code>mutationThreshold</code> 和 <code>coverageThreshold</code> 是两个门禁。前者是变异分数下限，后者是被变异代码的行覆盖率下限。低于阈值构建失败，可以拿去挡 PR。</p>
<h2>看报告：红色行就是测试缺口</h2>
<p>PIT 的报告生成在 <code>target/pit-reports/index.html</code>。打开是一个按包分组的列表，显示每个类的变异分数。点进去是源码视图，每一行旁边有标记：绿色表示变异体全被杀死，红色表示有存活的，黄色表示部分存活。</p>
<p>点开某个红色行，能看到具体哪个变异体存活、被哪些测试覆盖过、以及&quot;应该由哪些测试杀死它&quot;的提示。这个提示很关键——它显示该行被哪些测试跑到过，你立刻知道是&quot;这些测试断言不够&quot;还是&quot;这行压根没人跑到&quot;。</p>
<p>拿上面的运费代码，初始测试集长这样：</p>
<pre><code class="language-java">class ShippingFeeCalculatorTest {

    private final ShippingFeeCalculator calculator = new ShippingFeeCalculator();

    @Test
    void 非会员满额免运费() {
        assertEquals(0, calculator.calculate(250_00, false, 300));
    }

    @Test
    void 会员收固定运费() {
        assertEquals(12_00, calculator.calculate(300_00, true, 2000));
    }

    @Test
    void 非会员未满额收基础运费() {
        assertEquals(15_00, calculator.calculate(100_00, false, 300));
    }

    @Test
    void 零金额抛异常() {
        assertThrows(IllegalArgumentException.class,
            () -&gt; calculator.calculate(0, false, 100));
    }
}
</code></pre>
<p>跑完看到红色行在 <code>subtotal &gt;= FREE_SHIPPING_THRESHOLD</code>，存活变异体是 <code>&gt;</code>。补两条边界测试：</p>
<pre><code class="language-java">@Test
void 恰好满额免运费() {
    assertEquals(0, calculator.calculate(199_00, false, 300));
}

@Test
void 差一分不免费() {
    assertEquals(15_00, calculator.calculate(198_99, false, 300));
}
</code></pre>
<p>再跑，红色变绿。同一份代码，覆盖率从 92% 到 92%，变异分数从 78% 涨到 91%。这个进步是覆盖率报告完全体现不出来的。<br>参考来源：<a href="https://pitest.org/quickstart/maven/">PIT Maven 快速上手</a></p>
<h2>JavaScript 生态：Stryker</h2>
<p>前端这边 Stryker 是事实标准，对 Jest、Vitest、Mocha、Karma 都有支持。初始化：</p>
<pre><code class="language-bash">npx stryker init
</code></pre>
<p>交互式向导会问测试框架、报告器、被测范围，生成 <code>stryker.conf.json</code>。手写的话大概长这样：</p>
<pre><code class="language-json">{
  &quot;$schema&quot;: &quot;./node_modules/@stryker-mutator/core/schema/stryker-schema.json&quot;,
  &quot;packageManager&quot;: &quot;npm&quot;,
  &quot;testRunner&quot;: &quot;vitest&quot;,
  &quot;coverageAnalysis&quot;: &quot;perTest&quot;,
  &quot;mutate&quot;: [&quot;src//*.ts&quot;, &quot;!src//*.spec.ts&quot;],
  &quot;reporters&quot;: [&quot;html&quot;, &quot;clear-text&quot;, &quot;progress&quot;],
  &quot;thresholds&quot;: { &quot;high&quot;: 85, &quot;low&quot;: 70, &quot;break&quot;: 60 }
}
</code></pre>
<p><code>coverageAnalysis: &quot;perTest&quot;</code> 是个性能开关，它让 Stryker 只跑覆盖了被变异行的那些测试，而不是全量。对中型前端项目，这一项能把运行时间砍掉一半以上。</p>
<p><code>thresholds</code> 三段含义：high 是&quot;优秀&quot;的水位线，low 是&quot;及格&quot;，break 是构建失败的硬门槛。低于 break 直接让 CI 红掉，卡在 low 和 high 之间只是警告。</p>
<p>被变异的代码：</p>
<pre><code class="language-ts">export function calculateShipping(
  subtotal: number,
  isMember: boolean,
  weightInGrams: number
): number {
  if (subtotal &lt;= 0) throw new Error('subtotal must be positive');
  if (isMember) return 12_00;
  if (subtotal &gt;= 199_00) return 0;
  return 15_00 + Math.floor(weightInGrams / 500) * 1_00;
}
</code></pre>
<p>Stryker 会在 <code>Math.floor</code>、<code>&gt;=</code>、<code>&lt;=</code>、常量、<code>if</code> 分支上生成变异。报告输出到 <code>reports/mutation/index.html</code>，界面和 PIT 类似，按文件树展开，每个文件标出分数，红色/黄色/绿色区分。</p>
<p>Stryker 还有一批增量特性：<code>--incremental</code> 模式会只重跑上次被改动文件相关的变异体，状态存在 <code>reports/stryker-incremental.json</code>。日常开发用它，全量扫描留给夜间。<br>参考来源：<a href="https://stryker-mutator.io/docs/stryker-js/introduction/">StrykerJS 官方文档</a></p>
<h2>Python 那边：mutmut 和 cosmic-ray</h2>
<p>Python 生态有两个常用选择。mutmut 上手简单：</p>
<pre><code class="language-bash">pip install mutmut
mutmut run
mutmut results
mutmut show &lt;mutant-id&gt;
</code></pre>
<p>配置写在 <code>setup.cfg</code>：</p>
<pre><code class="language-ini">[mutmut]
paths_to_mutate = src/
tests_dir = tests/
runner = pytest -x -q
</code></pre>
<p><code>mutmut show</code> 会打印出那个变异体对应的代码 diff，你可以对照看是哪种改动活下来了。mutmut 的短板是刷新整个工作区做变异，大项目跑一次很慢，配合 <code>-x</code>（遇到第一个失败就停）会好一些。</p>
<p>cosmic-ray 更偏向可编排、可分布式的场景，配置用 TOML：</p>
<pre><code class="language-toml">[cosmic-ray]
module-path = &quot;src/shipping.py&quot;
timeout = 10.0
excluded-modules = [&quot;src/__init__.py&quot;]

[cosmic-ray.execution-engine]
name = &quot;local&quot;

[cosmic-ray.filters.spor-filter]
</code></pre>
<p>标准流程是 <code>cosmic-ray init</code>、<code>cosmic-ray exec</code>、<code>cr-report</code> 三步。它把结果写进 SQLite，方便后续做统计分析，也支持把任务分发到多台机器。代价是配置麻烦，学习曲线比 mutmut 陡。<br>参考来源：<a href="https://github.com/boxed/mutmut">mutmut 项目仓库</a>、<a href="https://github.com/sixty-north/cosmic-ray">cosmic-ray 项目仓库</a></p>
<h2>塞进 CI：怎么让它不成为拖累</h2>
<p>变异测试最大的现实阻力是慢。每个变异体都要跑一遍测试子集，一个 500 行的类很容易生成 200 个变异体，测试集每轮 30 秒，串行就是 100 分钟。没人会把这玩意儿放进每次提交的流水线。</p>
<p>成熟的接法是分层：</p>
<table>
<thead>
<tr>
<th>频率</th>
<th>范围</th>
<th>目标</th>
</tr>
</thead>
<tbody>
<tr>
<td>每次 PR</td>
<td>仅变更文件 + 增量历史</td>
<td>快速反馈，不退步</td>
</tr>
<tr>
<td>每日夜间</td>
<td>核心模块全量</td>
<td>追踪趋势</td>
</tr>
<tr>
<td>每两周</td>
<td>全仓库全量</td>
<td>发现长期衰败</td>
</tr>
</tbody>
</table>
<p>技术手段上，PIT 的 <code>withHistory</code> 是关键：</p>
<pre><code class="language-bash">mvn org.pitest:pitest-maven:mutationCoverage -DwithHistory
</code></pre>
<p>它把上次执行的覆盖信息写入 <code>target/pit-history/history.bin</code>，下次跑只重新评估受影响的变异体。这个&quot;受影响&quot;的判断用的是覆盖率数据——如果某变异体对应的测试上次跑过且结果一致，就跳过。实际收益在持续集成的场景下相当明显。</p>
<p>另一个技巧是 <code>threads</code> 配置。PIT 默认用 CPU 核数做并行，机器 8 核就开 8 线程，但测试集本身如果也起线程池就会互相抢资源，反而更慢。经验值是 <code>threads = max(1, cores / 2)</code>。</p>
<p>Stryker 侧对应用 <code>--incremental</code> 和 <code>--incrementalFile</code>，行为逻辑一致。加上 <code>concurrency</code> 参数控制并发数。<br>参考来源：<a href="https://pitest.org/quickstart/maven/">PIT 增量分析文档</a></p>
<h2>几个踩过的坑</h2>
<p><strong>不稳定测试污染结果。</strong> 一个 flaky 测试会让原本被正确杀死变异的测试变成&quot;运行错误&quot;，PIT 会把这类结果算作 killed，看起来分数涨了，实际是测试集有噪声。变异测试跑之前应该先确认测试集本身稳定，或者把这类测试从 <code>targetTests</code> 排除掉。</p>
<p><strong>等价变异体导致的假警报。</strong> 报告上一堆红色，人工看半天发现全是等价变异。这种情况通常说明被测代码的 API 设计有问题——把逻辑拆成可观测的小单元，让等价变异体变少。一个只返回 void 且不产生可观测副作用的方法，会生成大量无法被杀死的变异体。</p>
<p><strong>断言太宽。</strong> <code>assertTrue(result &gt; 0)</code> 能杀死&quot;返回 null&quot;的变异体，杀不死&quot;返回值被减小了 1&quot;的变异体。PIT 对返回值的变异会很细致，常量 ±1、运算翻转都会触发，宽断言天然抓不住。这类问题在报告里的表现是&quot;大量存活的算术类变异体&quot;。</p>
<p><strong>只对业务核心做变异。</strong> DTO、getter、配置类、生成的代码，这些地方的变异体基本是噪声。<code>targetClasses</code> 里把它们排除掉，工具跑得快一倍，结果也更聚焦。PIT 的 <code>excludedClasses</code> 和 Stryker 的 <code>mutate</code> 否定模式都是干这个的。</p>
<p><strong>接口默认实现隐藏逻辑。</strong> 一些框架的自动生成代码、注解处理器产物、Lombok 生成的 getter/setter 会凭空增加几千个变异体。它们往往无法被杀死，纯粹拉低分数。排除它们不是作弊，是让数字反映真实代码质量。</p>
<h2>它测的不是代码，是测试</h2>
<p>变异测试有一个反直觉的地方：它不告诉你代码有 bug，它告诉你&quot;如果你的代码有这种 bug，你的测试抓不到&quot;。这是对测试集本身的一次审计。</p>
<p>对照代码审查就更容易理解。代码审查检查的是人写的代码有没有硬伤，变异测试检查的是测试代码有没有硬伤。两者都不负责证明&quot;实现正确&quot;，都只负责找出可疑点。</p>
<p>Just 等人在 2014 年做过一次实证研究，比较手工构造的变异体和真实故障在测试中的表现。结论是两者在被测试发现的概率上大体相似，但单个变异体不能完全替代真实故障做精确预测。换句话说，变异分数是个统计学意义上的质量信号，不是一个可以机械执行的判决。<br>参考来源：<a href="https://dl.acm.org/doi/10.1145/2635868.2635929">Are Mutants a Valid Substitute for Real Faults in Software Testing?</a></p>
<p>一个实践上的推论：别把变异分数当 KPI。它一旦被当成绩，团队会去做&quot;针对性优化&quot;——删掉难测的代码、给变异体加 ignore 注释、写一堆只为了杀变异体的空测试。这跟覆盖率被当成 KPI 之后出现的问题一模一样，只是手段更高级一点。</p>
<h2>与属性测试、模糊测试的对照</h2>
<p>三者都能提升测试有效性，路径不同。</p>
<p>变异测试在代码侧操作，改的是被测程序，观察的是测试集的反应。它需要一个完整测试集作为评估对象，产出的是一个质量分数和一份缺口清单。</p>
<p>属性测试（property-based testing）在测试侧操作，写的是&quot;对任意输入都应成立的断言&quot;（sort 之后数组长度不变、单调性、逆运算）。它和变异测试是天然搭档——属性测试的断言通常很严格，能杀死大量变异体。国际上有不少研究拿 QuickCheck、Hypothesis 这类工具做对照实验，结论一致：属性断言比示例断言的变异杀死率高得多。</p>
<p>模糊测试（fuzzing）在输入侧操作，随机或半随机生成输入，观察是否崩溃、是否违反内部不变量。它擅长找内存错误、解析器崩溃、除零这类输入触发的异常。对业务逻辑的正确性问题，帮助有限。</p>
<p>三者互补。业务逻辑用变异测试查测试质量，纯函数用属性测试拉高断言强度，解析器和边界密集的代码用模糊测试兜底。<br>参考来源：<a href="https://en.wikipedia.org/wiki/Mutation_testing">Wikipedia: Mutation testing</a></p>
<h2>常见疑问</h2>
<p><strong>变异测试能替代覆盖率吗？</strong> 不能。覆盖率高是变异分数高的前提，反过来不成立。两个都看，覆盖率作为低标准筛选，变异分数作为高质量水位。</p>
<p><strong>项目大，全量跑一次要几个小时，怎么办？</strong> 先做范围切分。把代码按业务重要度分三档，只对核心档做变异，外围档用常规覆盖率兜着。再上增量分析。最后，别加新功能的时候跑，改完一批代码之后再跑。</p>
<p><strong>为什么我的变异分数忽高忽低？</strong> 大概率是测试集里有 flaky 测试，或者被变异的代码有依赖外部状态的路径（时间、随机数、数据库）。用 <code>avoidCallsTo</code> 把不相关调用屏蔽掉，或者把这些测试隔离到单独的测试集。</p>
<p><strong>要不要在本地跑？</strong> 自己写的新逻辑可以跑一下，只针对那一个类。<code>mvn org.pitest:pitest-maven:mutationCoverage -DtargetClasses=com.example.foo.*</code>，几秒钟的事。那种体验比等 CI 报告好得多，也会让你写测试的时候主动想着&quot;这个断言行不行&quot;。</p>
<p><strong>覆盖率已经 100% 了，变异分数才 60%，是我代码有问题吗？</strong> 通常是测试的断言太宽松。把断言从 <code>assertNotNull</code> 改成具体的值匹配、状态匹配，分数会涨得很快。这种情况恰恰是变异测试最有价值的地方——它告诉你测试写了一半就收手了。</p>
<p><strong>PIT 和 Stryker 之外还有什么？</strong> 语言绑定很多。.NET 用 Stryker.NET，Ruby 有 mutant，PHP 有 Infection，Go 有 go-mutesting，Rust 有 cargo-mutants。思路都一样，差异在生态成熟度和报告能力上。</p>
<h2>收尾</h2>
<p>回到那个运费计算的服务。如果团队在合并代码之前跑一遍 PIT，看到 <code>subtotal &gt;= FREE_SHIPPING_THRESHOLD</code> 那一行飘着红色，再看看变异体是 <code>&gt;</code>，这个 bug 根本出不了代码库。它不需要多复杂的工具链，一条 Maven 命令的事。</p>
<p>变异测试的成本是真实的：跑得慢，报告要看，等价变异体要人工判断。收益也是真实的：它把&quot;我的测试到底有没有用&quot;这个模糊问题，变成了一个可量化、可追踪、能卡在流水线上的数字。</p>
<p>从一个小目标开始比较现实：挑一个文件，跑一次，看存活的变异体列表。那份列表上的每一条，都是一个你原本以为被测试覆盖、实际上没有的分支。看完之后，你对自家测试集的理解会比之前深很多。</p>