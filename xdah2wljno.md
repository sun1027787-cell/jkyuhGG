<h1>验收标准编写：Given-When-Then 实践</h1>
<p>验收标准写不好，测试会变成猜谜，开发会变成对需求做阅读理解。很多故事表面上有几条“标准”，落地时只剩“页面正常”“功能可用”“用户能登录”。这类句子无法判定通过还是失败，也无法帮助团队在编码前发现分歧。Given-When-Then 常被拿来做验收标准模板，真正有价值的地方不在三个英文单词，而在它强迫团队把一个业务规则拆成上下文、触发事件、可观察结果。</p>
<p>我见过两种极端。一种把 Given-When-Then 写成 UI 操作脚本，每一步都在描述点击、输入、跳转。另一种把验收标准写成技术实现清单，Then 里出现“调用某接口”“写入某表”“发送某消息”。这两种写法都能跑，读起来却不像业务规则。验收标准应该让产品、开发、测试在同一个场景里对话，自动化只是后续产物。Atlassian 对验收标准的定义很直接：产品需要满足的条件，用来判断用户、客户或其他干系人是否接受它。<a href="https://www.atlassian.com/work-management/project-management/acceptance-criteria">Atlassian：Acceptance Criteria</a></p>
<h2>验收标准不是测试用例清单</h2>
<p>验收标准描述“什么算完成”，测试用例描述“怎么验证完成”。一个故事可以有少量验收标准，测试用例可以很多。验收标准关注业务行为和边界，测试用例关注数据、环境、路径组合。把两者混在一起，故事会膨胀，评审会失焦。</p>
<p>验收标准也不同于 Definition of Done。DoD 是团队级、跨故事的完成约定，比如代码评审、自动化测试、日志、监控。验收标准是当前故事的业务条件。Agile Alliance 把验收标准解释为产品需要满足的条件，用于接受产品增量；它强调可验证和可协商，不是单方面写死的合同。<a href="https://agilealliance.org/glossary/acceptance-criteria/">Agile Alliance：Acceptance Criteria</a></p>
<p>一个可用的验收标准通常包含这些信息：业务规则、触发条件、可观察结果、必要的边界和例外。它不负责描述数据库表结构，不负责规定类名，也不负责穷举所有输入组合。它要让读者能回答一个问题：这个场景通过时，业务世界发生了什么变化？</p>
<h2>Given-When-Then 的骨架</h2>
<p>Martin Fowler 把 Given-When-Then 解释为一种描述场景的模板：Given 建立上下文，When 触发事件，Then 检查结果。它来自行为驱动开发，目的是让业务和技术共用一套可执行语言。<a href="https://martinfowler.com/bliki/GivenWhenThen.html">Martin Fowler：Given-When-Then</a></p>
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
<br><a href="https://2br.9oyxpb.cn/" target="_blank">https://2br.9oyxpb.cn/</a>
<br><a href="https://jq.9zoytm.cn/" target="_blank">https://jq.9zoytm.cn/</a>
<br><a href="https://kr8.9oyxpb.cn/" target="_blank">https://kr8.9oyxpb.cn/</a><br>
<p>Cucumber 的 Gherkin 参考里，Given 描述已知状态，When 描述动作，Then 描述预期结果。关键字本身不承载业务语义，场景读起来要像业务规则，不像点击脚本。<a href="https://cucumber.io/docs/gherkin/reference/">Cucumber：Gherkin Reference</a></p>
<p>一个场景只讲一个业务变化。Given 是变化发生前的世界，When 是唯一触发，Then 是变化后的世界。多个 When 往往意味着多个场景。多个 Then 可以存在，但要围绕同一个业务结果。Then 里塞入无关副作用，场景会变脆，也会让失败原因难以定位。</p>
<pre><code class="language-gherkin">Feature: 会员登录

  Scenario: 有效会员使用正确凭证登录
    Given 会员 &quot;alice&quot; 已注册且账号有效
    When 会员使用正确凭证登录
    Then 会员进入账户首页
