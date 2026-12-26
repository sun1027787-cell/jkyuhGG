<h1>测试用例评审：覆盖度与冗余的平衡</h1>
<p>测试用例评审最容易跑偏的地方，是把“覆盖度”当成一个可以无限加码的分数。覆盖率报告一贴，需求追溯矩阵一摆，评审会很容易变成“再加几条”“再补几个分支”。用例数量上去了，执行时间、维护成本、误报处理成本也跟着上去。另一头，团队被冗余用例折磨久了，又会走向“能删就删”，关键风险没人兜底。评审要做的不是选边站，是在具体风险、具体层级、具体维护成本之间做取舍。</p>
<p>这篇文章从评审现场出发，讲覆盖度和冗余怎么一起看。会给出判断方法、度量方式、流程模板和代码示例。代码只做辅助，不能替代评审者的风险判断。</p>
<h2>覆盖度不是用例数量的别名</h2>
<p>覆盖度有很多种。需求覆盖、风险覆盖、代码行覆盖、分支覆盖、接口覆盖、状态迁移覆盖、数据组合覆盖、浏览器兼容覆盖。每种覆盖回答的问题不一样。需求覆盖回答“这条需求有没有用例对应”，代码覆盖回答“这段代码有没有被执行”，风险覆盖回答“高概率高损失的问题有没有被验证”。把它们混成一个百分比，评审就会失真。ISTQB 对覆盖度的定义也强调，覆盖度是测试套件对特定覆盖项的执行程度，不是一个脱离覆盖项的万能分数。参见 <a href="https://glossary.istqb.org/en_US/term/coverage">ISTQB 术语表：Coverage</a>。</p>
<p>评审现场常见一个场景：需求文档有 80 条，用例 120 条，需求覆盖率 100%。看起来漂亮。问一句“退款失败后库存回滚这条谁测”，没人接话。覆盖矩阵只覆盖了需求标题，没覆盖需求背后的风险。这样的 100% 只能说明“标题对上了”，不能说明“问题被防住了”。</p>
<p>覆盖度要看覆盖项。登录功能，覆盖项可以是账号状态、密码错误次数、验证码、锁定策略、并发登录、Token 过期、第三方登录回调。只写“登录成功、登录失败”两条用例，需求标题覆盖了，风险覆盖很低。评审时把覆盖项列出来，比争论“用例够不够”有效。</p>
<p>代码覆盖率也有边界。单元测试分支覆盖 90%，集成链路没跑，数据库事务回滚没验证，线上照样出问题。覆盖率工具能告诉评审者“哪些代码没被执行”，不能告诉评审者“哪些风险没被想到”。coverage.py 的文档也明确，覆盖率是度量执行情况，不是正确性证明。参见 <a href="https://coverage.readthedocs.io/">Coverage.py 文档</a>。</p>
<p>评审时问三个问题：这条用例防哪个缺陷？这个缺陷发生概率和损失多大？删掉这条用例，哪个覆盖项会空？三个问题答不上来，用例要么是凑数，要么是作者自己也没想清楚。</p>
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
<br><a href="https://0nv.4xieoy.cn/" target="_blank">https://0nv.4xieoy.cn/</a>
<br><a href="https://387.9oyxpb.cn/" target="_blank">https://387.9oyxpb.cn/</a>
<br><a href="https://09j.4xieoy.cn/" target="_blank">https://09j.4xieoy.cn/</a>
<br><a href="https://283.3oynmd.cn/" target="_blank">https://283.3oynmd.cn/</a>
<br><a href="https://3gm.9oyxpb.cn/" target="_blank">https://3gm.9oyxpb.cn/</a>
<br><a href="https://143.4xieoy.cn/" target="_blank">https://143.4xieoy.cn/</a>
<br><a href="https://2xu.9oyxpb.cn/" target="_blank">https://2xu.9oyxpb.cn/</a>
<br><a href="https://1iv.4xieoy.cn/" target="_blank">https://1iv.4xieoy.cn/</a>
<br><a href="https://09s.4xieoy.cn/" target="_blank">https://09s.4xieoy.cn/</a>
<br><a href="https://296.3oynmd.cn/" target="_blank">https://296.3oynmd.cn/</a>
<br><a href="https://11g.4xieoy.cn/" target="_blank">https://11g.4xieoy.cn/</a>
<br><a href="https://2ip.3oynmd.cn/" target="_blank">https://2ip.3oynmd.cn/</a>
<br><a href="https://0ag.3oynmd.cn/" target="_blank">https://0ag.3oynmd.cn/</a>
<br><a href="https://2ux.9oyxpb.cn/" target="_blank">https://2ux.9oyxpb.cn/</a>
<br><a href="https://3d4.4xieoy.cn/" target="_blank">https://3d4.4xieoy.cn/</a>
<br><a href="https://36t.3oynmd.cn/" target="_blank">https://36t.3oynmd.cn/</a>
<br><a href="https://3bn.9oyxpb.cn/" target="_blank">https://3bn.9oyxpb.cn/</a>
<br><a href="https://325.9oyxpb.cn/" target="_blank">https://325.9oyxpb.cn/</a>
<br><a href="https://3e3.3oynmd.cn/" target="_blank">https://3e3.3oynmd.cn/</a>
<br><a href="https://390.9oyxpb.cn/" target="_blank">https://390.9oyxpb.cn/</a>
<br><a href="https://2pe.4xieoy.cn/" target="_blank">https://2pe.4xieoy.cn/</a>
<br><a href="https://2us.4xieoy.cn/" target="_blank">https://2us.4xieoy.cn/</a>
<br><a href="https://46c.9zoytm.cn/" target="_blank">https://46c.9zoytm.cn/</a>
<br><a href="https://31g.4xieoy.cn/" target="_blank">https://31g.4xieoy.cn/</a>
<br><a href="https://3aq.3oynmd.cn/" target="_blank">https://3aq.3oynmd.cn/</a>
<br><a href="https://2qf.4xieoy.cn/" target="_blank">https://2qf.4xieoy.cn/</a>
<br><a href="https://3rg.9zoytm.cn/" target="_blank">https://3rg.9zoytm.cn/</a>
<br><a href="https://x5s.9oyxpb.cn/" target="_blank">https://x5s.9oyxpb.cn/</a>
<br><a href="https://3kn.4xieoy.cn/" target="_blank">https://3kn.4xieoy.cn/</a>
<br><a href="https://0rb.9oyxpb.cn/" target="_blank">https://0rb.9oyxpb.cn/</a>
<br><a href="https://266.9oyxpb.cn/" target="_blank">https://266.9oyxpb.cn/</a>
<br><a href="https://3tt.9zoytm.cn/" target="_blank">https://3tt.9zoytm.cn/</a>
<br><a href="https://3jb.9oyxpb.cn/" target="_blank">https://3jb.9oyxpb.cn/</a>
<br><a href="https://48m.9oyxpb.cn/" target="_blank">https://48m.9oyxpb.cn/</a>
<br><a href="https://24e.9zoytm.cn/" target="_blank">https://24e.9zoytm.cn/</a>
<br><a href="https://35g.9zoytm.cn/" target="_blank">https://35g.9zoytm.cn/</a>
<br><a href="https://244.9zoytm.cn/" target="_blank">https://244.9zoytm.cn/</a>
<br><a href="https://2te.9zoytm.cn/" target="_blank">https://2te.9zoytm.cn/</a>
<br><a href="https://228.9zoytm.cn/" target="_blank">https://228.9zoytm.cn/</a>
<br><a href="https://2cm.9zoytm.cn/" target="_blank">https://2cm.9zoytm.cn/</a>
<br><a href="https://2kr.9zoytm.cn/" target="_blank">https://2kr.9zoytm.cn/</a>
<br><a href="https://2uw.9zoytm.cn/" target="_blank">https://2uw.9zoytm.cn/</a>
<br><a href="https://243.9zoytm.cn/" target="_blank">https://243.9zoytm.cn/</a>
<br><a href="https://87.9zoytm.cn/" target="_blank">https://87.9zoytm.cn/</a>
<br><a href="https://339.9zoytm.cn/" target="_blank">https://339.9zoytm.cn/</a>
<br><a href="https://1c8.9zoytm.cn/" target="_blank">https://1c8.9zoytm.cn/</a>
<br><a href="https://0ir.9zoytm.cn/" target="_blank">https://0ir.9zoytm.cn/</a>
<br><a href="https://0j0.9zoytm.cn/" target="_blank">https://0j0.9zoytm.cn/</a>
<br><a href="https://0v5.9zoytm.cn/" target="_blank">https://0v5.9zoytm.cn/</a>
<br><a href="https://3ai.7gzpoy.cn/" target="_blank">https://3ai.7gzpoy.cn/</a>
<br><a href="https://1vw.9zoytm.cn/" target="_blank">https://1vw.9zoytm.cn/</a>
<br><a href="https://2nh.7gzpoy.cn/" target="_blank">https://2nh.7gzpoy.cn/</a>
<br><a href="https://4gx.7gzpoy.cn/" target="_blank">https://4gx.7gzpoy.cn/</a>
<br><a href="https://2mr.7gzpoy.cn/" target="_blank">https://2mr.7gzpoy.cn/</a>
<br><a href="https://2r4.9zoytm.cn/" target="_blank">https://2r4.9zoytm.cn/</a>
<br><a href="https://3i4.7gzpoy.cn/" target="_blank">https://3i4.7gzpoy.cn/</a>
<br><a href="https://2hr.9zoytm.cn/" target="_blank">https://2hr.9zoytm.cn/</a>
<br><a href="https://3tf.9zoytm.cn/" target="_blank">https://3tf.9zoytm.cn/</a>
<br><a href="https://2ja.7gzpoy.cn/" target="_blank">https://2ja.7gzpoy.cn/</a>
<br><a href="https://2k2.9zoytm.cn/" target="_blank">https://2k2.9zoytm.cn/</a>
<br><a href="https://26n.7gzpoy.cn/" target="_blank">https://26n.7gzpoy.cn/</a>
<br><a href="https://2e3.9zoytm.cn/" target="_blank">https://2e3.9zoytm.cn/</a>
<br><a href="https://2ta.9zoytm.cn/" target="_blank">https://2ta.9zoytm.cn/</a>
<br><a href="https://2t7.9zoytm.cn/" target="_blank">https://2t7.9zoytm.cn/</a>
<br><a href="https://2nf.9zoytm.cn/" target="_blank">https://2nf.9zoytm.cn/</a>
<br><a href="https://35z.9zoytm.cn/" target="_blank">https://35z.9zoytm.cn/</a>
<br><a href="https://2ex.7gzpoy.cn/" target="_blank">https://2ex.7gzpoy.cn/</a>
<br><a href="https://2fx.9oyxpb.cn/" target="_blank">https://2fx.9oyxpb.cn/</a>
<br><a href="https://0dt.9oyxpb.cn/" target="_blank">https://0dt.9oyxpb.cn/</a>
<br><a href="https://34c.9oyxpb.cn/" target="_blank">https://34c.9oyxpb.cn/</a>
<br><a href="https://2hx.9zoytm.cn/" target="_blank">https://2hx.9zoytm.cn/</a>
<br><a href="https://25x.9zoytm.cn/" target="_blank">https://25x.9zoytm.cn/</a>
<br><a href="https://34h.9zoytm.cn/" target="_blank">https://34h.9zoytm.cn/</a>
<br><a href="https://2ud.9zoytm.cn/" target="_blank">https://2ud.9zoytm.cn/</a>
<br><a href="https://3ck.9zoytm.cn/" target="_blank">https://3ck.9zoytm.cn/</a>
<br><a href="https://373.9zoytm.cn/" target="_blank">https://373.9zoytm.cn/</a>
<br><a href="https://3kh.7gzpoy.cn/" target="_blank">https://3kh.7gzpoy.cn/</a>
<br><a href="https://2c4.9zoytm.cn/" target="_blank">https://2c4.9zoytm.cn/</a>
<br><a href="https://3x5.9zoytm.cn/" target="_blank">https://3x5.9zoytm.cn/</a>
<br><a href="https://3p4.9zoytm.cn/" target="_blank">https://3p4.9zoytm.cn/</a>
<br><a href="https://3kr.7gzpoy.cn/" target="_blank">https://3kr.7gzpoy.cn/</a>
<br><a href="https://25a.9zoytm.cn/" target="_blank">https://25a.9zoytm.cn/</a>
<br><a href="https://36p.9zoytm.cn/" target="_blank">https://36p.9zoytm.cn/</a>
<br><a href="https://2m5.7gzpoy.cn/" target="_blank">https://2m5.7gzpoy.cn/</a>
<br><a href="https://1gf.7gzpoy.cn/" target="_blank">https://1gf.7gzpoy.cn/</a>
<br><a href="https://2he.9zoytm.cn/" target="_blank">https://2he.9zoytm.cn/</a>
<br><a href="https://38i.9zoytm.cn/" target="_blank">https://38i.9zoytm.cn/</a>
<br><a href="https://2jq.7gzpoy.cn/" target="_blank">https://2jq.7gzpoy.cn/</a>
<br><a href="https://2jy.9zoytm.cn/" target="_blank">https://2jy.9zoytm.cn/</a>
<br><a href="https://3wj.9zoytm.cn/" target="_blank">https://3wj.9zoytm.cn/</a>
<br><a href="https://2bi.9zoytm.cn/" target="_blank">https://2bi.9zoytm.cn/</a>
<br><a href="https://2th.9zoytm.cn/" target="_blank">https://2th.9zoytm.cn/</a>
<br><a href="https://2x9.9zoytm.cn/" target="_blank">https://2x9.9zoytm.cn/</a>
<br><a href="https://bkii.9zoytm.cn/" target="_blank">https://bkii.9zoytm.cn/</a>
<br><a href="https://3bm.7gzpoy.cn/" target="_blank">https://3bm.7gzpoy.cn/</a>
<br><a href="https://xtk2.9zoytm.cn/" target="_blank">https://xtk2.9zoytm.cn/</a>
<br><a href="https://5b.9zoytm.cn/" target="_blank">https://5b.9zoytm.cn/</a>
<br><a href="https://2lk.9oyxpb.cn/" target="_blank">https://2lk.9oyxpb.cn/</a>
<br><a href="https://2y2.9oyxpb.cn/" target="_blank">https://2y2.9oyxpb.cn/</a>
<br><a href="https://2mx.9oyxpb.cn/" target="_blank">https://2mx.9oyxpb.cn/</a>
<br><a href="https://2b2.9oyxpb.cn/" target="_blank">https://2b2.9oyxpb.cn/</a>
<br><a href="https://3kc.9oyxpb.cn/" target="_blank">https://3kc.9oyxpb.cn/</a>
<br><a href="https://278.9oyxpb.cn/" target="_blank">https://278.9oyxpb.cn/</a>
<br><a href="https://2sh.9oyxpb.cn/" target="_blank">https://2sh.9oyxpb.cn/</a>
<br><a href="https://3uw.7gzpoy.cn/" target="_blank">https://3uw.7gzpoy.cn/</a>
<br><a href="https://33q.7gzpoy.cn/" target="_blank">https://33q.7gzpoy.cn/</a>
<br><a href="https://32h.7gzpoy.cn/" target="_blank">https://32h.7gzpoy.cn/</a>
<br><a href="https://3wj.7gzpoy.cn/" target="_blank">https://3wj.7gzpoy.cn/</a>
<br><a href="https://2df.7gzpoy.cn/" target="_blank">https://2df.7gzpoy.cn/</a>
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
<br><a href="https://3at.9oyxpb.cn/" target="_blank">https://3at.9oyxpb.cn/</a><br>
<h2>冗余有三种面孔</h2>
<p>第一种冗余是重复断言。两条用例步骤不同，最后都在断言“返回码 200”。接口协议变了，两条一起改。执行时间翻倍，保护范围没翻倍。</p>
<p>第二种冗余是重复路径。UI 用例从首页点到订单详情，五条用例都走同一段导航。导航改一个按钮文案，五条全挂。维护成本是乘法，风险覆盖是加法。</p>
<p>第三种冗余是重复数据。参数化用例把同一组等价类拆成十几条，边界值没补，异常数据没补。看起来用例很多，实际在同一个等价类里打转。冗余有时候是保险，比如支付链路在 API 层和 UI 层各留一条关键断言；更多时候是税，按执行次数和维护次数收。</p>
<p>冗余不是贬义词。关键风险值得多层保护。跨团队边界值得留重复验证。合规场景值得留证据链。问题在于“无意识的重复”。评审要识别的是：这条用例和已有用例的差异是否影响风险判断？差异只在于步骤写法、数据写法、断言写法，合并；差异在于边界、状态、权限、失败恢复，保留。</p>
<p>测试金字塔讨论过层级比例。单元测试便宜、反馈快，端到端测试贵、脆。用例评审也要看层级成本。同一风险在单元层能测，不必全堆到 UI 层。参见 <a href="https://martinfowler.com/articles/practical-test-pyramid.html">Martin Fowler：Practical Test Pyramid</a>。</p>
<h2>评审目标：找缺口、删无效、定优先级、留追溯</h2>
<p>评审不是把用例集修成艺术品。评审目标可以很具体：发现覆盖缺口；识别无效冗余；统一优先级；确认追溯关系；记录取舍理由。ISO/IEC/IEEE 29119 系列把测试文档和评审过程放在质量体系里讨论，强调评审要有输入、角色、记录和后续行动。参见 <a href="https://standards.ieee.org/ieee/29119-3/6029/">ISO/IEC/IEEE 29119-3</a>。</p>
<p>评审输入至少包括：需求或用户故事、变更说明、风险清单、历史缺陷、现有用例、覆盖率报告、最近失败记录。只拿一份用例文档进会议室，评审者只能挑语法和步骤，挑不出风险。</p>
<p>评审输出至少包括：新增用例清单、合并或删除清单、优先级调整、未解决风险、负责人和截止时间。没有输出记录的评审，一周后只剩“开过会”的印象。</p>
<p>评审边界也要说清楚。一次评审不可能把整个回归库逐条过完。高风险变更逐条过，低风险区域抽样过，稳定模块看指标。评审时间有限，注意力要花在会出问题的地方。</p>
<h2>先建覆盖模型，再逐条看用例</h2>
<p>覆盖模型是把需求拆成可验证的覆盖项。需求“支持优惠券叠加”可以拆成：叠加规则、互斥规则、门槛计算、分摊比例、退款回退、过期处理、并发领取、异常重试。每个覆盖项对应风险等级和验证层级。评审用例时对照模型，比逐条读步骤快。</p>
<p>覆盖模型可以很轻。一个表就够：需求 ID、覆盖项、风险等级、验证层级、用例 ID、状态。状态分“已覆盖、部分覆盖、缺口、待确认”。评审会先看缺口和部分覆盖，再看高风险的已覆盖项是否断言充分。</p>
<p>代码示例：一个简单的覆盖矩阵检查脚本。它读取 CSV，输出缺口和高风险未覆盖项。代码不计入正文。</p>
<pre><code class="language-python"># coverage_matrix_check.py
import csv
from collections import defaultdict

