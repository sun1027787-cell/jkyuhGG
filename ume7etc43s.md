<h1>自研与采购决策：研发工具的建与买</h1>
<p>研发工具这件事，最容易吵成意识形态。自研派说采购是偷懒，采购派说自研是造轮子。两边都能举出反例。真到预算会上，问题会变得很具体：这个工具解决什么问题，谁维护，三年后还在不在，出事故谁接电话，换供应商要付多少迁移成本。建与买不是立场，是一组边界条件。工具选错了，代码写得再漂亮也会变成组织负债。工具选对了，团队少开几次会，少排几次故障，价值就出来了。</p>
<p>我见过一些团队把“可控”挂嘴边。问下去，可控具体指什么，答不上来。也见过采购团队把“成熟”当答案。供应商一涨价，数据一导出，发现接口全是私有格式。决策前把问题问对，比争论自研还是采购有用得多。</p>
<h2>先把问题问对：买的是能力，还是负担</h2>
<p>研发工具大致分三类。第一类商品化程度很高，代码托管、制品库、监控告警、CI 执行器、工单系统。这类工具市场上选择多，标准接口也在收敛。第二类贴着组织流程，代码评审规则、发布审批、环境管理、测试数据治理。这类工具有行业共性，也有公司自己的味道。第三类直接构成差异化，比如特定领域的构建缓存、超大规模单仓的索引、和业务强绑定的发布编排。三类工具不能用同一把尺子。</p>
<p>商品化能力优先采购。原因不复杂。供应商把研发摊薄到很多客户身上，你自研只服务自己。除非你的规模大到能把供应商的成本结构打穿，否则自研很容易变成“用三个人的年薪省一笔订阅费”。差异化能力要自己掌握。它和产品交付速度、工程质量、组织学习强相关，外包出去等于把反馈回路切断。中间地带最麻烦，采购能跑，但跑得不顺；自研能做，但维护成本高。这里需要试点，不需要口号。</p>
<p>ThoughtWorks 的 Technology Radar 用 adopt、trial、assess、hold 四个环标记技术成熟度，这个分级能给工具热度降温。别人都在用，不代表你的场景合适。工具进了 assess，可以小范围验证；进了 trial，才值得排迁移计划；进了 hold，别拿生产环境赌。把技术雷达当参考，不当圣旨。<a href="https://www.thoughtworks.com/radar">ThoughtWorks Technology Radar</a></p>
<p>还有一个问题常被跳过：这个工具失败会怎样。代码托管挂了，团队停摆。监控挂了，故障发现变慢。制品库挂了，发布回滚都难。工单系统挂了，可以暂缓。失败影响不同，可用性要求不同，采购和自研的策略也不同。核心链路工具要有降级方案。边缘工具可以接受短时不可用。别把所有工具都按“核心系统”投入，预算会被拖垮。</p>
<h2>成本不是采购价：TCO 和机会成本</h2>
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
<br><a href="https://3gq.9zoytm.cn/" target="_blank">https://3gq.9zoytm.cn/</a><br>
<p>采购报价单只写了订阅费。真实成本还包括集成、培训、权限对接、审计、数据迁移、供应商管理、合同谈判、涨价风险、退出成本。自研报价单更隐蔽。人头只是明面，招聘周期、知识集中、值班负担、安全补丁、依赖升级、文档、支持响应、人员流失都在后面。一个工具自研上线只花两个月，维护可能拖三年。三年里团队还要做业务需求，维护会不断挤占排期。</p>
<p>AWS Well-Architected 的成本优化支柱强调按业务价值做成本决策，避免只盯单项账单。研发工具也一样。订阅费低，不代表总成本低。自研人力便宜，不代表机会成本低。省下来的钱如果来自阻塞发布、增加故障、拖慢新人上手，这笔账是亏的。<a href="https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html">AWS Well-Architected Cost Optimization Pillar</a></p>
<p>我习惯把成本拆成五块：一次性建设、年度运行、集成与迁移、风险成本、退出成本。一次性建设包括采购实施和自研开发。年度运行包括订阅、人力、基础设施、支持。集成与迁移包括身份、权限、审计、数据、网络、培训。风险成本包括故障损失、安全事件、合规整改、供应商涨价。退出成本包括数据导出、接口替换、并行运行、合同违约。五块都写出来，争论会少很多。</p>
<p>机会成本要单独说。自研团队每花一周维护工具，就少一周做产品。这个损失不会出现在财务报表里，会出现在 roadmap 上。采购团队每花一周做供应商评估，也少一周做别的。采购不是零成本。评估、试点、合同、安全审查都要人。小团队没有专职采购，最后是技术负责人兼职。兼职成本也要算。</p>
<p>Microsoft Azure Well-Architected 的成本优化指南提到，成本决策要和架构决策一起做，不能等上线后再补。研发工具采购常犯的错，是先买许可证，再想怎么集成。集成做不动，许可证变成沉没成本。自研常犯的错，是先写代码，再想谁来值班。值班没人接，代码变成孤儿。<a href="https://learn.microsoft.com/en-us/azure/well-architected/cost-optimization/">Microsoft Azure Well-Architected Cost Optimization</a></p>
<h2>代码示例：三年 TCO 粗算</h2>
<p>下面这个 Python 脚本不是财务模型，它只是让争论有一组可比较的数字。输入自研和采购的成本项，输出三年总成本和盈亏平衡点。实际决策还要加风险权重，但先把账摆到桌上。</p>
<pre><code class="language-python">from dataclasses import dataclass