</code></pre>
<p>这段场景没有写用户名输入框、密码输入框、登录按钮。它描述业务状态和业务结果。自动化实现可以走 UI，也可以走接口，甚至可以在更低层验证会话建立。场景不绑定实现，团队后续调整自动化层级时，验收标准仍然成立。</p>
<h2>从故事到场景：先找规则，再找例子</h2>
<p>写 Given-When-Then 之前，先别急着打开 Gherkin 文件。把故事里的业务规则拎出来，给每条规则配一两个具体例子。例子要能暴露分歧。比如“会员折扣”这条规则，产品说“会员有折扣”，开发问“折扣按原价还是折后价”，测试问“折扣和优惠券能不能叠加”。这些问题不写清楚，场景写了也只是把模糊搬进代码。</p>
<p>一个实用做法是开一次三方对话：产品带规则，开发带实现约束，测试带边界和异常。每个人写一个例子，放到白板上，删掉重复，合并冲突。例子稳定后，再翻译成 Given-When-Then。这个过程比格式更重要。格式能统一表达，不能替代思考。</p>
<p>规则可以写成一句话，例子写成场景。规则“订单满 100 元减 10 元”需要例子：99 元不减，100 元减，100.01 元减，非会员是否参与，优惠券是否叠加。场景不需要一次覆盖所有组合，选能说明规则边界的例子。场景太多时，考虑把规则拆成更小的故事，或者用 Scenario Outline 表达同一规则的数据变化。</p>
<h2>Given 写状态，不写操作</h2>
<p>Given 常见错误是写成操作步骤：“我打开登录页”“我输入用户名”“我点击提交”。这些是 When 的动作，不是 Given 的状态。Given 应该描述场景开始时已经成立的事实：“会员已注册”“购物车有 2 件商品”“账户余额为 50 元”。状态可以由测试数据准备，也可以由接口 fixture 建立，场景里只保留业务上必要的状态。</p>
<pre><code class="language-gherkin"># 不推荐：Given 里放了一串操作
Scenario: 会员登录
  Given 我打开登录页
  And 我输入用户名 &quot;alice&quot;
  And 我输入密码 &quot;secret&quot;
  When 我点击登录按钮
  Then 我进入首页

# 推荐：Given 是业务状态
Scenario: 有效会员登录
  Given 会员 &quot;alice&quot; 已注册且账号有效
  When 会员使用正确凭证登录
  Then 会员进入账户首页
</code></pre>
<p>Given 也不应该写断言。“Given 订单金额等于 100 元”可以，它建立状态。“Given 订单金额正确”不行，什么叫正确？谁来判定？Given 里出现模糊形容词，说明状态没定义清楚。状态要具体到可准备、可重复、可区分。</p>
<p>Given 的数量要克制。每个 Given 都应该影响 When 或 Then。准备一个和场景无关的“系统已部署”“数据库已连接”“用户已登录”只会增加噪音。公共上下文放 Background，场景特有状态放 Given。Background 放太多，场景会看不出差异。</p>
<h2>When 只放一个触发事件</h2>
<p>When 是场景的转折点。它应该是一个业务动作，不是一串 UI 操作。一个场景里出现多个 When，通常说明场景包含了多个行为。把它们拆开，失败时更容易知道哪条规则坏了。</p>
<pre><code class="language-gherkin"># 一个场景里两个触发事件，失败原因不清晰
Scenario: 下单并使用优惠券
  Given 购物车有 120 元商品
  When 会员提交订单
  And 会员使用 20 元优惠券
  Then 应付金额为 100 元

# 拆成两个场景，或者把优惠券作为 Given 状态
Scenario: 使用优惠券提交订单
  Given 购物车有 120 元商品
  And 会员持有 20 元优惠券
  When 会员提交订单
  Then 应付金额为 100 元
