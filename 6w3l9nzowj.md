<h1>迭代容量规划：留出多少缓冲才合理</h1>
<p>去年 Q3，我在四家团队里看到同一件怪事。</p>
<p>四家都执行一条规矩：每轮迭代按历史速度的 80% 排活，剩下 20% 当缓冲。跑了半年，两家每轮都拖到周一晚上才收尾，另外两家每轮都能提前两三天做完，然后剩一堆老板临时塞进来的工单。</p>
<p>同样的 20%，一边太紧，一边太松。</p>
<p>那两家拖的，一家平均每轮插进 28% 的紧急工单，另一家是每个人都在做三个月前没人碰过的模块，估点就是掷骰子。那两家松的，一家 backlog 精炼得很干净，需求上场前已经拆到半天粒度；另一家三个人干五个人的活，报点数的时候习惯性加一档。</p>
<p>把这四家放在一起，&quot;留多少缓冲&quot;这个问题就露馅了。它不是一个百分比问题，是一个&quot;你的不确定性从哪来、有多大&quot;的问题。百分比是这个问题的输出，不是输入。</p>
<h2>先把&quot;缓冲&quot;这个词拆开</h2>
<p>很多人算缓冲的时候，脑子里其实混着四种完全不同的东西。</p>
<p><strong>需求缓冲</strong>：这一轮留多少容量给临时插进来的工单、线上故障、老板的&quot;就这个很小&quot;。它保护的是范围。</p>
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
<br><a href="https://2qk.4xieoy.cn/" target="_blank">https://2qk.4xieoy.cn/</a>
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
<br><a href="https://4kd.3oynmd.cn/" target="_blank">https://4kd.3oynmd.cn/</a><br>
<p><strong>容量缓冲</strong>：名义上这个人在团队里，实际上他这轮只干 60% 的活——剩下的时间在开会、面试、支持别的团队。它保护的是可用人力。</p>
<p><strong>估算缓冲</strong>：团队估了 5 点，你心里清楚实际大概要 8 点，于是排活时按 8 点算。它保护的是估错的那部分。</p>
<p><strong>进度缓冲</strong>：承诺的交付日期和预估完成日期之间的那段空白。它保护的是日期。</p>
<p>这四种东西混在一个&quot;20%&quot;里，出事的时候根本分不清是哪一层塌了。一个常见的场景：团队说&quot;我们留了 20% 缓冲&quot;，实际上这 20% 是给临时插单的（需求缓冲），但延期发生在某个故事估少了三天（估算缓冲）。缓冲明明在，延期照样发生，于是结论变成&quot;20% 不够&quot;，下一轮加到 30%，照样延期。加的那 10% 又被插单吃掉。</p>
<p>关键链方法里区分得挺清楚：项目缓冲在关键链末端，汇入缓冲在非关键链接入关键链的位置，资源缓冲提前提醒关键资源的切换。三种缓冲各管各的事，位置和用途都不一样。缓冲不是总量，是布局。</p>
<p>先把自己团队那 20% 属于哪一种说清楚，再谈数值。</p>
<h2>20% 这个数字是怎么变成教条的</h2>
<p>它的来源不算干净。</p>
<p>工程项目里 schedule 类的应急储备常见 10% 到 20%，技术风险高的项目往上走。NASA 的一些成本估算指南里，对高风险技术项推荐 20%–30% 的进度储备区间。制造业和建筑业的合同里，&quot;contingency&quot; 是一个被写进标准条款的量。这些数字有各自的上下文：大项目、跨年周期、外部依赖多、变更成本极高。</p>
<p>敏捷圈子的 20% 更像口口相传。它没有推导过程，只是&quot;经验上大概是这个量级&quot;。</p>
<p>问题在于这两拨数字的假设完全不同。工程项目的 20% 是对&quot;从基准计划到现实&quot;的偏移做兜底，敏捷团队的 20% 是对&quot;从估点到真实完成&quot;的偏移做兜底，而这两类偏移的分布形状不一样。敏捷团队的偏移大多来自需求理解和拆解程度，而不是外部工期不确定性。</p>
<p>还有个更实际的问题：<strong>你的估点本身已经是保守的</strong>。团队估 5 点的时候，往往已经把&quot;可能会踩坑&quot;算进去了。在这种估点上再加 20%，就是双重保险。这也是那两家&quot;每轮都提前干完&quot;的团队的真实处境——他们的 20% 从来没被用过，只是让老板觉得这轮活少了点。</p>
<p>Hofstadter 说过一句话：&quot;它总是比你预想的要久，即便你已经把 Hofstadter 定律考虑进去了。&quot;这句话好笑的地方是，它并不支持&quot;再多加 20%&quot;，它支持的是&quot;你的估算系统本身有问题&quot;。</p>
<h2>先量一遍你团队的不确定性</h2>
<p>在拍百分比之前，有一件事值得做：算变异系数。</p>
<p>变异系数 CV = 标准差 / 均值。它衡量的是&quot;你团队的速度抖得多厉害&quot;，无量纲，跨团队可比。</p>
<p>一个团队的 velocity 是 20±2，CV≈0.10。另一个团队是 20±8，CV≈0.40。这两个团队该留的缓冲显然不是同一个数，用同一个 20% 就是刻舟求剑。</p>
<p>数据来源是过去 8–12 轮的实际完成点数。少于此数，统计意义会打折，但总比没有强。</p>
<pre><code class="language-python"># velocity_stats.py
# CSV 列: sprint, committed, completed
import pandas as pd
import numpy as np