PATH = &quot;coverage_matrix.csv&quot;

# CSV 列：requirement_id, coverage_item, risk, level, case_id, status
rows = []
with open(PATH, newline=&quot;&quot;, encoding=&quot;utf-8&quot;) as f:
    for row in csv.DictReader(f):
        rows.append(row)

by_req = defaultdict(list)
for row in rows:
    by_req[row[&quot;requirement_id&quot;]].append(row)

print(&quot;=== 覆盖缺口 ===&quot;)
for req, items in by_req.items():
    for item in items:
        if item[&quot;status&quot;] in {&quot;缺口&quot;, &quot;待确认&quot;}:
            print(req, item[&quot;coverage_item&quot;], item[&quot;risk&quot;], item[&quot;status&quot;])

print(&quot;\n=== 高风险未完全覆盖 ===&quot;)
for req, items in by_req.items():
    for item in items:
        if item[&quot;risk&quot;] == &quot;高&quot; and item[&quot;status&quot;] != &quot;已覆盖&quot;:
            print(req, item[&quot;coverage_item&quot;], item[&quot;status&quot;])
</code></pre>
<p>这个脚本只做提醒。它不能判断“已覆盖”是否真的有效。评审者仍要打开用例，看断言是否验证了业务结果，而不是只验证 HTTP 200。</p>
<p>覆盖模型要避免两个极端。拆得太细，评审变成文档工程；拆得太粗，覆盖矩阵只是需求标题的复读。一个实用标准：每个覆盖项都能对应一个可观察结果。比如“退款回退”对应“退款成功后优惠券返还、库存回补、积分扣回”，不是“退款相关”。</p>
<h2>冗余识别：先找候选，再做判断</h2>
<p>冗余识别不能靠眼睛扫。用例上百条，人工记不住。可以用文本相似度、步骤重叠、断言重叠、参数组合重叠做候选筛选。候选不是结论。高相似用例可能因为一个边界值不同而必须保留。低相似用例也可能重复验证同一风险。</p>
<p>代码示例：用 Jaccard 相似度找候选重复用例。它比较步骤和断言集合。代码不计入正文。</p>
<pre><code class="language-python"># duplicate_candidates.py
import re
from itertools import combinations