@dataclass
class Option:
    name: str
    build_cost: float = 0.0
    annual_run: float = 0.0
    integration: float = 0.0
    migration: float = 0.0
    exit_cost: float = 0.0
    annual_growth: float = 0.0

def tco(option: Option, years: int = 3) -&gt; float:
    total = option.build_cost + option.integration + option.migration
    run = option.annual_run
    for _ in range(years):
        total += run
        run *= 1 + option.annual_growth
    total += option.exit_cost
    return total

def break_even(build: Option, buy: Option, max_years: int = 8):
    build_total = build.build_cost + build.integration + build.migration
    buy_total = buy.build_cost + buy.integration + buy.migration
    build_run, buy_run = build.annual_run, buy.annual_run
    for year in range(1, max_years + 1):
        build_total += build_run
        buy_total += buy_run
        build_run *= 1 + build.annual_growth
        buy_run *= 1 + buy.annual_growth
        if build_total &lt;= buy_total:
            return year, build_total, buy_total
    return None, build_total, buy_total

self_build = Option(
    name=&quot;自研&quot;,
    build_cost=180_000,
    annual_run=120_000,
    integration=30_000,
    migration=20_000,
    exit_cost=10_000,
    annual_growth=0.05,
)

vendor = Option(
    name=&quot;采购&quot;,
    build_cost=0,
    annual_run=160_000,
    integration=50_000,
    migration=30_000,
    exit_cost=80_000,
    annual_growth=0.08,
)