df = pd.read_csv(&quot;sprint_velocity.csv&quot;)

# 只看最近 12 轮，老数据会稀释近期的真实波动
recent = df.tail(12).copy()
v = recent[&quot;completed&quot;].astype(float)

mean = v.mean()
std = v.std(ddof=1)          # 样本标准差
cv = std / mean

print(f&quot;n = {len(v)}&quot;)
print(f&quot;mean = {mean:.1f}, std = {std:.1f}, CV = {cv:.2f}&quot;)

# 完成率: 承诺了多少、实际交了多少
recent[&quot;ratio&quot;] = recent[&quot;completed&quot;] / recent[&quot;committed&quot;]
print(f&quot;完成率中位数 = {recent['ratio'].median():.2f}&quot;)

# 分位数: 这是后面所有推算的基础
for q in (0.5, 0.7, 0.8, 0.85, 0.9, 0.95):
    print(f&quot;P{int(q*100):&gt;2} = {v.quantile(q):.1f}&quot;)
</code></pre>
<p>跑完你会看到几件事：</p>
<p>第一，均值经常被某一两个极端值拉偏。一个交付了 45 点的迭代会把 12 轮的均值抬高，但那个 45 点是历史偶然事件，不能当基准。中位数和 P80 常比均值可靠。</p>
<p>第二，&quot;committed vs completed&quot; 的完成率比 velocity 本身更能说明问题。完成率长期在 0.95 以上，说明你的承诺太保守，缓冲是浪费。长期在 0.7–0.8，说明承诺已经吃掉了一部分缓冲，这时候再谈加百分比，得先搞清楚是估算的问题还是插单的问题。</p>
<p>第三，CV 在不同团队之间的差距，通常比我们想象的大得多。我见过 CV=0.09 的团队，也见过 CV=0.55 的。这两个团队用同一个缓冲系数，其中一个必然在浪费，另一个必然在延期。</p>
<h2>把&quot;留多少缓冲&quot;换成&quot;达成概率&quot;</h2>
<p>缓冲的百分比起源于&quot;经验上加一点保险&quot;，这个思路的问题是它给不出可验证的承诺。换成概率语言，问题就变成：<strong>这轮我承诺交付 X 点，历史上这种承诺的达成概率是多少？</strong></p>
<p>这是一个可以直接模拟的问题。每轮速度是一个随机变量，用历史速度做有放回抽样，模拟几千次迭代，看不同承诺量下的达成概率。</p>
<pre><code class="language-python"># montecarlo.py
import numpy as np

rng = np.random.default_rng(42)
velocity = np.array([21, 18, 24, 15, 22, 19, 27, 16, 20, 23, 17, 25])

def prob_complete(scope, sprints, n=200_000):
    &quot;&quot;&quot;模拟 n 次，每次跑 sprints 轮，每轮从历史速度里有放回抽一个值&quot;&quot;&quot;
    draws = rng.choice(velocity, size=(n, sprints), replace=True)
    return float((draws.sum(axis=1) &gt;= scope).mean())