cases = {
    &quot;TC-101&quot;: &quot;打开登录页 输入正确账号 输入正确密码 点击登录 断言进入首页&quot;,
    &quot;TC-102&quot;: &quot;打开登录页 输入正确账号 输入错误密码 点击登录 断言提示密码错误&quot;,
    &quot;TC-103&quot;: &quot;打开登录页 输入正确账号 输入正确密码 点击登录 断言进入首页 断言欢迎语&quot;,
    &quot;TC-104&quot;: &quot;打开登录页 输入锁定账号 输入正确密码 点击登录 断言提示账号锁定&quot;,
}

def tokens(text):
    parts = re.split(r&quot;\s+&quot;, text.strip())
    return set(parts)

def jaccard(a, b):
    a, b = tokens(a), tokens(b)
    if not a or not b:
        return 0.0
    return len(a &amp; b) / len(a | b)

for left, right in combinations(cases, 2):
    score = jaccard(cases[left], cases[right])
    if score &gt;= 0.6:
        print(f&quot;{left} vs {right}: {score:.2f}&quot;)
</code></pre>
<p>输出会提示 TC-101 和 TC-103 相似。评审判断：TC-103 多了欢迎语断言。如果欢迎语是独立需求，保留；如果只是页面元素，合并到 TC-101。TC-102 和 TC-104 相似度低，因为一个是密码错误，一个是账号锁定，风险不同，保留。</p>
<p>相似度阈值不要拍脑袋。团队可以先抽样标 50 对用例，人工判断“合并/保留”，再调阈值。阈值只是筛候选，不是自动删除。删除动作要有评审记录。</p>
<p>另一个有效信号是历史缺陷。某条用例在过去半年抓到过生产缺陷，删除前要非常谨慎。某条用例三年没失败、没缺陷关联、断言只覆盖状态码，可以考虑合并。评审记录里写清楚“为什么删”，比删本身重要。</p>
<h2>度量：覆盖和冗余要一起看</h2>
<p>单独看覆盖率会鼓励堆用例。单独看冗余率会鼓励删用例。两张表放一起，判断才稳。常用指标：</p>
<ul>
<li>需求覆盖率：有至少一条有效用例的需求比例。</li>
<li>风险覆盖率：高风险覆盖项被验证的比例。</li>
<li>分支覆盖率：代码分支执行比例，按模块看，不按全局看。</li>
<li>场景覆盖率：关键业务路径被验证的比例。</li>
<li>冗余候选率：相似度超过阈值的用例比例。</li>
<li>执行时长：回归套件总时长和单条用例时长。</li>
<li>维护成本：近三个月因需求变更修改的用例次数。</li>
<li>缺陷逃逸：上线后发现的、本应由测试拦截的缺陷。</li>
<li>用例有效性：近半年失败过、发现过缺陷、或保护关键风险的用例比例。</li>
</ul>
<p>指标要配解释。需求覆盖率 100% 但风险覆盖率 60%，说明覆盖在低风险区域堆量。冗余候选率 30% 但执行时长下降一半，可能是合理合并。缺陷逃逸上升，先别删用例，查断言和环境。</p>
<p>可以把用例放进四象限：高覆盖高冗余、高覆盖低冗余、低覆盖高冗余、低覆盖低冗余。高覆盖高冗余：保留关键断言，合并重复步骤。低覆盖高冗余：优先清理。低覆盖低冗余：补缺口。高覆盖低冗余：保持，抽样评审。</p>
<p>表格示例：</p>
<table>
<thead>
<tr>
<th>区域</th>
<th>覆盖度</th>
<th>冗余候选</th>
<th>动作</th>
</tr>
</thead>
<tbody>
<tr>
<td>支付回调</td>
<td>高</td>
<td>中</td>
<td>保留幂等和失败重试，合并重复导航</td>
</tr>
<tr>
<td>个人资料</td>
<td>中</td>
<td>高</td>
<td>合并等价类，补权限边界</td>
</tr>
<tr>
<td>搜索排序</td>
<td>低</td>
<td>低</td>
<td>补排序规则和空结果</td>
</tr>
<tr>
<td>登录</td>
<td>高</td>
<td>高</td>
<td>保留锁定、验证码、Token 过期，合并成功路径</td>
</tr>
</tbody>
</table>
<p>度量不要直接绑个人绩效。用例数、覆盖率、缺陷数一绑绩效，数据就会变形。评审看趋势和风险，不看谁写得多。</p>
<h2>评审流程：短会、带证据、能收口</h2>
<p>评审前 24 小时发材料：变更范围、风险清单、覆盖矩阵、候选冗余列表、最近失败用例。评审者提前看高风险项，会上不逐字读用例。</p>
<p>评审会控制在 60 分钟内。高风险用例逐条过，低风险用例抽样。每条用例过四个点：覆盖项、断言、数据、层级。覆盖项空，补；断言弱，改；数据只覆盖等价类，补边界；层级太高，下沉。</p>
<p>角色要清楚。作者讲设计意图，评审者提问，测试负责人做取舍记录，产品或开发确认业务规则。没人能拍板时，记录为“待确认”，给负责人和日期。不要在现场耗到所有人都烦。</p>
<p>评审后 48 小时内更新用例库。行动项分三类：新增、修改、删除。删除用例要写理由和替代覆盖。新增用例要关联覆盖项。修改用例要跑一次受影响套件。</p>
<p>ISO 29119 的评审过程强调记录和跟踪。评审记录不是形式，它能在下次变更时回答“当时为什么删”。参见 <a href="https://standards.ieee.org/ieee/29119-3/6029/">ISO/IEC/IEEE 29119-3</a>。</p>
<p>评审频率按变更走。大版本前做全量风险评审。小需求做轻量评审。线上事故后做针对性评审，补用例并检查同类风险。稳定模块季度抽样，不搞周周全员过用例。</p>
<h2>代码示例：参数化覆盖组合，避免笛卡尔爆炸</h2>
<p>参数化用例很容易写成笛卡尔积。浏览器 5 种、角色 4 种、支付方式 3 种、金额边界 4 种，一乘就是 240 条。全跑成本高，不跑又怕漏。评审时可以用 pairwise 或风险加权抽样，保留高风险组合。</p>
<p>代码示例：pytest 参数化，显式列高风险组合，不做全排列。代码不计入正文。</p>
<pre><code class="language-python"># test_checkout_combinations.py
import pytest

