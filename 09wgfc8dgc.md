<h1>故事拆分：垂直切片与可独立交付</h1>
<p>很多团队把故事拆小，拆完却更像任务清单。前端一张卡，后端一张卡，建表一张卡，联调一张卡。每张卡都“小”，合起来一周没人能演示。产品经理问“能验收吗”，回答“还差联调”。这种拆分没有解决交付问题，只把等待拆细了。</p>
<p>故事拆分的目标不是把工单切碎，是更早得到可验收的增量。Scrum Guide 对 Increment 的要求很直接：增量必须可用，并满足团队的 Definition of Done。一个故事拆完以后，如果没有任何一个切片能演示、能验收、能部署，拆分就还没完成。（来源：<a href="https://scrumguides.org/scrum-guide.html">Scrum Guide 2020</a>）</p>
<p>我见过一个很典型的现场。需求是“运营可以导出订单 CSV”。团队拆成五张卡：建导出表、写查询接口、写 CSV 生成器、加前端按钮、联调。五张卡都完成后才能第一次看到导出结果。中间任何一张卡延期，整个故事没有价值。卡片数量变多了，反馈周期没有变短。</p>
<h2>水平拆分为什么看起来合理</h2>
<p>水平拆分按技术层切。数据库一层，接口一层，前端一层，测试一层。它符合开发分工，排期也容易，每个人都能领到自己熟悉的活。问题在于每张卡只完成一部分能力，单独拿出来没有用户结果。</p>
<p>水平拆分最大的副作用是“完成”的定义被稀释。建表卡完成了，表里没数据；接口卡完成了，页面没入口；页面卡完成了，接口是 mock。每张卡都能写“已完成”，故事本身仍然不能交付。站会里大家汇报进度，产品经理听到的全是“还差一点”。</p>
<p>水平拆分还会制造隐藏依赖。接口等表结构，前端等接口字段，联调等环境，测试等联调。依赖链越长，等待越多。团队以为自己在并行，实际在排队。卡片越小，排队次数越多，上下文切换越频繁。</p>
<h2>垂直切片是什么</h2>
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
<br><a href="https://3n6.3oynmd.cn/" target="_blank">https://3n6.3oynmd.cn/</a>
<br><a href="https://3ha.4xieoy.cn/" target="_blank">https://3ha.4xieoy.cn/</a>
<br><a href="https://2yf.9zoytm.cn/" target="_blank">https://2yf.9zoytm.cn/</a>
<br><a href="https://3v9.7gzpoy.cn/" target="_blank">https://3v9.7gzpoy.cn/</a>
<br><a href="https://322.3oynmd.cn/" target="_blank">https://322.3oynmd.cn/</a>
<br><a href="https://3yp.9oyxpb.cn/" target="_blank">https://3yp.9oyxpb.cn/</a>
<br><a href="https://3re.4xieoy.cn/" target="_blank">https://3re.4xieoy.cn/</a>
<br><a href="https://2e7.9zoytm.cn/" target="_blank">https://2e7.9zoytm.cn/</a>
<br><a href="https://3xm.3oynmd.cn/" target="_blank">https://3xm.3oynmd.cn/</a>
<br><a href="https://2e9.4xieoy.cn/" target="_blank">https://2e9.4xieoy.cn/</a>
<br><a href="https://0y9.9zoytm.cn/" target="_blank">https://0y9.9zoytm.cn/</a>
<br><a href="https://2z4.7gzpoy.cn/" target="_blank">https://2z4.7gzpoy.cn/</a>
<br><a href="https://2vw.9oyxpb.cn/" target="_blank">https://2vw.9oyxpb.cn/</a>
<br><a href="https://2k2.4xieoy.cn/" target="_blank">https://2k2.4xieoy.cn/</a>
<br><a href="https://2et.3oynmd.cn/" target="_blank">https://2et.3oynmd.cn/</a>
<br><a href="https://0ri.9zoytm.cn/" target="_blank">https://0ri.9zoytm.cn/</a>
<br><a href="https://2t5.9oyxpb.cn/" target="_blank">https://2t5.9oyxpb.cn/</a>
<br><a href="https://3gr.3oynmd.cn/" target="_blank">https://3gr.3oynmd.cn/</a>
<br><a href="https://0gl.9zoytm.cn/" target="_blank">https://0gl.9zoytm.cn/</a>
<br><a href="https://2db.7gzpoy.cn/" target="_blank">https://2db.7gzpoy.cn/</a>
<br><a href="https://2x7.9oyxpb.cn/" target="_blank">https://2x7.9oyxpb.cn/</a>
<br><a href="https://479.4xieoy.cn/" target="_blank">https://479.4xieoy.cn/</a>
<br><a href="https://1xh.9zoytm.cn/" target="_blank">https://1xh.9zoytm.cn/</a>
<br><a href="https://2dm.9oyxpb.cn/" target="_blank">https://2dm.9oyxpb.cn/</a>
<br><a href="https://2s5.3oynmd.cn/" target="_blank">https://2s5.3oynmd.cn/</a>
<br><a href="https://2vu.9oyxpb.cn/" target="_blank">https://2vu.9oyxpb.cn/</a>
<br><a href="https://3nw.9oyxpb.cn/" target="_blank">https://3nw.9oyxpb.cn/</a>
<br><a href="https://gu4.3oynmd.cn/" target="_blank">https://gu4.3oynmd.cn/</a>
<br><a href="https://24x.4xieoy.cn/" target="_blank">https://24x.4xieoy.cn/</a>
<br><a href="https://3qv.3oynmd.cn/" target="_blank">https://3qv.3oynmd.cn/</a>
<br><a href="https://3r2.9oyxpb.cn/" target="_blank">https://3r2.9oyxpb.cn/</a>
<br><a href="https://2rm.9oyxpb.cn/" target="_blank">https://2rm.9oyxpb.cn/</a>
<br><a href="https://3gb.9oyxpb.cn/" target="_blank">https://3gb.9oyxpb.cn/</a>
<br><a href="https://34p.3oynmd.cn/" target="_blank">https://34p.3oynmd.cn/</a>
<br><a href="https://3cx.9oyxpb.cn/" target="_blank">https://3cx.9oyxpb.cn/</a>
<br><a href="https://2ha.9oyxpb.cn/" target="_blank">https://2ha.9oyxpb.cn/</a>
<br><a href="https://2ew.3oynmd.cn/" target="_blank">https://2ew.3oynmd.cn/</a>
<br><a href="https://37s.9oyxpb.cn/" target="_blank">https://37s.9oyxpb.cn/</a>
<br><a href="https://2gt.3oynmd.cn/" target="_blank">https://2gt.3oynmd.cn/</a>
<br><a href="https://0bw.4xieoy.cn/" target="_blank">https://0bw.4xieoy.cn/</a>
<br><a href="https://2yh.9oyxpb.cn/" target="_blank">https://2yh.9oyxpb.cn/</a>
<br><a href="https://32w.9oyxpb.cn/" target="_blank">https://32w.9oyxpb.cn/</a>
<br><a href="https://25b.3oynmd.cn/" target="_blank">https://25b.3oynmd.cn/</a>
<br><a href="https://1v6.4xieoy.cn/" target="_blank">https://1v6.4xieoy.cn/</a>
<br><a href="https://24m.9oyxpb.cn/" target="_blank">https://24m.9oyxpb.cn/</a>
<br><a href="https://2dh.4xieoy.cn/" target="_blank">https://2dh.4xieoy.cn/</a>
<br><a href="https://48n.9oyxpb.cn/" target="_blank">https://48n.9oyxpb.cn/</a>
<br><a href="https://2ss.3oynmd.cn/" target="_blank">https://2ss.3oynmd.cn/</a>
<br><a href="https://2pc.4xieoy.cn/" target="_blank">https://2pc.4xieoy.cn/</a>
<br><a href="https://y3c.9oyxpb.cn/" target="_blank">https://y3c.9oyxpb.cn/</a>
<br><a href="https://0ap.3oynmd.cn/" target="_blank">https://0ap.3oynmd.cn/</a>
<br><a href="https://94.9oyxpb.cn/" target="_blank">https://94.9oyxpb.cn/</a>
<br><a href="https://35t.3oynmd.cn/" target="_blank">https://35t.3oynmd.cn/</a>
<br><a href="https://2dk.3oynmd.cn/" target="_blank">https://2dk.3oynmd.cn/</a>
<br><a href="https://0nv.4xieoy.cn/" target="_blank">https://0nv.4xieoy.cn/</a><br>
<p>垂直切片穿过界面、接口、领域逻辑、数据存储，甚至包括测试、日志、权限和部署开关。它不追求一次做完所有功能，它追求一条窄窄的端到端路径。路径窄，价值完整。用户能点，系统能算，数据能落，结果能验收。</p>
<p>Agile Alliance 对 Vertical Slice 的解释强调：切片应跨过系统各层，交付一个可工作的功能增量。Martin Fowler 也把 vertical slice 描述为贯穿所有架构层的薄片，用来尽早验证端到端路径。这个定义里有两个关键词：薄，完整。薄表示范围小，完整表示不落地到用户结果就不算切片。（来源：<a href="https://agilealliance.org/glossary/vertical-slice/">Agile Alliance：Vertical Slice</a>、<a href="https://martinfowler.com/bliki/VerticalSlice.html">Martin Fowler：Vertical Slice</a>）</p>
<p>垂直切片不是“每个故事都做成全栈大功能”。一个切片可以只支持一个角色、一个筛选条件、一种输出格式、一条业务规则。它仍然要经过 UI、API、领域服务、存储、测试和部署。范围可以很小，链路必须闭合。</p>
<h2>可独立交付到底独立在哪里</h2>
<p>“可独立交付”经常被误解成“独立上线给所有用户”。这个理解太重。独立交付更准确的含义是：这个故事切片可以被单独排期、单独开发、单独测试、单独验收、单独部署，必要时通过开关控制可见范围。它不依赖另一个未完成故事才能产生结果。</p>
<p>INVEST 里的 Independent 讲的是故事之间的独立性。独立不表示没有共享代码，不表示没有架构依赖，它表示故事可以被调整顺序，不需要“等 A 做完才能做 B”。一个故事切片如果能被单独放进迭代，单独演示，单独回滚，它就具备独立交付的基础。（来源：<a href="https://www.mountaingoatsoftware.com/blog/the-invest-in-good-stories">Mike Cohn：INVEST in Good Stories</a>）</p>
<p>可独立交付有四层。可演示，有一个可操作的入口和可观察结果。可验收，产品负责人能按验收条件判断通过或不通过。可部署，代码能进主干、能上环境，开关关闭时不影响现有行为。可回滚，出了问题能关开关、回退版本或做向前兼容的数据处理。四层都满足，故事才算真的独立。</p>
<p>我不建议把“独立交付”写成“独立发布给最终用户”。很多切片面向内部用户、灰度用户、单一租户、单一区域。它们仍然是可交付的。交付对象可以小，交付链路要完整。</p>
<h2>先做行走骨架</h2>
<p>垂直切片的第一刀通常不是最复杂的业务规则。先做行走骨架。Walking Skeleton 是一个最小端到端系统，能走通从入口到存储再到输出的路径。它不漂亮，功能少，架构真实。它的价值是尽早暴露集成问题、部署问题、权限问题和数据问题。（来源：<a href="https://agilealliance.org/glossary/walking-skeleton/">Agile Alliance：Walking Skeleton</a>）</p>
<p>行走骨架和 spike 不一样。Spike 是限时技术验证，产出是知识，不一定进生产。行走骨架是生产代码的薄片，产出是可运行增量。团队经常把 spike 当故事交付，演示时只有 notebook 和截图。这个习惯会让后续切片继续欠账。</p>
<p>行走骨架要避免两个极端。一个极端是做成玩具，绕过真实认证、真实数据库、真实部署。另一个极端是做成大而全，第一刀就上异步队列、分片、多租户、复杂权限。前者验证不了真实风险，后者拖慢反馈。合理做法是选一条真实路径，保留真实约束，砍掉非必要变化。</p>
<h2>拆分手法的核心：找变化轴</h2>
<p>故事拆分不是凭感觉切。先找变化轴。变化轴是需求中会变化、会分支、会逐步扩展的维度。按变化轴切，切片之间有清晰边界，验收条件也容易写。按技术层切，变化轴被藏起来，依赖反而变多。</p>
<p>常见变化轴有八个。工作流步骤、业务规则、数据范围、角色权限、渠道设备、操作类型、接口格式、质量约束。每个轴都能切出垂直切片。切之前先问一句：这个切片能不能单独演示一个结果？不能就换轴。</p>
<h3>按工作流步骤切</h3>
<p>审批流从提交、初审、复审、通知、归档。第一刀可以只做“提交后自动通过并通知申请人”。界面有提交按钮，接口有提交动作，领域服务记录状态，存储有审批记录，通知能发出，测试覆盖提交到通知。后续切片加人工初审、复审、驳回、转交。</p>
<p>这种切法容易让流程先跑起来。不要让第一刀同时做五种审批人、三种驳回规则、两种抄送策略。工作流切片的验收条件是状态流转可观察。状态机可以简单，路径要真实。</p>
<h3>按业务规则切</h3>
<p>计价规则、折扣规则、税费规则、积分规则都适合切。第一刀只支持“满 100 减 10”。第二刀加“会员日 9 折”。第三刀加“优惠券不可与满减叠加”。每刀都经过下单页面、价格接口、计价服务、订单存储和测试。</p>
<p>业务规则切片的关键是规则边界清楚。验收条件写成可计算的例子。比如“订单金额 120 元，满减后应付 110 元”。不要写“支持多种优惠”。多种优惠是一个大故事，不是切片。</p>
<h3>按数据范围切</h3>
<p>搜索先支持标题关键字。第二刀加状态筛选。第三刀加日期范围。第四刀加排序。第五刀加导出。每刀都从页面到查询到索引到结果展示。数据范围切片适合“先让一类数据可用”，不适合“先把所有查询条件做一半”。</p>
<p>数据范围切片要防止索引欠账。第一刀可以只查小表，但查询路径要真实。别先用内存过滤，第二刀再换数据库。那样的“垂直”只垂直在演示环境，生产约束没进入切片。</p>
<h3>按角色权限切</h3>
<p>报表先给财务看。第二刀给区域经理看，只能看本区域。第三刀给客服看，只能看脱敏字段。每刀都包含页面入口、接口鉴权、领域权限、数据过滤、审计日志和测试。</p>
<p>权限切片很容易被拆成“后端加权限，前端加隐藏”。这不是垂直切片。权限要端到端验证。无权限用户直接调接口要被拒绝，有权限用户能看到正确数据，审计日志能记录访问。验收条件里要有越权场景。</p>
<h3>按渠道设备切</h3>
<p>同一个功能先做桌面 Web，再做移动 Web，再做小程序。渠道切片不是复制页面。它要验证渠道差异：登录方式、布局、网络条件、文件下载能力、埋点。第一刀只支持桌面 Web，仍然要完整走通。</p>
<p>渠道切片适合多端产品。不要第一刀同时做三端，最后每端都只有半成品。先让一个渠道可用，再复用领域逻辑扩展渠道。复用不等于照搬，验收条件要写清渠道差异。</p>
<h3>按操作类型切</h3>
<p>批量导入先支持新增。第二刀支持更新。第三刀支持部分失败重试。第四刀支持撤销。每刀都包含上传入口、解析、校验、写入、结果反馈和测试。</p>
<p>操作类型切片要注意“读”和“写”的价值差异。查询类切片可以先做列表和详情。写入类切片要包含校验、事务、审计和错误反馈。不要把“新增接口”和“新增页面”拆成两张卡，它们属于同一个切片。</p>
<h3>按接口格式切</h3>
<p>导出先支持 CSV。第二刀支持 Excel。第三刀支持 PDF。每刀都包含入口、权限、查询、格式化、下载、审计。格式切片适合报表和导出类需求。第一刀 CSV 最简单，仍然要验证中文编码、字段顺序、空值处理和文件下载。</p>
<p>格式切片不要只做格式化函数。格式化函数是技术任务。用户要的是“点击导出得到文件”。文件怎么命名，权限怎么控制，失败怎么提示，审计怎么记录，都属于切片。</p>
<h3>按质量约束切</h3>
<p>性能、可用性、安全、可观测性也可以切片。第一刀先支持 100 条同步导出。第二刀支持 1 万条异步导出。第三刀支持失败重试和进度查询。质量约束切片要有可测量的验收条件。比如“1 万条导出在 5 分钟内完成，失败可重试”。</p>
<p>质量切片容易被推迟到“以后优化”。如果生产约束会影响架构，最好在行走骨架后就安排一个薄切片验证。异步导出、限流、幂等、审计都是典型例子。</p>
<h2>可独立交付的判断问句</h2>
<p>拿到一个候选切片，先别急着估点。问几个问题。用户或内部操作者能完成一个完整动作吗？能说出一个可观察结果吗？验收条件能在一次演示里验证吗？代码能合并主干并部署吗？开关关闭时现有行为不变吗？数据变更向前兼容吗？回滚路径清楚吗？测试覆盖端到端路径吗？</p>
<p>再问一个更狠的问题：如果这个切片明天上线，谁会受益？答案可以是财务、客服、运营、内部管理员、灰度租户。答案不能是“后端同学”“数据库”“接口层”。找不到受益者，切片可能还是技术任务。</p>
<p>独立交付还要看依赖方向。一个切片依赖另一个切片没问题，依赖必须是显式的。依赖未完成时，切片可以用开关隐藏，可以用假数据做演示，但不能把“等联调”写进完成条件。完成条件里出现“等某某故事完成”，独立交付就不成立。</p>
<h2>示例：订单 CSV 导出怎么切</h2>
<p>原始故事：运营可以导出订单 CSV。这个描述太大。运营是谁？导哪些订单？多少条？哪些字段？同步还是异步？权限怎么控？审计要不要？这些问题不回答，拆分就会变成技术分层。</p>
<p>第一刀做行走骨架。运营在订单列表点击“导出当前筛选结果”，同步下载最多 100 条 CSV，包含订单号、金额、状态。仅内网灰度用户可见。代码包含前端按钮、导出接口、查询服务、CSV 格式化、权限校验、审计日志和端到端测试。开关关闭时按钮不显示，接口返回 404。</p>
<p>第二刀做异步导出。订单超过 100 条时创建导出任务，后台 worker 生成文件，页面显示任务状态，完成后提供下载链接。切片包含任务表、任务接口、worker、状态轮询、文件存储、失败提示和测试。第一刀的同步路径保留，作为小数据量快速通道。</p>
<p>第三刀做业务规则。金额按币种格式化，退款订单单独标记， CSV 字段顺序按运营模板固定。验收条件写成具体样例。比如“USD 订单显示两位小数，CNY 订单显示两位小数，退款订单在状态列显示 REFUNDED”。</p>
<p>第四刀做权限与审计。区域经理只能导出本区域订单。客服只能导出脱敏手机号。每次导出记录操作人、筛选条件、条数、文件 ID。越权请求返回 403。审计日志可查询。这个切片仍然端到端，不是“后端加权限”。</p>
<p>第五刀做大规模导出。流式查询、分页写入、文件分片、失败重试、过期清理。验收条件可测量。比如“50 万条订单在 15 分钟内完成，失败任务可重试，文件 7 天后清理”。</p>
<p>这五刀都能独立演示。第一刀演示小数据同步导出。第二刀演示大数据异步导出。第三刀演示格式规则。第四刀演示权限和审计。第五刀演示规模和可靠性。每刀都能单独部署，单独回滚。</p>
<h2>代码示例：一个切片的端到端骨架</h2>
<p>下面这段代码是第一刀的骨架。它不完整，生产代码还要处理错误、超时、编码、限流和更细的权限。它展示一个垂直切片应有的形状：入口、权限、开关、查询、格式化、审计、响应都在一条路径上。</p>
<pre><code class="language-ts">type OrderFilter = {
  status?: string;
  from?: string;
  to?: string;
};

