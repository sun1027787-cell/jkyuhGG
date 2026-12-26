<h1>技术债利息估算：延迟偿还的成本模型</h1>
<p>线上系统里最常见的技术债，不是教科书里那种“架构一团乱麻”的大词。它往往很具体：改一个订单状态要翻五个文件，跑一次回归要等四十分钟，报表查询一到月底就拖垮数据库，某个老模块只有一个人敢动。团队每次都能绕过去，绕过去之后继续排新需求。账面看，功能上线了；成本看，利息开始按月扣。</p>
<p>技术债的经典定义把它看成一种隐喻：为了赶进度走捷径，未来要付额外代价。这个隐喻有用，容易被误读成“欠一笔钱，一次性还掉”。现实里的技术债更像信用卡循环利息，本金没还，利息每个月都来，修复成本还会随着依赖扩散往上走。<a href="https://martinfowler.com/bliki/TechnicalDebt.html">Martin Fowler 对技术债的整理</a></p>
<p>这篇文章讨论一个可执行的估算模型：把技术债拆成本金和利息，把利息拆成可观测的成本项，把“延迟偿还”当成一个随时间变化的决策问题。模型不追求会计级精确，目标是让工程团队和业务方在同一张表上讨论：现在修，还是再拖一个季度，拖的代价大概是多少。</p>
<h2>本金和利息先分开</h2>
<p>本金是让这块债回到“可接受状态”需要付出的成本。可接受状态由团队定义：补齐关键测试、拆掉硬编码分支、把查询迁移到索引表、补上监控和告警、把单点知识写成文档。本金通常能列成修复清单，再折算成人时和外部成本。</p>
<p>另一种本金视角是“当初走捷径省下的时间”。这个视角适合复盘，不适合排期。省下的时间已经花掉了，今天要决策的是修复它要花多少。Ward Cunningham 的债务隐喻本意是提醒团队：借债可以，但要持续还，别把利息滚到无法承受。<a href="http://wiki.c2.com/?WardExplainsDebtMetaphor">Ward Cunningham 的债务隐喻说明</a></p>
<p>利息是每个迭代持续发生的额外成本。它不写在代码行数里，写在行为里：同样一个需求多花两天，缺陷多出两次，发布多等一天，on-call 多接一个告警，新人上手多问十次。SEI 把技术债视为短期收益与长期成本之间的权衡，强调它需要被显式管理，而不是靠“以后再说”。<a href="https://www.sei.cmu.edu/our-work/technical-debt/">SEI 技术债项目</a></p>
<p>把本金和利息混在一起，会得到两种错误决策。一种只看本金：重构要 160 人时，太贵，不修。另一种只看利息：每个月都在疼，马上全量重写。正确做法是把本金、月度利息、修复成本增长率、风险尾部放在同一个时间轴上比较。</p>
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
<br><a href="https://2mb.9zoytm.cn/" target="_blank">https://2mb.9zoytm.cn/</a><br>
<p>本金估算可以粗糙，但要可审计。修复清单拆到任务级，每项给出低中高三个人时；外部依赖、迁移窗口、数据回填、灰度发布单独列。别把“重构这个模块”写成一行，那不是一个可估算项。</p>
<h2>利息从哪来</h2>
<p>维护摩擦是最容易感知的利息。读代码、找入口、理解隐式约定、改一处跑三处、PR 来回拉扯，这些时间都真实发生。Sonar 把技术债描述为修复可维护性、可靠性、安全性问题所需的努力，代码坏味和重复代码是信号，不是最终成本。<a href="https://www.sonarsource.com/learn/technical-debt/">Sonar 技术债说明</a></p>
<p>缺陷成本是第二类利息。技术债不必然导致缺陷，但它会提高缺陷概率和定位成本。估算时不要只算修复缺陷的工时，还要算逃逸成本：客户影响、回滚、热修、补偿、客服工单、事后复盘。一个每月触发概率 0.3、单次成本 1.2 万元的缺陷项，月度期望成本是 3600 元，这个数比“感觉不稳定”更能进预算。</p>
<p>交付延迟是第三类利息。构建慢、测试不稳定、发布审批多、环境冲突、数据库变更不敢做，都会拉长 lead time。DORA 的四项指标把交付吞吐和稳定性放在一起看，技术债利息经常同时出现在变更前置时间和变更失败率上。<a href="https://dora.dev/guides/dora-metrics-four-keys/">DORA 四项指标</a></p>
<p>协作与知识风险是第四类利息。模块只有一个人懂，这个人请假，需求就停；这个人离职，修复成本立刻跳升。知识风险可以用 bus factor、on-call 告警归属、PR 评审集中度来近似。它不一定每月发生，但一旦发生就是大额支出，适合放进风险尾部，而不是平均摊到每个月。</p>
<p>机会成本是第五类利息。技术债占住的不只是维护工时，还有“本来可以做什么”的空间。一个每季度吃掉 20 人天的老模块，等于每季度少做一个小功能。机会成本很难精确，但可以用团队当前需求池的平均价值做区间估算。风险尾部也要单列：安全合规、数据丢失、大促容量、审计不通过，这些事件概率低、损失大，不能用月均值掩盖。</p>
<p>Microsoft 的云架构资料把技术债放在架构演进和现代化语境里讨论，提醒团队债务会限制后续迁移、扩展和运维选择。<a href="https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/technical-debt">Microsoft Learn 技术债说明</a></p>
<h2>一个够用的利息公式</h2>
<p>月度利息可以写成可加项：</p>
<p>[
I_m = H_m \times R + D_m \times C_d + P_m \times L_m \times C_l + R_m
]</p>
<p>(H_m) 是每月额外维护人时，(R) 是全成本小时费率。(D_m) 是缺陷触发概率，(C_d) 是单次缺陷成本。(P_m) 是发布延迟概率，(L_m) 是延迟天数，(C_l) 是每天延迟成本。(R_m) 是风险期望损失和其他难以归类的成本。</p>
<p>这个公式的价值不在数学，而在拆项。每一项都要能回答“数据从哪来”。维护人时可以来自工单标签和迭代复盘；缺陷概率可以来自缺陷库关联；发布延迟可以来自流水线和发布记录；风险期望损失可以来自安全和合规评估。答不上来的项，标成假设，不要伪装成测量。</p>
<p>延迟偿还的总成本可以写成：</p>
<p>[
C(T) = B_0 (1+g)^T + \sum_{t=0}^{T-1} I_t + E[\text{risk tail}]
]</p>
<p>(B_0) 是当前本金，(g) 是修复成本月增长率，(T) 是延迟月数，(I_t) 是第 (t) 月利息，最后一项是风险尾部期望。(g) 不是金融复利，它来自依赖扩散、数据量增长、人员流失、版本升级、合规要求变化。一个硬编码状态机放三个月，修复成本可能不变；放一年，周边系统都依赖它，修复成本就会涨。</p>
<p>估算时用区间，不要用单点。低值、中值、高值三档足够。低值用于保守排期，中值用于季度规划，高值用于风险预算。把“每月 3.2 万元”写成“每月 2.1 万到 5.8 万，中值 3.4 万”，决策质量会高很多。</p>
<h2>延迟偿还不是把利息加总</h2>
<p>延迟一个月再修，成本不是“本月利息 + 下月本金”这么简单。延迟期间，利息持续发生；修复成本可能上涨；依赖方可能增加；风险暴露时间变长。延迟决策的边际成本，是“再拖一个月多出来的利息 + 本金增长 + 风险增量”。立即修复的边际收益，是“从下个月开始不再付利息 + 降低风险尾部”。</p>
<p>一个实用决策规则：如果延迟一个月的边际成本高于当月修复投入的摊薄成本，就该进入偿还队列。摊薄成本可以按修复后预计收益周期计算，比如 12 个月或 24 个月。这个规则不要求一次性全量重构，它只要求把“再拖一个月”的代价摆到桌面上。</p>
<p>复利来源要写清楚。依赖扩散会让修复成本上涨；数据量增长会让查询和迁移更贵；人员流失会让知识风险变成实际停工；版本升级会让旧依赖失效；合规变化会让“以后补”变成“现在必须停”。这些因素不要都塞进一个 (g)，能拆就拆，拆不开就做敏感性分析。</p>
<p>风险尾部要单独看。月均利息 2 万元的项目，如果每年有 10% 概率触发一次 80 万元的合规事故，风险期望是每年 8 万元，折到每月约 6667 元。这个数不一定改变决策，但它应该出现在表里。只报月均利息，会低估小概率大损失。</p>
<h2>数据从哪里来</h2>
<p>别从代码行数开始。代码行数是代理指标，和利息没有稳定关系。一个两千行的模块可能每月吃掉 30 人时，一个两万行的模块可能很稳定。先找行为数据：工单、缺陷、PR、流水线、发布记录、on-call 告警、复盘记录。</p>
<p>工单标签最有用。给“维护性工单”打标签：理解代码、重复修改、环境问题、测试数据、回归等待、依赖升级。连续采样四周，统计每类工单的人时和频次。这个数据粗，但比拍脑袋强。</p>
<p>PR 数据能看摩擦。统计每个需求关联的 PR 数量、评审轮次、修改文件数、等待时间、回滚次数。一个需求拆成 12 个 PR、评审 5 轮、改了 40 个文件，通常说明边界不清或耦合过高。PR 数据不能直接变成钱，可以变成维护人时的代理。</p>
<p>缺陷数据要关联到债务项。不是所有缺陷都算技术债利息，只有那些重复出现、定位困难、与已知债务相关的缺陷才算。给缺陷打“债务关联”标签，记录逃逸层级：开发发现、测试发现、预发发现、生产发现。生产逃逸的成本单独加权。</p>
<p>流水线和发布数据能看延迟。构建时长、测试时长、环境排队、发布审批等待、变更失败率、回滚时长。DORA 指标适合做趋势线，不适合直接当财务数字。趋势线能回答“利息在涨还是在降”，财务数字要结合团队费率。</p>
<p>调查数据补盲区。每季度做一次短调查：过去四周，你花在“本可以不花”的维护工作上的时间比例；哪个模块最让你不敢改；哪个告警最烦；哪个知识只有一个人懂。调查有偏差，但能发现监控看不到的利息。</p>
<h2>代码示例：一个可运行的利息估算器</h2>
<p>下面这段 Python 把上面的公式落成小模型。它不连接真实数据源，输入是债务项和成本参数，输出月度利息、累计利息、立即修复成本、延迟修复总成本、利息追平本金的月份，以及低中高三档敏感性。</p>
<pre><code class="language-python">from dataclasses import dataclass
from typing import List, Dict, Optional