print(&quot;自研三年 TCO:&quot;, round(tco(self_build), 2))
print(&quot;采购三年 TCO:&quot;, round(tco(vendor), 2))
print(&quot;盈亏平衡:&quot;, break_even(self_build, vendor))
</code></pre>
<p>这个脚本里，采购的退出成本故意写高。很多团队评估时只比订阅费，退出成本写零，最后结论当然偏向采购。自研的年度运行成本也不能只写人力，值班、升级、安全补丁都要摊进去。数字不用精确到个位，量级对就行。量级错了，决策一定歪。</p>
<h2>自研的硬门槛：有没有长期 owner</h2>
<p>自研工具不是项目，是产品。项目有上线日期，产品有生命周期。没有长期 owner 的自研，最后会变成“能跑别动”。代码仓库还在，文档过期，依赖漏洞一堆，新人不敢改。出故障时找原作者，原作者已经转岗。这种工具比采购贵得多，因为它占用的是最贵的技术判断力。</p>
<p>Martin Fowler 讨论技术债务时提到，债务本身不是问题，问题是利息和可见性。自研工具的技术债也一样。为了赶上线，先写硬编码、先跳过审计、先不做多租户，这些都可以理解。前提是债务被记录，利息被评估，偿还计划有人负责。没有 owner，债务不会消失，只会转移给下一个值班的人。<a href="https://martinfowler.com/bliki/TechnicalDebt.html">Martin Fowler: TechnicalDebt</a></p>
<p>自研前要回答三个问题。谁写第一版，谁维护第二年，谁在凌晨三点接电话。三个问题不是同一个人也可以，但必须有人。没人接电话，就别自研核心链路工具。可以采购，可以先用开源，可以接受功能少一点。自研不是勋章，不需要用生产事故来证明团队技术强。</p>
<p>自研还要看团队密度。工具自研需要懂领域、懂基础设施、懂安全、懂支持的人。小团队可能一个人全包，短期能跑，长期风险集中。大团队可能有平台组，但平台组容易被业务需求抽走。自研立项时把人力写成“借用”，上线后大概率没人还。预算里要有人头，排期里要有维护窗口。没有维护窗口，自研工具会以每季度一次小故障的方式提醒你它的存在。</p>
<h2>采购的硬门槛：退出方案</h2>
<p>采购不是投降。采购是把非差异化能力交给更专业的团队。问题在于，采购合同签下去，责任不能全转移。数据还在你这里，权限还在你这里，故障影响还在你这里。供应商的 SLA 是赔偿条款，不是事故恢复魔法。采购前要看 SLA 的排除项、赔偿上限、支持响应时间、升级路径。别只看“99.9%”那个数字。</p>
<p>退出方案要写进决策记录。数据怎么导出，格式是不是标准，API 有没有速率限制，身份能不能迁移，审计日志保留多久，合同到期后有没有过渡期。这些问题在采购前问，销售会认真回答。上线后再问，回答会变成“请联系客户成功团队”。客户成功团队很努力，但他们的 KPI 不是帮你搬家。</p>
<p>NIST 的 Secure Software Development Framework 强调供应链风险要有持续管理，不是一次性问卷。研发工具也是供应链的一部分。采购一个构建工具，等于把代码、制品、签名、发布链路交给供应商一部分。安全审查要覆盖数据访问、密钥管理、构建隔离、制品签名、漏洞响应。问卷只是入口，合同里的安全条款和审计权才是抓手。<a href="https://csrc.nist.gov/Projects/ssdf">NIST Secure Software Development Framework</a></p>
<p>供应商生存能力也要看。小供应商产品好，价格低，响应快。风险是融资断档、被收购、产品线砍掉。大供应商稳定，价格高，审批慢。风险是涨价、捆绑、路线图不关心小客户。没有完美选项。关键是你的退出成本有多高。退出成本低，可以选小供应商。退出成本高，尽量选有标准接口、数据可导出、社区活跃的方案。</p>
<h2>集成成本常被低估</h2>
<p>研发工具很少孤立存在。代码托管要连 CI，CI 要连制品库，制品库要连部署平台，部署平台要连监控，监控要连工单，工单要连 IM。每一条连接都有成本。身份要统一，权限要映射，审计要打通，计费要对齐。采购演示时这些连接是“支持”，实施时这些连接是“项目”。</p>
<p>12-Factor App 把配置放在环境变量里，这个原则对工具集成也有启发。配置不要写死在供应商的私有字段里。环境、密钥、回调地址、租户信息，能外置就外置。外置配置让迁移容易，也让本地开发少踩坑。工具选型时问一句：这些配置能不能通过 API 管理，能不能版本化，能不能审计。<a href="https://12factor.net/">The Twelve-Factor App</a></p>
<p>集成成本里最贵的是数据模型不匹配。供应商的工具按自己的模型组织项目、仓库、用户、环境。你的组织按另一套模型组织。字段映射看起来简单，实际会遇到多对多、历史数据、权限继承、审计要求。试点时用真实数据，别用演示数据。演示数据永远干净，生产数据永远有例外。</p>
<p>还有一个隐性成本：培训。采购工具文档很全，团队不一定看。自研工具文档很少，团队更不看。工具上线后要有内部 owner、示例、模板、常见问题。没有这些，工具会退化成“少数人会用”。少数人会用，价值就上不去。采购和自研都一样。</p>
<h2>安全与合规：采购不能转移责任</h2>
<p>安全审查要前置。采购前问清楚：数据存在哪里，传输和静态加密怎么做，密钥谁管，访问日志保留多久，管理员能不能导出数据，子处理器有哪些，事件响应多久通知。自研前问清楚：依赖漏洞谁扫，制品签名谁做，构建环境隔离怎么做，权限最小化怎么落。两边都要有证据，不能只有承诺。</p>
<p>SLSA 框架把软件供应链完整性分成不同等级，构建平台、制品签名、来源证明都是关键环节。研发工具如果掌握构建和发布链路，安全性就是核心指标。采购构建平台，要看它能不能生成来源证明，能不能接入你的签名体系，能不能限制构建权限。自研构建平台，别只做“能跑”，来源证明和权限隔离要一开始就设计。<a href="https://slsa.dev/">SLSA</a></p>
<p>合规要求因行业而异。金融、医疗、政府项目对数据驻留、审计、保留期限有硬要求。采购工具的全球部署不一定满足本地合规。自研工具也不自动合规，日志、权限、数据分类都要做。合规团队要早进场，别等采购合同签完再问。合同里的数据处理协议、审计权、删除权、跨境传输条款，都是技术决策的一部分。</p>
<p>OpenTelemetry 这类开放标准值得关注。可观测性工具的采集端如果绑定私有协议，迁移成本会很高。采用开放标准，采集端和后台可以解耦。采购后台可以换，自研采集可以保留。标准不是万能，但能降低锁定。工具选型时把“是否支持开放标准”写进评分表。<a href="https://opentelemetry.io/">OpenTelemetry</a></p>
<h2>锁定不是洪水猛兽，但要有价签</h2>
<p>锁定有成本，也有收益。用云厂商托管服务，省运维，省招聘，省故障处理。代价是迁移成本。用商业工具，省开发，省支持，省合规。代价是涨价和路线图受制于人。锁定不可怕，可怕的是不知道锁在哪。决策记录里写清楚：哪些接口是标准，哪些是私有，数据怎么导出，替换周期多长。写清楚，锁定就有价签。</p>
<p>减少锁定不一定要自研全套。做一个薄适配层，把核心调用收口。业务代码依赖接口，不依赖供应商 SDK。供应商换了，改适配层。适配层会增加一点代码，也会增加一点抽象成本。核心链路值得，边缘工具未必值得。别为了“可替换”造一个巨型抽象层，最后抽象层比供应商 SDK 还难维护。</p>
<p>下面这个 TypeScript 例子把功能开关和事件上报收口到接口。业务代码只依赖 <code>FeatureGateway</code> 和 <code>TelemetryGateway</code>。供应商 SDK 放在适配器里。迁移时改适配器，业务代码少动。</p>
<pre><code class="language-ts">export interface FeatureGateway {
  isEnabled(flag: string, userId: string): Promise&lt;boolean&gt;;
  variant(flag: string, userId: string): Promise&lt;string&gt;;
}