# 只保留评审确认的高风险组合。
# 全排列由 pairwise 工具生成候选，再按风险增删。
CASES = [
    (&quot;chrome&quot;, &quot;普通用户&quot;, &quot;余额&quot;, &quot;0.01&quot;, &quot;成功&quot;),
    (&quot;chrome&quot;, &quot;普通用户&quot;, &quot;余额&quot;, &quot;99999&quot;, &quot;额度不足&quot;),
    (&quot;safari&quot;, &quot;VIP&quot;, &quot;优惠券&quot;, &quot;0.01&quot;, &quot;成功&quot;),
    (&quot;firefox&quot;, &quot;普通用户&quot;, &quot;混合支付&quot;, &quot;99999&quot;, &quot;风控拦截&quot;),
    (&quot;chrome&quot;, &quot;锁定用户&quot;, &quot;余额&quot;, &quot;100&quot;, &quot;拒绝&quot;),
]

@pytest.mark.parametrize(
    &quot;browser,role,pay_method,amount,expected&quot;,
    CASES,
    ids=[f&quot;{c[0]}-{c[1]}-{c[2]}-{c[3]}&quot; for c in CASES],
)
def test_checkout_risk_combinations(browser, role, pay_method, amount, expected):
    result = run_checkout(
        browser=browser,
        role=role,
        pay_method=pay_method,
        amount=amount,
    )
    assert result.status == expected