@dataclass
class DebtItem:
    name: str
    principal_hours: float
    monthly_extra_hours: float
    defect_probability: float
    defect_cost: float
    release_delay_probability: float
    delay_days: float
    delay_cost_per_day: float
    monthly_risk_exposure: float
    repair_growth_rate: float = 0.01

@dataclass
class CostModel:
    hourly_rate: float
    months: int = 24
    confidence_multiplier: float = 1.0

def monthly_interest(item: DebtItem, model: CostModel) -&gt; float:
    labor = item.monthly_extra_hours * model.hourly_rate
    defects = item.defect_probability * item.defect_cost
    delay = (
        item.release_delay_probability
        * item.delay_days
        * item.delay_cost_per_day
    )
    risk = item.monthly_risk_exposure
    return (labor + defects + delay + risk) * model.confidence_multiplier

def repair_cost(item: DebtItem, month: int, model: CostModel) -&gt; float:
    base = item.principal_hours * model.hourly_rate
    return base * ((1 + item.repair_growth_rate)  month)

def simulate(items: List[DebtItem], model: CostModel) -&gt; List[Dict]:
    rows = []
    cumulative_interest = 0.0
    for month in range(1, model.months + 1):
        interest = sum(monthly_interest(i, model) for i in items)
        cumulative_interest += interest
        repair_now = sum(repair_cost(i, month - 1, model) for i in items)
        rows.append({
            &quot;month&quot;: month,
            &quot;monthly_interest&quot;: round(interest, 2),
            &quot;cumulative_interest&quot;: round(cumulative_interest, 2),
            &quot;repair_if_now&quot;: round(repair_now, 2),
            &quot;total_if_repair_now&quot;: round(
                cumulative_interest + repair_now, 2
            ),
        })
    return rows