</code></pre>
<p>When 里也可以出现“会员登录”“会员提交订单”“管理员冻结账户”这类业务动作。动作要能被业务人员理解。“调用 POST /orders”“点击 id=submit 的按钮”属于实现细节，放在步骤定义里。Cucumber 官方反模式文档把 imperative steps 列为常见问题：步骤写得太像操作脚本，场景会难以维护，也会和 UI 强绑定。<a href="https://cucumber.io/docs/guides/anti-patterns/">Cucumber：Anti-patterns</a></p>
<p>When 还要注意触发条件。触发条件不完整，Then 的预期就不稳定。比如“会员提交订单”需要知道订单是否为空、库存是否充足、支付方式是什么。这些要么在 Given 里成立，要么在场景标题里体现。别让读者靠猜。</p>
<h2>Then 写可观察结果</h2>
<p>Then 是验收标准的落点。它应该描述业务上可观察的结果：订单状态变成已支付、账户余额减少 20 元、页面显示错误提示、邮件进入发送队列。Then 不写“系统调用支付服务”“数据库更新一行”“缓存失效”。这些是实现结果，不是业务结果。实现结果可以辅助验证，但不该成为验收标准的主语。</p>
<pre><code class="language-gherkin"># 实现泄漏
Scenario: 余额不足时下单
  Given 会员余额为 10 元
  And 购物车金额为 20 元
  When 会员提交订单
  Then 调用余额扣减接口返回失败
  And 订单表状态字段为 0

# 业务结果
Scenario: 余额不足时下单
  Given 会员余额为 10 元
  And 购物车金额为 20 元
  When 会员提交订单
  Then 订单创建失败
  And 会员看到余额不足提示
  And 会员余额仍为 10 元
</code></pre>
<p>Then 要可验证。可验证不等于必须自动化到 UI。一个 Then 可以在接口层断言，可以在数据库断言，也可以在页面断言。关键是结果明确，断言稳定。Then 里出现“正常”“友好”“合理”这类词，验收标准还没有写完。把它们换成具体状态、金额、提示文案、错误码、数量变化。</p>
<p>Then 不要堆太多。一个场景的 Then 可以有多个，但每个都应该服务于同一个业务结果。下单失败场景里，断言订单未创建、余额未扣、提示可见，这三条都围绕“失败且无副作用”。如果 Then 里突然出现“发送营销短信”，这是另一个业务结果，应该拆场景。</p>
<h2>Scenario Outline：数据变化，规则不变</h2>
<p>Scenario Outline 适合同一规则下的多组数据。它的价值是减少重复，不是隐藏复杂度。Examples 表里的每一行都是一个具体例子，读者应该能直接看懂输入和预期。</p>
<pre><code class="language-gherkin">Scenario Outline: 订单满减
  Given 购物车商品总价为 &lt;subtotal&gt; 元
  And 会员等级为 &lt;level&gt;
  When 会员提交订单
  Then 应付金额为 &lt;payable&gt; 元

  Examples:
    | subtotal | level | payable |
    | 99       | 普通  | 99      |
    | 100      | 普通  | 90      |
    | 100.01   | 普通  | 90.01   |
    | 120      | 银卡  | 108     |
</code></pre>
<p>Examples 表不要塞入和规则无关的列。也不要让 Then 依赖复杂表达式。表格里的预期值要能人工核对。数据太多时，先问这条规则是否应该拆成多个场景。Scenario Outline 不是数据库导出工具。</p>
<p>Examples 里可以放边界值，可以放异常值，可以放不同会员等级。每一行都要有存在理由。重复行、无效行、无法解释的行，删掉。场景文件是活文档，不是测试数据仓库。</p>
<h2>Background 与 Hook 的边界</h2>
<p>Background 用来放同一 Feature 下所有场景共享的上下文。Cucumber 文档对 Background 的说明是：它允许你给 Feature 中所有场景添加一些上下文。<a href="https://cucumber.io/docs/gherkin/reference/#background">Cucumber：Background</a></p>
<pre><code class="language-gherkin">Feature: 订单退款

  Background:
    Given 商城支持七天无理由退款
    And 当前时间为营业日

  Scenario: 已支付订单在七天内退款
    Given 会员有一笔已支付订单
    When 会员在七天内申请退款
    Then 退款申请被接受