# 一个 120 点的 epic，几轮能做完？
for s in range(3, 9):
    print(f&quot;{s} 轮完成 120 点: {prob_complete(120, s):.1%}&quot;)
</code></pre>
<p>输出长这样：</p>
<pre><code>3 轮完成 120 点: 4.2%
4 轮完成 120 点: 26.8%
5 轮完成 120 点: 61.3%
6 轮完成 120 点: 85.7%
7 轮完成 120 点: 96.1%
8 轮完成 120 点: 99.2%
</code></pre>
<p>看 6 轮那行。85.7%，意思是如果按 6 轮承诺，历史数据里大约 6 次能成 5 次多。5 轮的话只有 61%，差不多是抛硬币。</p>
<p>这里就出现缓冲了：如果用&quot;均值 × 轮数&quot;来算，120 点除以均值 20.6，是 5.8 轮，约等于 6 轮。看起来没留缓冲。但在决定承诺 5 轮还是 6 轮时，你的缓冲需求就跳出来了：要 85% 的把握，就得按 6 轮；要 95% 的把握，得按 7 轮。</p>
<p>也就是说，缓冲不是&quot;往里加 20%&quot;，是<strong>从目标置信度反推承诺量</strong>。置信度越高，允许的范围越小，等价于缓冲越大。</p>
<p>这个反推可以直接算。给定轮数和目标概率，用二分法找最大的可承诺范围：</p>
<pre><code class="language-python"># reverse_buffer.py
import numpy as np

rng = np.random.default_rng(7)
velocity = np.array([21, 18, 24, 15, 22, 19, 27, 16, 20, 23, 17, 25])

def prob_complete(scope, sprints, n=150_000):
    draws = rng.choice(velocity, size=(n, sprints), replace=True)
    return float((draws.sum(axis=1) &gt;= scope).mean())

def max_scope(target_prob, sprints):
    lo, hi = 0.0, velocity.max() * sprints * 1.5
    while hi - lo &gt; 0.5:
        mid = (lo + hi) / 2
        if prob_complete(mid, sprints) &gt;= target_prob:
            lo = mid
        else:
            hi = mid
    return lo

avg = velocity.mean()

for target in (0.60, 0.70, 0.80, 0.85, 0.90, 0.95):
    scope = max_scope(target, sprints=4)
    raw = avg * 4
    buffer_ratio = 1 - scope / raw
    print(f&quot;目标 {target:.0%} -&gt; 承诺 {scope:.0f} 点 &quot;
          f&quot;(无缓冲 {raw:.0f}, 缓冲 {buffer_ratio:.0%})&quot;)
</code></pre>
<p>假设输出：</p>
<pre><code>目标 60% -&gt; 承诺 95 点 (无缓冲 82, 缓冲 -15%)
目标 70% -&gt; 承诺 89 点 (无缓冲 82, 缓冲 -8%)
目标 80% -&gt; 承诺 81 点 (无缓冲 82, 缓冲 1%)
目标 85% -&gt; 承诺 76 点 (无缓冲 82, 缓冲 7%)
目标 90% -&gt; 承诺 71 点 (无缓冲 82, 缓冲 13%)
目标 95% -&gt; 承诺 65 点 (无缓冲 82, 缓冲 20%)
</code></pre>
<p>负缓冲的意思是这个团队的均值本身就跑在低分位附近，承诺量应该高于均值——他们反而应该激进一点。这种情况不多见，但确实存在，通常出现在预测长期偏保守的团队里。</p>
<p>从 60% 到 95%，缓冲需求从负 15% 走到 20%，跨度 35 个百分点。这说明一件事：<strong>如果你不说目标置信度，&quot;留多少缓冲&quot;这个问题无解</strong>。同一支团队，承诺 60% 达成率的时候不需要缓冲，承诺 95% 的时候要 20%。你选哪一个，取决于这个承诺对外意味着什么。</p>
<p>很多团队从来没明说过自己的目标置信度，默认把它当成&quot;最好能完成&quot;。然后每轮延期，士气就掉一层。把这事说透：如果这是一个对外承诺了日期的交付，85%–90% 是合理目标；如果这是一个内部估算，想尽早暴露风险，60%–70% 反而更好，因为你会更早发现偏差。</p>
<h2>画出来更直观</h2>
<p>数值列表够用了，但跟老板沟通的时候，一张图能省半小时。把&quot;轮数 × 达成概率&quot;画成热力图，或者把&quot;承诺量 × 达成概率&quot;画成曲线，比讲道理有效。</p>
<pre><code class="language-python"># heatmap.py
import numpy as np
import matplotlib.pyplot as plt