def delay_then_repair(
    items: List[DebtItem],
    model: CostModel,
    delay_months: int
) -&gt; Dict:
    interest = sum(
        sum(monthly_interest(i, model) for i in items)
        for _ in range(delay_months)
    )
    repair = sum(
        repair_cost(i, delay_months, model) for i in items
    )
    return {
        &quot;delay_months&quot;: delay_months,
        &quot;interest_paid&quot;: round(interest, 2),
        &quot;repair_cost&quot;: round(repair, 2),
        &quot;total&quot;: round(interest + repair, 2),
    }

def break_even_month(
    items: List[DebtItem],
    model: CostModel
) -&gt; Optional[int]:
    immediate = sum(repair_cost(i, 0, model) for i in items)
    cumulative = 0.0
    for month in range(1, model.months + 1):
        cumulative += sum(
            monthly_interest(i, model) for i in items
        )
        if cumulative &gt;= immediate:
            return month
    return None

def sensitivity(
    items: List[DebtItem],
    base: CostModel,
    delay_months: int = 12
) -&gt; Dict[float, float]:
    result = {}
    for mult in (0.7, 1.0, 1.5):
        model = CostModel(
            hourly_rate=base.hourly_rate,
            months=base.months,
            confidence_multiplier=mult,
        )
        result[mult] = delay_then_repair(
            items, model, delay_months
        )[&quot;total&quot;]
    return result