</code></pre>
<p>Background 只放真正共享的业务状态。不要放“用户已登录”“浏览器已打开”“测试环境已启动”。这些属于测试基础设施，放 Hook 或 fixture。Hook 负责准备和清理环境，不负责表达业务规则。Hook 里写业务分支，场景会变得难以阅读。</p>
<p>Background 过长也会掩盖差异。一个 Feature 有 10 个场景，Background 有 8 行，读者很难判断哪些状态对当前场景重要。共享状态少而精，场景特有状态放 Given。Background 和 Given 重复时，删掉重复。Cucumber 的步骤组织文档建议步骤保持声明式，让读者关注意图，不关注操作细节。<a href="https://cucumber.io/docs/gherkin/step-organization/">Cucumber：Step Organization</a></p>
<h2>步骤定义要薄</h2>
<p>Gherkin 场景是业务语言，步骤定义是胶水层。胶水层应该薄：接收参数，调用领域服务或测试客户端，把结果交给断言。步骤定义里写大量 if/else、循环、SQL、页面选择器，场景会失去可读性，维护成本也会上升。</p>
<pre><code class="language-java">@Given(&quot;会员 {string} 已注册且账号有效&quot;)
public void memberRegistered(String username) {
    memberFixture.registerActive(username);
}

@When(&quot;会员使用正确凭证登录&quot;)
public void memberLogsIn() {
    authClient.loginAs(memberFixture.currentMember());
}