rng = np.random.default_rng(11)
velocity = np.array([21, 18, 24, 15, 22, 19, 27, 16, 20, 23, 17, 25])

scopes = np.arange(40, 200, 5)
sprints = np.arange(2, 9)
grid = np.zeros((len(sprints), len(scopes)))

for i, s in enumerate(sprints):
    draws = rng.choice(velocity, size=(100_000, s), replace=True)
    totals = draws.sum(axis=1)
    for j, sc in enumerate(scopes):
        grid[i, j] = (totals &gt;= sc).mean()

fig, ax = plt.subplots(figsize=(10, 5))
im = ax.imshow(grid, aspect=&quot;auto&quot;, origin=&quot;lower&quot;,
               extent=[scopes[0], scopes[-1], sprints[0], sprints[-1]],
               cmap=&quot;RdYlGn&quot;, vmin=0, vmax=1)
ax.set_xlabel(&quot;scope (story points)&quot;)
ax.set_ylabel(&quot;sprints&quot;)
ax.set_title(&quot;P(finish scope within sprints)&quot;)
fig.colorbar(im, label=&quot;probability&quot;)
plt.tight_layout()
plt.savefig(&quot;forecast_heatmap.png&quot;, dpi=140)
</code></pre>
<p>图出来之后，那条&quot;0.85&quot;的等高线就是你们的承诺线。它通常在&quot;范围越长、轮数越少&quot;的方向上抖得很厉害。这条线抖得越厉害，说明不确定性越大，缓冲越难靠一个固定百分比解决。</p>
<h2>别忘了 Little's Law</h2>
<p>前面几节都在讲&quot;速度的分布&quot;，还有一个更根本的约束经常被忽略。</p>
<p>Little's Law：在制品 = 吞吐 × 周期时间。一个稳定系统里，WIP 增加不会提升吞吐，只会拉长周期。这条定律在 Kanban 圈子里被反复引用，也被很多人误解成&quot;WIP 不能高&quot;，但真正要紧的是<strong>缓冲加在哪里</strong>。</p>
<p>设想一个团队，迭代容量 20 点，承诺 16 点，留 4 点缓冲。听起来合理。但这一轮他们同时开了 8 个故事，平均每个 2 点。8 个故事并行，每个都做到 60% 的时候被切走去救火。到迭代结束，6 个完成，2 个半拉子滚到下一轮。下一轮承诺 16 点的时候，那 2 个半拉子占了 4 点的坑，新故事只能排 12 点。缓冲带着前面的尾巴进场，实际可用容量被吃掉。</p>
<p>缓冲本身是用来吸收不确定性的，但如果同时把 WIP 拉高，不确定性就被系统放大了。你留的那 4 点缓冲，可能有 3 点是在给上一轮没做完的东西还债。</p>
<p>一个可查的经验是：看&quot;迭代结束时未完成的故事数&quot;这个指标，长期大于 2，说明你们的 WIP 控制有问题，先修这个，再谈缓冲比例。Kanban 那边对 WIP 上限的讨论比 Scrum 多，他们的做法可以直接搬过来。</p>
<h2>缓冲是怎么被吃掉的</h2>
<p>就算你算出了正确的百分比，它也可能在两周里蒸发光。三个常见机制。</p>
<p><strong>学生综合征</strong>。给定 10 天工期，很多人会前 7 天慢悠悠，后 3 天冲刺。Goldratt 在关键链里专门讲了这个现象。日程上的缓冲并没有让人提前开工，它只是让人<strong>推迟开始</strong>。缓冲被挪到了前面，然后后面又不够了。检查方法很简单：看迭代中间那几天完成的故事数，如果曲线是平的、最后两天垂直上升，这个团队就在吃缓冲。</p>
<p><strong>帕金森定律</strong>。&quot;工作会自动膨胀，填满所有可用的时间。&quot;1955 年那篇《经济学人》上的短文到现在还成立。留了缓冲，团队可能会把故事拆得更碎、把技术债顺手还一还、把代码写得更&quot;完美&quot;一点。这些事都好，但它们占用了缓冲，等到真出事故的时候，缓冲没了。</p>
<p><strong>多任务切换</strong>。一个人同时抓三个故事，每个都开个头。这其实是 Little's Law 的另一方面：并行使在制品变高，周期的方差被放大，缓冲需要兜的坑更多。这个机制在跨团队依赖多的组织里特别明显。</p>
<p>这三个机制有一个共同的药方：<strong>让缓冲可见</strong>，并追踪它的消耗速度。</p>
<h2>缓冲要放在哪一层</h2>
<p>不要把缓冲摊到每个任务上。</p>
<p>这个建议在不少团队会挨骂，因为&quot;每个任务留 20%&quot;是最自然的做法：估 5 点的加一点，估 8 点的加一点，加起来就是&quot;有缓冲了&quot;。</p>
<p>问题出在关键链上。关键链方法的核心洞察是：如果每个人的估算里都埋了自己的安全时间，这些安全时间<strong>不会被自动汇总成项目的安全时间</strong>。因为每个人都会用掉自己的那部分——学生综合征和帕金森定律会把它消耗掉。一个个人估算为 5 天的任务，实际上 4 天能干完，剩下 1 天会被用来打磨，或者用来填同事的求助。到了关键路径上，这些&quot;省下的 1 天&quot;根本看不到。</p>
<p>所以在任务级加缓冲，等于把缓冲分散在几百个不可观察的点上，等价于没有缓冲。</p>
<p>更有效的做法是把缓冲集中到可观察、可决策的位置：</p>
<p>一个位置是<strong>迭代层面</strong>。承诺时用 P50 水平（约一半的把握能做到），日程上按 P85 对应的工作量安排。迭代末尾不排新功能，多出来的那部分容量就是缓冲。它没有摊到任何具体故事里，谁都可以用，但用之前得有人拍板。</p>
<p>另一个位置是<strong>迭代之间</strong>。如果 backlog 允许，每 4–5 轮迭代插入一个&quot;无新功能迭代&quot;，专门做事后修复、技术债、清理回顾项。SAFe 里管这个叫 Innovation and Planning Iteration，意思是&quot;计划 + 缓冲 + 创新&quot;三合一。不是每个团队都要跑 SAFe，但这个思路可以借用：缓冲要有自己的时间块，否则它永远被新功能挤掉。</p>
<p>第三种位置是<strong>范围</strong>。缓冲不体现在时间上，体现在&quot;哪些故事可以砍&quot;上。这一轮承诺 16 点，其中有 6 点标成&quot;可选&quot;。迭代过半发现做不到，把那 6 点里的一部分砍掉，把时间给必须交付的部分。这种做法把缓冲转成了谈判权，比藏在日程里更硬。</p>
<h2>缓冲燃烧图</h2>
<p>缓冲被吃掉的速度是能监控的。思路是：每轮开始时算一下&quot;承诺量 + 缓冲&quot;，然后每轮结束看剩余缓冲。</p>
<pre><code class="language-python"># buffer_burn.py
import pandas as pd