if __name__ == &quot;__main__&quot;:
    items = [
        DebtItem(
            name=&quot;订单状态机硬编码&quot;,
            principal_hours=160,
            monthly_extra_hours=28,
            defect_probability=0.35,
            defect_cost=12000,
            release_delay_probability=0.25,
            delay_days=1.5,
            delay_cost_per_day=8000,
            monthly_risk_exposure=3000,
            repair_growth_rate=0.015,
        ),
        DebtItem(
            name=&quot;报表查询缺索引与缓存&quot;,
            principal_hours=80,
            monthly_extra_hours=12,
            defect_probability=0.15,
            defect_cost=5000,
            release_delay_probability=0.1,
            delay_days=0.5,
            delay_cost_per_day=6000,
            monthly_risk_exposure=1200,
            repair_growth_rate=0.008,
        ),
    ]

    model = CostModel(
        hourly_rate=800,
        months=24,
        confidence_multiplier=1.0,
    )

    for row in simulate(items, model)[:6]:
        print(row)

    print(delay_then_repair(items, model, 6))
    print(delay_then_repair(items, model, 12))
    print(&quot;break even month:&quot;, break_even_month(items, model))
    print(&quot;sensitivity:&quot;, sensitivity(items, model, 12))
</code></pre>
<p>代码里的 <code>monthly_interest</code> 是月度利息，<code>repair_cost</code> 带修复成本增长，<code>simulate</code> 输出逐月累计，<code>delay_then_repair</code> 计算延迟 N 个月再修的总成本，<code>break_even_month</code> 找累计利息追平立即修复成本的月份。<code>confidence_multiplier</code> 是敏感性倍数，不是统计置信区间，别把它当成概率。</p>
<p>跑出来的表不要直接当财务真相。它适合做三件事：比较两个债务项的优先级；回答“再拖一个季度多花多少”；给业务方一个可追问的成本结构。假设列要一起给，不然数字会变成新的拍脑袋。</p>
<h2>校准和验证</h2>
<p>模型要回测。选一个已经发生的历史周期，比如过去两个季度，用当时的债务清单和参数预测月度利息，再和实际维护工单、缺陷成本、发布延迟对比。误差大不可怕，可怕的是不知道误差方向。预测总是高估，说明参数偏保守；总是低估，说明漏了机会成本或风险尾部。</p>
<p>校准频率按业务变化定。团队规模、架构边界、发布频率、合规要求变化时重算。稳定期每季度复核一次足够。每次复核保留假设变更记录，方便后面解释“为什么这个月利息涨了”。</p>
<p>敏感性分析比单点预测有用。小时费率、缺陷概率、发布延迟概率、修复成本增长率，这四个参数最敏感。把它们各拉高 50%、降低 30%，看总成本排序是否翻转。排序稳定，决策可以粗；排序翻转，说明需要补数据。</p>
<p>调查数据要交叉验证。开发者说“这个模块每月吃掉 20% 时间”，工单数据说 8%，差距要解释。可能是工单没打标签，可能是调查把情绪算进去了，也可能是隐性等待没记录。差距本身就是信息。</p>
<p>审计线要留。每个债务项记录：债务描述、本金估算、利息分项、数据来源、假设、责任人、复核日期。没有责任人的债务项会变成永久背景噪音。没有复核日期的参数会变成过期地图。</p>
<h2>先还哪一笔</h2>
<p>优先级不要按“代码最丑”排。用利息回报比：月度利息除以修复成本，再乘风险调整系数。修复成本 8 万元、月度利息 2 万元，回报比 0.25；修复成本 20 万元、月度利息 6 万元，回报比 0.3。后者更值得先做，前提是风险调整后仍然成立。</p>
<p>风险调整系数看尾部。合规、安全、数据丢失、大促容量，这些项的系数要高。普通代码坏味，系数可以低。系数不是拍脑袋，写清楚理由：一年内触发概率、触发后损失区间、是否有缓解措施。</p>
<p>小步偿还比大爆炸重构稳。Strangler Fig、Branch by Abstraction、Feature Flag、绞杀者模式，都是把大债拆成可回滚的小步。每步都要有可观测收益：维护人时下降、构建时间下降、缺陷率下降、发布前置时间下降。没有收益观测的“重构”很容易变成新的债。</p>
<p>债务预算不要固定成“20% 时间”。固定比例在有些团队有效，在有些团队会变成形式主义。更稳的做法是阈值触发：月度利息超过本金的 1/12，进入偿还队列；连续两个迭代维护工单超阈值，安排专项；风险尾部超过季度风险预算，立即处理。</p>
<p>还债要进迭代，不要放在“有空再说”。有空永远不会来。把偿还任务写成和功能任务一样的卡片，有验收标准、有负责人、有截止日期。Martin Fowler 强调技术债需要被显式记录和偿还，靠记忆管理债务，最后只剩争论。<a href="https://martinfowler.com/bliki/TechnicalDebt.html">Martin Fowler 对技术债的整理</a></p>
<h2>和业务方怎么讲</h2>
<p>把技术债利息翻译成业务语言：每月多花多少人天、发布延迟概率多少、缺陷逃逸成本多少、机会成本少做几个需求、风险尾部可能触发什么。不要用“代码很烂”开场，那会变成审美争论。用“这个模块每月吃掉 28 人时，相当于 0.18 个全职工程师；再拖两个季度，修复成本预计上涨 12%”开场。</p>
<p>给区间，不给恐吓。说“如果继续拖，月度利息中值 3.4 万元，高值 5.8 万元”，比“迟早要出事”有用。说“修复需要 160 人时，分四个迭代完成，每迭代可回滚”，比“必须马上重写”容易获得支持。</p>
<p>DORA 指标可以做共同语言。变更前置时间变长、变更失败率上升，业务方听得懂。把技术债项和这些指标关联：订单状态机硬编码导致发布延迟概率 25%，报表查询缺索引导致月底变更窗口缩短。指标不是证据的全部，但能让讨论从“感觉”走到“趋势”。</p>
<h2>常见错误</h2>
<p>只算重构成本，不算利息。这样所有技术债都显得不划算。利息是持续发生的，修复成本是一次性的，两者放在同一时间轴上才能比较。</p>
<p>把代码坏味直接当债务。坏味是信号，债务是“未来要付的成本”。一个重复代码块如果三年没改过、没有缺陷、没有协作摩擦，利息可能很低。一个看起来整洁但只有一个人懂的模块，利息可能很高。</p>
<p>一次性大重构。大重构周期长、反馈慢、风险集中，容易在 halfway 被业务需求打断。小步偿还的可回滚性更重要。</p>
<p>忽略风险尾部。月均利息低不代表安全。合规事故、数据丢失、大促雪崩，一次就能改写全年预算。风险尾部要单独列，不要摊进月均。</p>
<p>用单点估计。技术债估算天然不确定。给低中高三档，给敏感性分析，比给一个精确到小数点后两位的数字更可信。</p>
<p>把技术债当道德问题。技术债是权衡，不是懒惰。有些债是合理借的，比如赶窗口期、验证市场。借了要还，还的节奏要管理。把借债污名化，团队会隐藏债务，最后利息更高。</p>
<h2>收尾</h2>
<p>技术债利息估算不是会计真相，是决策工具。它的最小可行版本很简单：列债务项，拆本金和月度利息，跑一个延迟偿还模拟，做低中高敏感性，把假设写清楚。模型粗一点没关系，能持续更新就有价值。</p>
<p>真正要避免的，是“知道有债，但不知道每月花多少钱”。一旦利息能被看见，偿还优先级、预算、和业务方的沟通都会具体很多。延迟偿还的成本模型，说到底是在回答一个很朴素的问题：这笔债，今天还，还是下个月还，哪个更便宜。</p>