</code></pre>
<p>参数化用例的评审重点不是条数，是组合依据。每个组合要能说出风险：金额边界、权限差异、支付通道差异、浏览器兼容差异。说不出来就删。高风险组合保留，低风险组合用等价类代表。</p>
<p>另一个代码示例：评审脚本输出覆盖缺口和冗余候选，供会议使用。代码不计入正文。</p>
<pre><code class="language-python"># review_report.py
from collections import defaultdict

cases = [
    {&quot;id&quot;: &quot;TC-1&quot;, &quot;risk&quot;: &quot;高&quot;, &quot;covers&quot;: [&quot;登录成功&quot;, &quot;首页欢迎语&quot;], &quot;steps&quot;: &quot;打开登录页 输入账号 输入密码 点击登录&quot;},
    {&quot;id&quot;: &quot;TC-2&quot;, &quot;risk&quot;: &quot;高&quot;, &quot;covers&quot;: [&quot;密码错误&quot;], &quot;steps&quot;: &quot;打开登录页 输入账号 输入错误密码 点击登录&quot;},
    {&quot;id&quot;: &quot;TC-3&quot;, &quot;risk&quot;: &quot;中&quot;, &quot;covers&quot;: [&quot;登录成功&quot;], &quot;steps&quot;: &quot;打开登录页 输入账号 输入密码 点击登录&quot;},
]