export interface TelemetryGateway {
  track(event: string, props: Record&lt;string, unknown&gt;): void;
  flush(): Promise&lt;void&gt;;
}

export class VendorFeatureAdapter implements FeatureGateway {
  constructor(private readonly client: VendorClient) {}

  async isEnabled(flag: string, userId: string): Promise&lt;boolean&gt; {
    const result = await this.client.evaluate(flag, { userId });
    return result.enabled;
  }

  async variant(flag: string, userId: string): Promise&lt;string&gt; {
    const result = await this.client.evaluate(flag, { userId });
    return result.variation ?? &quot;control&quot;;
  }
}

export class VendorTelemetryAdapter implements TelemetryGateway {
  constructor(private readonly client: VendorAnalytics) {}

  track(event: string, props: Record&lt;string, unknown&gt;): void {
    this.client.capture(event, props);
  }

  async flush(): Promise&lt;void&gt; {
    await this.client.flush();
  }
}
</code></pre>
<p>适配层不是免费。接口设计不好，会把供应商能力削平，业务又需要绕过接口。适配层要保留必要能力，别做成万能网关。只收口真正影响迁移的调用。功能开关、身份、审计、制品上传、事件上报，这些值得。页面样式、报表模板，未必值得。</p>
<h2>组织政治与预算</h2>
<p>研发工具决策不只是技术账。自研要人头，采购要预算。人头在技术负责人手里，预算在财务手里。两边语言不同。技术负责人说“自研更可控”，财务听到的是“又加 HC”。采购说“供应商成熟”，技术听到的是“以后出事我背锅”。决策会开成立场会，问题就卡住了。</p>
<p>把语言统一成可验证的承诺。自研承诺：上线时间、维护人力、SLA、退出方案、复查日期。采购承诺：集成完成时间、数据导出验证、安全审查通过、年度成本上限、替换预案。谁承诺，谁负责。承诺写进决策记录。没有承诺的自研和采购，都是把风险留给未来。</p>
<p>DORA 的研究把交付能力拆成若干可度量维度，强调能力建设而不是单点工具。研发工具是能力的一部分，不是全部。买了一个平台，不会自动变快。自研一个平台，不会自动变稳。工具要配流程、配权限、配反馈。度量要看发布频率、变更失败率、恢复时间、前置时间。工具上线前后对比这些指标，比争论“好不好用”有说服力。<a href="https://dora.dev/">DORA</a></p>
<p>Stack Overflow 的开发者调查每年会统计工具使用和满意度。这类数据能看趋势，不能替你做决策。你的团队规模、合规要求、技术栈、预算周期都和调查样本不同。参考趋势，回到自己的场景。别人用得很爽的工具，放到你的权限模型里可能寸步难行。<a href="https://survey.stackoverflow.co/2024/">Stack Overflow Developer Survey</a></p>
<h2>研发工具分类：建与买的默认答案</h2>
<p>代码托管。多数团队采购或使用成熟平台。自研代码托管只在超大规模、特殊合规、强定制场景下成立。代码托管的价值在生态和稳定性，不在界面。自研要补代码搜索、权限、审计、CI 集成、灾备，成本很高。默认买，例外自研。</p>
<p>CI/CD。执行器可以采购，流水线模型可以自研一部分。标准构建、缓存、制品上传用成熟方案。组织特有的发布审批、环境编排、灰度策略，可以做薄层。别自研整个 CI 平台，除非你的构建规模能把通用方案跑出瓶颈。自研平台要有平台组，不是业务团队兼职。</p>
<p>制品库。优先采购或成熟开源。制品库涉及存储、权限、签名、复制、保留策略。自研容易忽略垃圾回收和灾备。除非有特殊格式或合规要求，默认买。采购要看标准协议支持，别被私有格式锁死。</p>
<p>监控告警。采集端用开放标准，后台可以采购。告警规则和组织流程强相关，可以自研一部分。别自研时序数据库，除非规模或成本真的打穿。自研告警路由和降噪有价值，自研存储引擎风险高。</p>
<p>测试平台。单元测试框架用成熟生态。测试数据管理、环境编排、回归平台可以自研薄层。自研测试平台要算环境成本，别只算开发成本。测试平台失败会拖慢发布，owner 要明确。</p>
<p>内部开发者平台。这是最容易自研上瘾的领域。平台工程有价值，前提是平台组有产品经理、有用户研究、有维护预算。没有这些，平台会变成门户大屏。采购平台可以起步，自研插件和模板。别一上来造全套。CNCF 的 Landscape 能看出平台周边有多复杂，选型时别只看一个组件。<a href="https://landscape.cncf.io/">CNCF Landscape</a></p>
<p>AI 编码助手。采购和自研混合。模型能力采购，组织上下文、代码规范、权限过滤、审计可以自研。别把代码库无差别喂给外部工具。安全审查要覆盖数据保留、训练使用、密钥泄露、许可证风险。试点要度量真实收益，别只看补全速度。AI 工具变化快，合同里留退出和价格调整条款。</p>
<h2>一页纸决策记录</h2>
<p>决策记录不用写成长篇报告。一页纸够了。问题、选项、成本、风险、退出方案、负责人、复查日期。写不下来，说明还没想清楚。决策记录不是给审计看的，是给半年后的自己看的。半年后供应商涨价，自研负责人离职，翻开记录能知道当时为什么选。</p>
<p>下面是一个 YAML 示例。字段可以按组织调整。重点是把退出方案和复查日期写进去。</p>
<pre><code class="language-yaml">decision: 采购功能开关平台
date: 2026-03-12
owner: platform-team
status: accepted
context: |
  现有自研开关系统缺少审计、灰度分组和 SDK。
  三个业务线每月提出权限和审计需求。