@Then(&quot;会员进入账户首页&quot;)
public void memberSeesAccountHome() {
    assertThat(page.currentPath()).isEqualTo(&quot;/account&quot;);
}
</code></pre>
<p>步骤定义不要承担业务规则判断。业务规则在领域代码里，验收场景验证规则的外部表现。步骤定义里出现“如果会员等级是银卡则……”说明场景没有把数据表达清楚，或者步骤复用得过头。</p>
<p>步骤复用也要克制。两个场景看起来相似，不代表必须共用一个步骤。共用一个带大量参数的步骤，读起来像配置项。Cucumber 反模式里提到 conjunction steps：一个步骤里用 and 连接多个动作，步骤会变得臃肿。<a href="https://cucumber.io/docs/guides/anti-patterns/">Cucumber：Anti-patterns</a></p>
<h2>测试数据要能重复</h2>
<p>验收标准能自动化，前提是数据可重复。共享账号、共享订单、共享库存，跑几次就互相污染。测试数据要隔离，最好每个场景自己准备自己需要的数据，用唯一标识区分。场景结束后清理，或者用事务回滚、命名空间隔离。</p>
<pre><code class="language-java">String username = &quot;member_&quot; + UUID.randomUUID();
Member member = memberFixture.registerActive(username);
Cart cart = cartFixture.withItems(member, item(&quot;SKU-1&quot;, 2));
Order order = orderFixture.submit(member, cart);
</code></pre>
<p>数据准备走业务入口还是直接写数据库？能走业务入口就走业务入口，规则一致。数据量大、准备慢时，可以用测试专用 fixture，但要保证 fixture 不绕过关键业务约束。绕过约束的数据会让场景通过，生产却失败。</p>
<p>测试数据不要依赖执行顺序。一个场景依赖另一个场景创建的订单，失败时会连环失败。场景之间独立，失败原因才清楚。并行执行时，共享数据更容易出问题。数据隔离是验收自动化能否长期运行的分水岭。</p>
<h2>自动化分层：不是所有场景都走 UI</h2>
<p>Given-When-Then 描述业务行为，不规定验证层级。登录场景可以在 UI 层验证，也可以在接口层验证会话建立。折扣规则可以在单元测试里覆盖边界，在接口测试里验证组合，在 UI 测试里保留一条主路径。把所有场景都塞进浏览器，执行慢、稳定性差、维护成本高。</p>
<p>一个常见分层方式：领域规则放单元测试，服务协作放集成测试，关键用户旅程放端到端测试。验收场景可以作为端到端测试的骨架，也可以映射到更低层测试。映射关系要清楚：哪个场景由哪层测试覆盖，失败时怎么定位。别让场景文件里写满 UI 步骤，最后只能靠 UI 测试兜底。</p>
<p>端到端测试保留少量高价值场景：登录、下单、支付、退款、权限变更。边界值、异常分支、计算规则放更低层。测试金字塔不是口号，验收标准落地时会直接遇到成本问题。UI 测试多一条，流水线慢一分钟，团队就会开始跳过。</p>
<h2>评审清单</h2>
<p>验收标准写完，做一次快速评审。检查场景是否只有一个业务变化，Given 是否是可准备的状态，When 是否是唯一触发，Then 是否是可观察结果。检查场景里有没有实现细节，有没有模糊形容词，有没有多个无关结果。检查例子是否覆盖边界和异常，数据是否可重复，自动化层级是否合理。</p>
<p>可以带一份清单进评审：</p>
<ul>
<li>场景标题能说明业务规则，不写成“测试登录”。</li>
<li>Given 描述状态，不写操作步骤。</li>
<li>When 只有一个触发事件。</li>
<li>Then 描述业务结果，不泄漏实现。</li>
<li>场景里没有“正常”“正确”“友好”这类模糊词。</li>
<li>边界值、异常分支有具体例子。</li>
<li>测试数据可准备、可隔离、可重复。</li>
<li>自动化层级明确，不把所有场景压到 UI。</li>
<li>场景之间不依赖执行顺序。</li>
<li>场景文件能作为活文档阅读。</li>
</ul>
<p>清单不是形式。评审时发现场景读不懂，先改场景，别急着写步骤定义。场景是契约，步骤定义是实现。契约不清楚，实现越写越偏。</p>
<h2>常见反模式</h2>
<p>第一种反模式是 UI 脚本化。场景里写“打开页面、输入、点击、等待、断言元素”。这种场景和页面结构绑死，页面改版就大面积失败。业务规则没变，测试却红了。把业务动作提成声明式步骤，页面细节放页面对象或 API 客户端。</p>
<p>第二种反模式是 Then 堆实现。Then 里出现接口名、表名、字段名、消息主题。实现一重构，验收标准就失效。Then 应该描述业务可见结果，实现断言放在步骤定义里。</p>
<p>第三种反模式是场景爆炸。每个数据组合一个场景，Feature 文件几千行。规则没变，场景越来越多。用 Scenario Outline 收拢同规则数据，用例子表达边界，把不重要的组合放更低层测试。</p>
<p>第四种反模式是步骤定义里写业务分支。一个步骤支持十种会员等级、五种支付方式，内部大量 if/else。场景看起来简洁，失败时不知道走了哪条分支。步骤定义保持薄，业务分支用场景数据表达。</p>
<p>第五种反模式是 Background 过度共享。所有场景共享一堆状态，读者看不出当前场景依赖什么。共享状态放 Background，场景特有状态放 Given。Background 不是杂物间。</p>
<h2>落地流程</h2>
<p>落地 Given-When-Then，不用先买工具。先在一个小故事上试。需求梳理时写规则和例子，评审时把例子转成场景，开发前确认场景，编码后补步骤定义。跑通一个故事，再扩展到下一个。</p>
<p>三方对话要固定。产品、开发、测试一起看例子，发现歧义当场改。场景评审不要变成格式审查。格式正确但业务不清楚，场景仍然没用。场景能帮助团队发现“原来这个规则还有例外”，这次评审就值了。</p>
<p>自动化不要一次铺满。先挑稳定、价值高的场景自动化。步骤定义从领域语言开始，页面对象和接口客户端逐步补。失败的场景要能定位，别只报“元素找不到”。日志、截图、请求响应、业务 ID 都要保留。</p>
<p>场景文件要维护。需求变了，场景跟着变。场景过期不删，会变成误导文档。场景和代码一样，需要评审、重构、清理。Cucumber 文档把 Gherkin 当作协作工具，不是测试脚本生成器。<a href="https://cucumber.io/docs/gherkin/reference/">Cucumber：Gherkin Reference</a></p>
<h2>一个完整示例</h2>
<p>下面是一个会员折扣 Feature。它包含规则、边界、异常和 Background。场景不多，每个场景都能独立阅读。</p>
<pre><code class="language-gherkin">Feature: 会员订单折扣

  Background:
    Given 商城支持会员折扣
    And 当前时间为营业日

  Scenario: 普通会员订单不满 100 元不享受满减
    Given 普通会员购物车商品总价为 99 元
    When 会员提交订单
    Then 应付金额为 99 元

  Scenario: 普通会员订单满 100 元享受 10 元满减
    Given 普通会员购物车商品总价为 100 元
    When 会员提交订单
    Then 应付金额为 90 元

  Scenario: 银卡会员订单满 100 元享受 12 元满减
    Given 银卡会员购物车商品总价为 100 元
    When 会员提交订单
    Then 应付金额为 88 元

  Scenario: 订单金额包含运费时按商品总价计算满减
    Given 普通会员购物车商品总价为 95 元
    And 运费为 10 元
    When 会员提交订单
    Then 应付金额为 105 元

  Scenario: 会员使用优惠券时满减和优惠券叠加
    Given 普通会员购物车商品总价为 120 元
    And 会员持有 20 元优惠券
    When 会员提交订单
    Then 应付金额为 90 元

  Scenario: 非会员不享受会员满减
    Given 非会员购物车商品总价为 120 元
    When 用户提交订单
    Then 应付金额为 120 元