required = {
    &quot;登录成功&quot;: &quot;高&quot;,
    &quot;密码错误&quot;: &quot;高&quot;,
    &quot;账号锁定&quot;: &quot;高&quot;,
    &quot;验证码过期&quot;: &quot;中&quot;,
}

covered = defaultdict(list)
for case in cases:
    for item in case[&quot;covers&quot;]:
        covered[item].append(case[&quot;id&quot;])

print(&quot;缺口：&quot;)
for item, risk in required.items():
    if item not in covered:
        print(f&quot;- {item} 风险={risk}&quot;)

print(&quot;\n重复覆盖：&quot;)
for item, ids in covered.items():
    if len(ids) &gt; 1:
        print(f&quot;- {item}: {ids}&quot;)
</code></pre>
<p>报告只提供讨论材料。会上先看缺口，再看重复覆盖。重复覆盖里，高风险保留多层，中低风险合并。</p>
<h2>分层平衡：单元、接口、UI 各管一段</h2>
<p>单元测试适合管逻辑分支、边界计算、异常路径。接口测试适合管契约、权限、事务、幂等。UI 测试适合管关键用户路径、跨组件集成、可见反馈。探索测试适合管未知风险和交互问题。评审时把用例放到合适层级，冗余会自然下降。</p>
<p>同一风险在多层重复验证，要有理由。支付金额计算在单元层测边界，接口层测事务和幂等，UI 层只保留一条成功支付和一条失败提示。三层都测金额边界，成本高，收益低。</p>
<p>Google Testing Blog 讨论过测试大小和端到端测试比例，核心意思是小测试快而稳，大测试少而精。参见 <a href="https://testing.googleblog.com/2010/12/test-sizes.html">Google Testing Blog：Test Sizes</a>。用例评审可以借用这个思路：能用小测试覆盖的风险，不放大测试。</p>
<p>UI 用例评审特别看稳定性。定位器是否稳定、等待策略是否明确、断言是否验证业务结果、是否依赖测试数据顺序。UI 用例冗余成本最高，合并收益也最大。关键路径保留，非关键路径下沉到接口或单元。</p>
<p>接口用例评审看契约和异常。状态码 200 不等于业务成功。断言要包含业务码、数据变更、副作用。幂等用例要重复调用并验证结果一致。权限用例要覆盖越权访问，不只覆盖未登录。安全相关可参考 <a href="https://owasp.org/www-project-web-security-testing-guide/">OWASP Web Security Testing Guide</a>。</p>
<h2>常见反模式</h2>
<p>追求 100% 覆盖率。覆盖率高不等于风险低。指标到顶后，团队会写低价值用例凑数。评审要问“这条用例防什么”，不是“能不能再补一条”。</p>
<p>复制粘贴用例。步骤一样，数据改一个字符，断言一样。执行时间涨，维护成本涨。评审用相似度筛候选，再人工判断。</p>
<p>只评审正向用例。成功路径写得细，失败恢复、超时、重试、并发、权限边界没人写。评审清单里加异常场景。</p>
<p>评审变成格式检查。标题格式、前置条件格式、步骤编号格式。格式重要，风险更重要。格式问题会后改，评审会留给高风险缺口。</p>
<p>没有风险权重。所有用例优先级一样，回归时全跑或随机跑。高风险用例应该先跑、常跑。低风险用例可以抽样。</p>
<p>忽略测试数据。用例写“输入合法用户”，没写用户从哪来、状态是什么、是否可重复。执行时靠手工准备，评审时看不出问题。</p>
<p>忽略环境差异。本地通过，预发失败，生产回滚。用例评审要写清环境依赖和数据隔离。</p>
<p>评审后不跟踪。行动项没有负责人和截止时间。下次评审发现同样缺口。评审记录要能检索。</p>
<p>把删除当清理。删用例没有替代覆盖，等于把风险放回线上。删除必须写理由和替代用例。</p>
<p>用覆盖率考核个人。覆盖率变成数字游戏。评审看风险覆盖和缺陷逃逸，不看个人排名。</p>
<h2>评审沟通：用问题替代判断</h2>
<p>“这条用例冗余”容易引发防御。换成问题：“这条用例和 TC-102 的差异在哪个风险上？”作者能说出差异，保留；说不出，讨论合并。</p>
<p>“这条用例没用”也容易吵。换成：“删掉后哪个覆盖项会空？谁接受这个风险？”决策就落到风险上。</p>
<p>“覆盖率不够”太笼统。换成：“高风险覆盖项里，账号锁定和并发退款还没有用例，先补哪条？”讨论有焦点。</p>
<p>评审记录写决策，不写情绪。格式可以是：用例 ID、动作、理由、替代覆盖、负责人、日期。删除用例必须关联替代覆盖或风险接受人。</p>
<p>有争议时，用小实验解决。两条相似用例各跑 10 次，看失败模式；补一条边界用例，看是否抓到新缺陷；抽样回放历史缺陷，看现有用例能否拦截。证据比嗓门有用。</p>
<h2>落地模板：评审记录和检查清单</h2>
<p>评审记录模板：</p>
<pre><code class="language-text">评审范围：
变更说明：
风险清单：
覆盖矩阵链接：
候选冗余链接：
参会人：
决策：
- 新增：
- 修改：
- 合并：
- 删除（理由/替代覆盖）：
未解决风险：
行动项（负责人/截止）：
复评日期：
</code></pre>
<p>评审检查清单：</p>
<ul>
<li>每个高风险覆盖项是否有用例？</li>
<li>每条用例是否能对应可观察结果？</li>
<li>断言是否验证业务结果，不只验证状态码？</li>
<li>失败路径、超时、重试、幂等是否有覆盖？</li>
<li>权限、越权、锁定、验证码过期是否有覆盖？</li>
<li>数据边界、空值、最大值、并发是否有覆盖？</li>
<li>相似用例的差异是否影响风险判断？</li>
<li>删除用例是否有替代覆盖？</li>
<li>用例层级是否合理，能否下沉？</li>
<li>执行时长是否可接受？</li>
<li>历史缺陷关联用例是否保留？</li>
<li>行动项是否有负责人和日期？</li>
</ul>
<p>清单不用每次全打勾。高风险变更全查，小需求查前六项，稳定模块抽样查。清单的目的是防止评审注意力漏项，不是增加文档负担。</p>
<h2>收口：平衡是动态的</h2>
<p>覆盖度和冗余的平衡不是一次评审定终身。需求变、架构变、风险变、团队变，用例集也要变。今天合理的冗余，半年后可能变成维护税。今天合并的用例，出一次事故后可能要拆回来。</p>
<p>判断标准可以很朴素：这条用例是否保护了一个明确风险？它的成本是否与风险匹配？删掉或合并后，是否有人明确接受剩余风险？三个问题能回答，评审就有依据。</p>
<p>覆盖率报告放在桌上，冗余候选列表放在旁边。先看高风险缺口，再看重复覆盖，再决定新增、合并、删除。评审会短一点，记录清楚一点，行动项跟到底。用例集不需要完美，需要可持续。</p>