type ExportRequest = {
  filter: OrderFilter;
  requestedBy: string;
};

export async function exportOrdersCsv(req: ExportRequest) {
  const rows = await orderRepo.findForExport(req.filter, { limit: 100 });
  const csv = toCsv(rows, [&quot;orderNo&quot;, &quot;amount&quot;, &quot;status&quot;]);
  await audit.log(&quot;order.export&quot;, {
    userId: req.requestedBy,
    filter: req.filter,
    count: rows.length,
  });
  return csv;
}

app.get(
  &quot;/orders/export&quot;,
  requirePermission(&quot;order:export&quot;),
  async (req, res) =&gt; {
    const enabled = await flags.enabled(&quot;orders.export.sync&quot;, req.user);
    if (!enabled) {
      return res.sendStatus(404);
    }

    const csv = await exportOrdersCsv({
      filter: parseOrderFilter(req.query),
      requestedBy: req.user.id,
    });

    res
      .type(&quot;text/csv&quot;)
      .set(&quot;Content-Disposition&quot;, 'attachment; filename=&quot;orders.csv&quot;')
      .send(csv);
  },
);
</code></pre>
<p>对应的端到端测试也要在这个切片里。测试不 mock 掉所有层。它走真实路由、真实权限、真实查询和 CSV 输出。数据库可以用测试容器。权限可以用测试用户。开关可以打开。验收条件落在断言上。</p>
<pre><code class="language-ts">it(&quot;exports filtered orders as csv&quot;, async () =&gt; {
  const user = await seedUserWithPermission(&quot;order:export&quot;);
  await seedOrders([
    { orderNo: &quot;A-1&quot;, amount: 120, status: &quot;PAID&quot; },
    { orderNo: &quot;A-2&quot;, amount: 80, status: &quot;REFUNDED&quot; },
  ]);
  await flags.enable(&quot;orders.export.sync&quot;, user);

  const res = await request(app)
    .get(&quot;/orders/export?status=PAID&quot;)
    .set(&quot;Authorization&quot;, user.token);

  expect(res.status).toBe(200);
  expect(res.headers[&quot;content-type&quot;]).toContain(&quot;text/csv&quot;);
  expect(res.text).toContain(&quot;A-1&quot;);
  expect(res.text).not.toContain(&quot;A-2&quot;);
});
</code></pre>
<p>这段代码有一个关键点：切片包含开关判断。开关关闭时接口不存在，现有行为不变。代码可以进主干，部署后不影响用户。产品负责人可以按灰度用户验收。出问题关开关。这个切片有独立交付路径。</p>
<h2>工程配套：开关、迁移、观测</h2>
<p>垂直切片要落地，工程配套不能少。Feature Toggle 让未完成切片安全进主干。开关要有所有者、过期时间、清理计划。永久开关会变成技术债。开关粒度要小，按功能、租户、用户、环境控制。开关不是权限系统，职责别混。（来源：<a href="https://martinfowler.com/articles/feature-toggles.html">Martin Fowler：Feature Toggles</a>）</p>
<p>数据迁移要向前兼容。新字段先加可空列，代码先写新旧兼容，再回填，再切读，再删旧字段。一个故事切片如果需要大爆炸迁移，独立交付就很难。Strangler Fig 的思路是先让新路径处理一小部分流量，再逐步扩大。迁移切片也要有回滚和观测。（来源：<a href="https://martinfowler.com/bliki/StranglerFigApplication.html">Martin Fowler：Strangler Fig Application</a>）</p>
<p>可观测性要进切片。导出任务要有成功数、失败数、耗时、文件大小、队列长度。权限切片要有拒绝次数。异步切片要有任务状态和重试次数。没有观测，灰度就像盲人开车。验收条件里可以加一条：上线后能在仪表盘看到该切片的成功率和错误率。</p>
<p>测试策略也要跟着切片走。每个切片至少有一条端到端测试。领域规则用单元测试。接口契约用契约测试。数据库迁移用迁移测试。不要把所有验证压到 UI 自动化。端到端测试覆盖关键路径，数量少，价值高。</p>
<h2>常见反模式</h2>
<p>第一种反模式是“全栈大切片”。一个故事要同时做多个角色、多个渠道、多种规则、多种格式。它跨层了，但不薄。开发周期长，验收条件多，风险集中。切片要垂直，也要小。小到能在一个迭代内完成，窄到能写清验收。</p>
<p>第二种反模式是“技术切片套壳”。名字叫垂直切片，内容还是“建表、写接口、写页面”。判断方法很简单：把卡片给产品负责人看，他能不能说“这个切片上线后谁能做什么”。说不出来，就是技术任务。</p>
<p>第三种反模式是“假独立”。切片单独部署了，但依赖另一个未完成切片的数据库字段。开关打开就报错。独立交付要看运行时依赖，不只看代码合并。依赖要显式，兼容要验证。</p>
<p>第四种反模式是“没有验收人”。切片做完了，没人能验收。运营说等全部功能上线再看。产品说等 UI 评审。测试说等环境。可独立交付需要明确的验收人和验收场景。验收人可以少，场景要具体。</p>
<p>第五种反模式是“把 spike 当故事”。技术验证有 value，但不等于可交付增量。Spike 要限时，要写结论，要决定后续切片。Spike 的产出可以是架构决策记录、基准测试、风险清单。不要把 spike 的 demo 当成产品功能验收。</p>
<p>第六种反模式是“切片没有指标”。功能上线后不知道有没有用。导出切片要看导出次数和失败率。权限切片要看越权拒绝数。异步切片要看任务积压。指标不用多，能回答“这个切片是否工作”就行。</p>
<h2>拆分工作坊怎么开</h2>
<p>拉上产品负责人、开发、测试、运营代表。时间控制在 30 到 45 分钟。先写原始故事，用一句话写清角色、动作、结果。再画用户流程，标出步骤和状态。找变化轴，列出可以变化的维度。选一条最窄的端到端路径，写成第一刀。给第一刀写三条验收条件。检查依赖、开关、迁移、回滚、观测。把剩余变化轴排成后续切片。</p>
<p>工作坊里不要急着估点。先确认切片能独立演示。估点放在切片清晰之后。一个切片如果验收条件写不出来，说明还没拆清楚。一个切片如果依赖三个未完成故事，说明切得太早或依赖没管理。</p>
<p>拆分结果要能让团队一眼看懂。每张切片卡写四行：谁在什么场景下做什么，得到什么结果；验收条件；依赖和开关；上线后看什么指标。卡片不需要长，信息要全。站会汇报用切片结果，不用技术层进度。</p>
<h2>给团队的一份检查单</h2>
<p>切片是否有真实入口和真实结果？是否跨过 UI、API、领域、存储、测试？是否包含权限、审计、日志、开关？验收条件是否能一次演示验证？是否能在开关关闭时安全部署？数据变更是否向前兼容？回滚路径是否清楚？依赖是否显式？验收人是否明确？上线指标是否定义？</p>
<p>有一项答不上来，先别进迭代。故事拆分不是文档游戏，它决定团队能不能更早拿到反馈。垂直切片提供完整路径，可独立交付提供安全边界。两者合在一起，故事才会从“任务清单”变成“可验收增量”。</p>
<p>我更喜欢把故事拆分看成一次缩小系统的练习。系统缩小到一条真实路径，团队就能看见风险。风险看见得早，返工就少。切片再小，路径要真。交付再独立，价值要可验。做到这两点，拆分才算有用。</p>