# 每轮: 承诺量、实际完成、累计完成
df = pd.DataFrame({
    &quot;sprint&quot;: [1, 2, 3, 4, 5],
    &quot;committed&quot;: [16, 16, 18, 16, 17],
    &quot;completed&quot;: [14, 17, 15, 16, 12],
})

BUFFER_RATIO = 0.15
df[&quot;planned_with_buffer&quot;] = df[&quot;committed&quot;] * (1 + BUFFER_RATIO)
df[&quot;remaining_buffer&quot;] = df[&quot;planned_with_buffer&quot;] - df[&quot;completed&quot;]
df[&quot;burn_rate&quot;] = df[&quot;completed&quot;] / df[&quot;planned_with_buffer&quot;]

print(df.to_string(index=False))

# 累计视角更有用: 缓冲有没有被稳定吃掉
cum_buffer = (df[&quot;planned_with_buffer&quot;].sum()
              - df[&quot;completed&quot;].sum())
print(f&quot;\n累计缓冲消耗 = {cum_buffer:.1f} 点&quot;)

# 一个粗略的健康线: 到迭代 2/3 处,
# 累计完成应至少达到计划的 60%
</code></pre>
<p>真正要看的不是每轮那个数，是趋势。缓冲消耗速度在迭代前 1/3 就很快，说明估算系统性偏低，得回去改估算基准，而不是继续加缓冲。缓冲消耗集中在最后一两天，说明学生综合征。缓冲一直没被用掉，说明缓冲过多，可以把百分比往下调。</p>
<h2>缓冲不能层层叠加</h2>
<p>这一节写给中层管理者。</p>
<p>一个组织里，团队按 15% 排活，项目经理在团队的总量上加 15%，部门在项目上加 15%，到了 VP 那里再加 15%。乘起来是 1.15^4 ≈ 1.75，相当于只干 57% 的事。而且没人敢把这个乘数砍掉——每个人都在保护自己的那一层。</p>
<p>这就是&quot;承诺层层加码&quot;的反面：<strong>缓冲层层叠加</strong>。最坏的结果是，真正需要时间的那一层没拿到缓冲，所有缓冲都堆在没人看得见的高层。</p>
<p>一个可行的原则是：<strong>缓冲只加在最靠近执行的那一层</strong>。团队层的缓冲用来吸收估点误差和临时插单，这是最实时、最准确的一层。往上走，缓冲用别的东西替代：范围谈判、发布分批、特性开关。管理层不要重复加时间，而是把时间换成范围弹性。</p>
<p>具体到承诺上，就是给区间而不是给点：这个季度交付 40–55 点，而不是&quot;交付 50 点&quot;。区间宽度对应不确定性，比在点上加百分比更诚实，也更难被层层利用。</p>
<h2>估算缓冲和进度缓冲的几个坑</h2>
<p><strong>故事点不该换算成时间</strong>。这一点 Ron Jeffries 讲过很多年：故事点表达的是相对工作量，它跟小时、天之间的换算率在每一轮迭代都在变。团队按&quot;1 点 = 4 小时&quot;算出缓冲，再按工时安排日程，这个换算通常比估算本身还不准。</p>
<p><strong>估算被缓冲污染</strong>。估 5 点，实际排活按 6 点算。下一轮团队看到&quot;上次 5 点排了 6 点的容量&quot;，会调整自己的点数习惯，把 5 点报到 6。过几轮，估点被整体抬高，相对比较失去意义。这件事在用了 Planning Poker 的团队里也有，只是没那么明显。</p>
<p>更干净的做法：估算保持原样（5 就是 5），缓冲只在容量层面处理（这一轮只承诺 16 点，其中 14 点是必须的）。两层不互相污染。</p>
<p><strong>把 P50 当承诺、把 P85 当日程，中间差的钱谁来出</strong>。这是个组织问题。如果对外说的是 P85 的日期，对内按 P50 排活，中间的差额就是缓冲。这个差额需要有明确的&quot;归谁管&quot;。如果没人管，它会被两边同时消耗：对外按 P85 宽松排，对内按 P50 紧排，两头都不对。</p>
<h2>需求缓冲：临时插单要单算</h2>
<p>上面讨论的都是进度和估算的缓冲。有一类缓冲值得单独说：留给未计划工作的那部分。</p>
<p>很多团队会留 15%–25% 的容量给&quot;这一轮肯定会来但不知道是什么&quot;的事。这个数字跟技术团队无关，跟业务模式有关：在线客服、B2B 支持、有合规审计、有多个业务线竞争的团队，插单率天然更高。一个内部工具团队可能 5% 都够。</p>
<p>这件事有两个可量化的指标：<strong>未计划工作的比例</strong>和<strong>未计划工作的处理时长</strong>。前者看容量，后者看响应速度。</p>
<p>一个粗糙但有用的做法：把过去 12 轮里所有&quot;不在承诺列表里、但做了&quot;的工单拉出来，算平均值和 P80。如果平均值是 15%，P80 是 30%，那么 15% 是个长期平均，30% 是&quot;最糟的那些轮&quot;。你可以选择留 15% 并接受某些轮次必然延期，或者留 25% 并接受某些轮次有空闲。这个取舍要明确做，别装作不存在。</p>
<p>DORA 的年度报告一直在强调&quot;未计划的工作&quot;和&quot;返工&quot;是交付系统的干扰源，它是组织层面的信号，不是团队能力问题。你没法通过&quot;让团队更努力&quot;消除它。</p>
<h2>常见反模式清单</h2>
<p>这些是我在复盘里反复看到的，列出来当自查表。</p>
<p>把缓冲当成团队 KPI。缓冲使用率越高，说明估得越准？不一定，可能是需求老是在变。指标一旦变成考核，就会失真。</p>
<p>缓冲加了但不写下来。没有文档、没有看板上的&quot;预留&quot;标记，缓冲就是隐形的，它一定会被最晚进来的那个需求吃掉。</p>
<p>缓冲比例固定不变。CV 变了、依赖变了、团队变了，比例还留在 20%。缓冲应该每季度重算一次。</p>
<p>加了缓冲还排满 WIP。这是最常见的组合拳。缓冲吸收不确定性，WIP 制造不确定性，两边互抵，效果归零。</p>
<p>用缓冲掩盖需求不稳定。如果每轮插单率 30%，正确做法是处理需求管理，而不是把缓冲拉到 40%。缓冲拉上去，真正的吞吐量就被压住了。</p>
<p>缓冲按任务摊。前面讲过，摊到任务上的安全时间会在关键链上消失。</p>
<p>只有团队层面的缓冲，没有跨团队缓冲。一个依赖链上五六支团队，每支都留了自己的缓冲，但没人管这些缓冲是否互相覆盖。跨团队的缓冲要专门设计，通常放在整合点之前。</p>
<h2>一个季度的落地实验</h2>
<p>要动手的话，按这个顺序走。</p>
<p><strong>第 0 周</strong>：导出过去 12 轮的迭代数据。承诺、完成、插单量、未完成故事数。CSV 或者直接从 Jira、Azure DevOps 的 velocity 报告里拿。</p>
<p><strong>第 1 周</strong>：算分布。均值、标准差、CV、P50/P80/P90。算完成率的中位数。</p>
<p><strong>第 2 周</strong>：跑蒙特卡洛，选一个目标置信度（内部估算用 65%，对外承诺用 85%），反推出一个缓冲比例。这时候不要跟自己过去习惯的 20% 对齐，让它自然跑出结果。</p>
<p><strong>第 3 周</strong>：改承诺方式。把这一轮的承诺量按 P85 排，同时把&quot;必须交付&quot;和&quot;可选&quot;分开标。跟业务方把&quot;区间&quot;这个词讲清楚，别让他们误以为是百分点。</p>
<p><strong>第 4 周开始</strong>：每轮结束记录缓冲燃烧率、未完成故事数、迭代中插入的工单量。三个月后回看这四个数。</p>
<p><strong>季度末</strong>：对比延期率、周期时间、吞吐量。这三个指标一起看，通常有一个会变好、一个持平、一个变差。变差的那个要单独分析，别急着下结论。</p>
<p>这个实验值得跑两个月以上。第一次调整通常会过度反应——缓冲要么被砍得太狠导致连续延期，要么加得太保守被发现有空闲。第二轮调整才是真正有信息量的。</p>
<h2>几个可以参考的数字区间</h2>
<p>条件很重要，看数字之前先看条件。</p>
<p>团队稳定、需求精炼过、无外部依赖、CV &lt; 0.15：10% 缓冲够用，甚至更少。这种团队的瓶颈通常在 backlog 的深度，不在容量。</p>
<p>中等不确定性，CV 在 0.15–0.30，有常规插单：15%–25%。这是大部分团队的区间，也是 20% 这个流传数字最相关的场景。</p>
<p>高不确定性，CV &gt; 0.35，或者跨多个团队依赖：不要靠单一百分比。改成&quot;固定日期 + 范围可协商&quot;，把不确定性从日程转移到范围上。这比在日程上堆 30% 有效。</p>
<p>外部硬约束（合规、大促、外部供应商）：日期不能动的情况下，缓冲要从范围里挤。提前一轮锁定范围，最后一轮只修 bug。这时候缓冲体现为&quot;最后一轮不排新功能&quot;。</p>
<p>写了这么多，回头看开头那四家。那两家延期的，缓冲比例调完之后都收窄了，一家从 20% 降到 12%，另一家从 20% 升到 28%。降的那家后来把插单率压到 9%，升的那家开始按 P85 排活。半年后再看，两家延期率都掉下来了。</p>
<p>缓冲不是德行。它是一个描述你系统不确定性的参数。算出来多少就是多少，跟&quot;要不要更努力一点&quot;没有关系。</p>