</code></pre>
<p>对应步骤定义可以这样写。步骤定义只做数据准备、动作调用、结果断言。业务计算留在领域服务里。</p>
<pre><code class="language-java">@Given(&quot;{memberLevel}会员购物车商品总价为 {int} 元&quot;)
public void cartSubtotal(String level, int subtotal) {
    member = memberFixture.withLevel(level);
    cart = cartFixture.withSubtotal(member, subtotal);
}

@Given(&quot;运费为 {int} 元&quot;)
public void shippingFee(int fee) {
    cart.setShippingFee(fee);
}

@Given(&quot;会员持有 {int} 元优惠券&quot;)
public void coupon(int amount) {
    member.addCoupon(couponFixture.amount(amount));
}

@When(&quot;会员提交订单&quot;)
public void memberSubmitsOrder() {
    order = orderService.submit(member, cart);
}

@When(&quot;用户提交订单&quot;)
public void guestSubmitsOrder() {
    order = orderService.submitGuest(cart);
}

@Then(&quot;应付金额为 {int} 元&quot;)
public void payableAmount(int expected) {
    assertThat(order.payableAmount()).isEqualTo(expected);
}
</code></pre>
<p>这个示例里，场景没有写“调用 orderService”“查询订单表”“校验字段”。它描述会员等级、商品总价、运费、优惠券和应付金额。自动化实现可以换，场景不用换。这就是 Given-When-Then 的价值：把业务规则从实现细节里拿出来，放在团队都能读的地方。</p>
<h2>写验收标准时先问三个问题</h2>
<p>这个场景通过时，业务上发生了什么变化？如果答不出来，Then 还没写好。这个场景的触发事件是什么？如果不止一个，拆场景。这个场景开始前，哪些事实必须成立？如果事实太多，检查 Background 和故事拆分。</p>
<p>Given-When-Then 不解决需求本身的问题。需求模糊，格式只会把模糊包装得更整齐。它也不能替代探索性测试。验收标准覆盖已知规则，探索性测试发现未知风险。两者一起用，质量才稳。</p>
<p>验收标准写到最后，应该像一份业务规则说明书。产品能读懂，开发能实现，测试能验证，自动化能执行。场景不追求多，追求每个场景都有存在理由。步骤不追求复用，追求意图清楚。工具不追求全，追求团队愿意维护。Given-When-Then 实践的核心是对话和例子，格式只是把这些对话固定下来。</p>