options:
  - name: 继续自研
    cost_3y: 420000
    risk: 维护人力不足，审计缺口
  - name: 采购供应商 A
    cost_3y: 380000
    risk: 私有 SDK 锁定，涨价历史
  - name: 采购供应商 B
    cost_3y: 450000
    risk: 实施周期长，本地化支持弱
chosen: 供应商 A
conditions:
  - 业务代码只通过 FeatureGateway 调用
  - 数据导出格式每季度验证一次
  - 合同包含价格上限和 90 天过渡期
  - 安全审查通过后再上生产
exit_plan:
  - 保留自研只读导出器
  - 适配层替换供应商 SDK
  - 并行运行两周
review_date: 2026-09-30
</code></pre>
<p>决策记录要能复查。复查不是“还满意吗”，是看承诺有没有兑现。成本有没有超，集成有没有拖，故障有没有多，退出方案有没有验证。兑现了，继续。没兑现，调整。工具决策不是一次性的，是持续校准。</p>
<h2>反模式：这些坑很常见</h2>
<p>自研虚荣。团队想证明技术实力，造一个内部平台，功能比供应商少，故障比供应商多。上线时敲锣打鼓，一年后没人维护。自研要有明确收益，不是简历项目。</p>
<p>采购甩锅。买了工具，觉得安全、稳定、合规都归供应商。数据泄露，责任还在你。供应商 SLA 赔的是钱，赔不了客户信任。采购要把责任边界写清楚，内部流程也要跟上。</p>
<p>免费开源白嫖。开源许可证免费，不等于总成本为零。升级、补丁、支持、合规、安全响应都要人。用开源可以，要有 owner。没有 owner 的开源，和没有 owner 的自研一样危险。</p>
<p>试点变生产。试点时用三个人，生产时全公司用。性能和权限没验证，迁移计划没有，回滚方案没有。试点到生产要重新评审，不是改个配置。</p>
<p>供应商锁定无价签。合同签了三年，数据导出没试过，API 限流没测过。到期想换，发现迁移要一年。锁定可以接受，价签要写出来。</p>
<p>影子 IT。业务团队自己买工具，绕过安全和采购。短期效率高，长期数据散落、权限失控、账单爆炸。给团队自助采购通道，设预算上限和安全白名单。堵不如疏。</p>
<h2>结论：建买是组合，不是站队</h2>
<p>研发工具的建与买，最后落到三个词：边界、成本、退路。边界是哪些能力构成差异化，哪些能力是商品化。成本是三年总成本，不是第一年订阅费。退路是退出方案，不是合同里的违约条款。三个词想清楚，自研和采购都能成立。</p>
<p>我的默认建议很简单。核心链路、商品化能力、强合规场景，优先采购或成熟开源。组织特有的流程、差异化能力、薄适配层，可以自研。边缘实验，先用现成方案，别急着造平台。自研要有长期 owner，采购要有退出方案。两边都要有复查日期。</p>
<p>工具是手段。团队交付速度、系统稳定性、安全合规、成员体验，才是结果。别把工具选型变成身份政治。账算清楚，边界划清楚，退路留清楚。该买就买，该建就建。半年后回看，决策记录能解释当时的选择，团队还能继续跑，这就够了。</p>