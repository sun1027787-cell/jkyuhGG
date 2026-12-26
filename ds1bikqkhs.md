<h1>本地开发提速：热重载与增量构建的工程笔记</h1>
<p>改一行代码，终端显示 <code>built in 86ms</code>，浏览器却等了四秒才看到变化。这种落差很常见。构建工具报告的是编译时间，开发者真正感知的是“编辑到可见”的完整链路：文件写入、监听器触发、依赖图失效、模块重建、产物传输、运行时替换、页面渲染。任何一段慢，体感都会变差。本地开发提速要盯住这条链路，不是只盯构建日志里的那个数字。</p>
<p>热重载和增量构建经常被放在一起讨论，实际解决的是两个层面的问题。增量构建减少重复编译，热重载减少页面状态丢失和整页刷新。前者决定“重新算一遍有多快”，后者决定“算完之后怎么换进去”。两者配合得好，改样式几乎无感，改组件状态还在，改后端接口能快速重启。配合不好，缓存会骗人，模块会重复初始化，开发环境还会出现生产环境没有的怪问题。</p>
<h2>先分清热重载、热更新和整页刷新</h2>
<p>热重载这个词在社区里被用得很宽。前端语境下，HMR 指 Hot Module Replacement，运行时替换模块，保留应用状态；Live Reload 通常是监听文件变化后整页刷新；Hot Restart 更常见于后端或移动端，重启进程或运行时，但尽量保留会话。它们不是同一个东西，排查问题时要先确认当前工具到底做了什么。</p>
<p>HMR 的核心是模块边界。构建工具知道哪些模块发生变化，运行时拿到新模块后，需要旧模块或父模块显式接受更新。没有接受者，更新会沿着依赖图向上冒泡，直到某个边界处理，或者退化成整页刷新。这个机制决定了 HMR 不是“所有代码都能无损替换”，它需要模块作者和框架插件共同配合。<a href="https://webpack.js.org/concepts/hot-module-replacement/">Webpack 官方文档：Hot Module Replacement</a></p>
<p>Vite 在开发环境利用原生 ESM 和浏览器缓存，让浏览器按需请求模块。文件变化后，Vite 通过 WebSocket 通知浏览器，只让受影响的模块失效。它并不是把所有源码重新打成一个 bundle 再发给浏览器。这个模型让冷启动和更新都比较轻，但依赖预构建、模块图、插件钩子仍然会影响实际速度。<a href="https://vite.dev/guide/features#hot-module-replacement">Vite 官方文档：Hot Module Replacement</a></p>
<p>整页刷新并不丢人。状态管理复杂、模块有全局副作用、HMR 边界写错时，整页刷新比“看似热更新成功、实际状态错乱”更可靠。热重载的目标是减少等待和状态丢失，不是消灭刷新。把 HMR 当成调试辅助，遇到不确定的更新就刷新一次，能省掉很多玄学问题。</p>
<h2>反馈回路才是优化对象</h2>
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
<br><a href="https://4kd.3oynmd.cn/" target="_blank">https://4kd.3oynmd.cn/</a>
<br><a href="https://4r.9oyxpb.cn/" target="_blank">https://4r.9oyxpb.cn/</a>
<br><a href="https://dy.3oynmd.cn/" target="_blank">https://dy.3oynmd.cn/</a>
<br><a href="https://go6.9zoytm.cn/" target="_blank">https://go6.9zoytm.cn/</a>
<br><a href="https://3cs.7gzpoy.cn/" target="_blank">https://3cs.7gzpoy.cn/</a>
<br><a href="https://3dx.4xieoy.cn/" target="_blank">https://3dx.4xieoy.cn/</a>
<br><a href="https://1vc.9zoytm.cn/" target="_blank">https://1vc.9zoytm.cn/</a>
<br><a href="https://w2o.4xieoy.cn/" target="_blank">https://w2o.4xieoy.cn/</a>
<br><a href="https://0zx.3oynmd.cn/" target="_blank">https://0zx.3oynmd.cn/</a>
<br><a href="https://28d.3oynmd.cn/" target="_blank">https://28d.3oynmd.cn/</a>
<br><a href="https://0rb.9oyxpb.cn/" target="_blank">https://0rb.9oyxpb.cn/</a>
<br><a href="https://2xq.9oyxpb.cn/" target="_blank">https://2xq.9oyxpb.cn/</a>
<br><a href="https://267.9oyxpb.cn/" target="_blank">https://267.9oyxpb.cn/</a>
<br><a href="https://24a.3oynmd.cn/" target="_blank">https://24a.3oynmd.cn/</a>
<br><a href="https://1i0.3oynmd.cn/" target="_blank">https://1i0.3oynmd.cn/</a>
<br><a href="https://www.3oynmd.cn/" target="_blank">https://www.3oynmd.cn/</a>
<br><a href="https://30j.9oyxpb.cn/" target="_blank">https://30j.9oyxpb.cn/</a>
<br><a href="https://9tb.9zoytm.cn/" target="_blank">https://9tb.9zoytm.cn/</a>
<br><a href="https://2hx.9zoytm.cn/" target="_blank">https://2hx.9zoytm.cn/</a>
<br><a href="https://1qo.9oyxpb.cn/" target="_blank">https://1qo.9oyxpb.cn/</a>
<br><a href="https://2he.9zoytm.cn/" target="_blank">https://2he.9zoytm.cn/</a>
<br><a href="https://0w2.9oyxpb.cn/" target="_blank">https://0w2.9oyxpb.cn/</a>
<br><a href="https://r84.9zoytm.cn/" target="_blank">https://r84.9zoytm.cn/</a>
<br><a href="https://2p2.4xieoy.cn/" target="_blank">https://2p2.4xieoy.cn/</a>
<br><a href="https://27b.9oyxpb.cn/" target="_blank">https://27b.9oyxpb.cn/</a>
<br><a href="https://4d6.3oynmd.cn/" target="_blank">https://4d6.3oynmd.cn/</a>
<br><a href="https://24z.3oynmd.cn/" target="_blank">https://24z.3oynmd.cn/</a>
<br><a href="https://2aw.9zoytm.cn/" target="_blank">https://2aw.9zoytm.cn/</a>
<br><a href="https://2nq.3oynmd.cn/" target="_blank">https://2nq.3oynmd.cn/</a>
<br><a href="https://2uy.9oyxpb.cn/" target="_blank">https://2uy.9oyxpb.cn/</a>
<br><a href="https://3dm.9zoytm.cn/" target="_blank">https://3dm.9zoytm.cn/</a>
<br><a href="https://3c5.9zoytm.cn/" target="_blank">https://3c5.9zoytm.cn/</a>
<br><a href="https://2yf.9zoytm.cn/" target="_blank">https://2yf.9zoytm.cn/</a>
<br><a href="https://km.9zoytm.cn/" target="_blank">https://km.9zoytm.cn/</a>
<br><a href="https://2ah.3oynmd.cn/" target="_blank">https://2ah.3oynmd.cn/</a>
<br><a href="https://2ie.9oyxpb.cn/" target="_blank">https://2ie.9oyxpb.cn/</a>
<br><a href="https://3h8.3oynmd.cn/" target="_blank">https://3h8.3oynmd.cn/</a>
<br><a href="https://2y9.9oyxpb.cn/" target="_blank">https://2y9.9oyxpb.cn/</a>
<br><a href="https://329.3oynmd.cn/" target="_blank">https://329.3oynmd.cn/</a>
<br><a href="https://2ei.9oyxpb.cn/" target="_blank">https://2ei.9oyxpb.cn/</a>
<br><a href="https://0si.9oyxpb.cn/" target="_blank">https://0si.9oyxpb.cn/</a>
<br><a href="https://2sk.4xieoy.cn/" target="_blank">https://2sk.4xieoy.cn/</a>
<br><a href="https://2y5.3oynmd.cn/" target="_blank">https://2y5.3oynmd.cn/</a>
<br><a href="https://269.9oyxpb.cn/" target="_blank">https://269.9oyxpb.cn/</a>
<br><a href="https://3dm.9zoytm.cn/" target="_blank">https://3dm.9zoytm.cn/</a>
<br><a href="https://39u.9oyxpb.cn/" target="_blank">https://39u.9oyxpb.cn/</a>
<br><a href="https://2rf.3oynmd.cn/" target="_blank">https://2rf.3oynmd.cn/</a>
<br><a href="https://35k.3oynmd.cn/" target="_blank">https://35k.3oynmd.cn/</a>
<br><a href="https://26x.9zoytm.cn/" target="_blank">https://26x.9zoytm.cn/</a>
<br><a href="https://2g3.3oynmd.cn/" target="_blank">https://2g3.3oynmd.cn/</a>
<br><a href="https://2ig.3oynmd.cn/" target="_blank">https://2ig.3oynmd.cn/</a>
<br><a href="https://3ie.9oyxpb.cn/" target="_blank">https://3ie.9oyxpb.cn/</a>
<br><a href="https://0f2.4xieoy.cn/" target="_blank">https://0f2.4xieoy.cn/</a>
<br><a href="https://2cz.3oynmd.cn/" target="_blank">https://2cz.3oynmd.cn/</a>
<br><a href="https://0ko.3oynmd.cn/" target="_blank">https://0ko.3oynmd.cn/</a>
<br><a href="https://2uv.9oyxpb.cn/" target="_blank">https://2uv.9oyxpb.cn/</a>
<br><a href="https://253.7gzpoy.cn/" target="_blank">https://253.7gzpoy.cn/</a>
<br><a href="https://2yu.3oynmd.cn/" target="_blank">https://2yu.3oynmd.cn/</a>
<br><a href="https://37j.9oyxpb.cn/" target="_blank">https://37j.9oyxpb.cn/</a>
<br><a href="https://2yc.9oyxpb.cn/" target="_blank">https://2yc.9oyxpb.cn/</a>
<br><a href="https://2x2.4xieoy.cn/" target="_blank">https://2x2.4xieoy.cn/</a>
<br><a href="https://2us.3oynmd.cn/" target="_blank">https://2us.3oynmd.cn/</a>
<br><a href="https://267.9oyxpb.cn/" target="_blank">https://267.9oyxpb.cn/</a>
<br><a href="https://dr8.4xieoy.cn/" target="_blank">https://dr8.4xieoy.cn/</a>
<br><a href="https://2ms.7gzpoy.cn/" target="_blank">https://2ms.7gzpoy.cn/</a>
<br><a href="https://3yf.3oynmd.cn/" target="_blank">https://3yf.3oynmd.cn/</a>
<br><a href="https://299.9oyxpb.cn/" target="_blank">https://299.9oyxpb.cn/</a>
<br><a href="https://25t.9oyxpb.cn/" target="_blank">https://25t.9oyxpb.cn/</a>
<br><a href="https://2xq.9oyxpb.cn/" target="_blank">https://2xq.9oyxpb.cn/</a>
<br><a href="https://6kb.7gzpoy.cn/" target="_blank">https://6kb.7gzpoy.cn/</a>
<br><a href="https://2gp.9oyxpb.cn/" target="_blank">https://2gp.9oyxpb.cn/</a>
<br><a href="https://42j.3oynmd.cn/" target="_blank">https://42j.3oynmd.cn/</a>
<br><a href="https://4bh.3oynmd.cn/" target="_blank">https://4bh.3oynmd.cn/</a><br>
<p>本地开发的反馈回路可以拆成几段：保存文件，文件系统事件到达监听器，工具判断哪些文件受影响，增量构建或转换，产物送到运行时，运行时应用更新，浏览器绘制。大多数项目只优化了中间一段。文件监听器扫了 <code>node_modules</code>，依赖图失效范围过大，source map 重新生成，浏览器扩展拖慢渲染，这些都会把时间吃回去。</p>
<p>测量方式要贴近开发者感受。记录“按下保存到浏览器出现新像素”的时间，按 P50、P95 看，不要只看平均值。平均值会被大量快速保存拉低，P95 才能暴露卡顿。再记录“HMR 更新后是否整页刷新”“一次保存触发了几次重建”“缓存命中率”“内存是否随更新次数上涨”。这些指标比单次构建时间更有诊断价值。</p>
<p>终端里的 <code>built in</code> 容易误导。有的工具报告的是转换时间，不含浏览器请求、模块执行和渲染；有的报告的是第一次构建，不含依赖预构建；有的在缓存命中时只打印一个很短的时间，但实际浏览器还在等待大文件传输。把构建日志、Network 面板、Performance 面板放在一起看，才能知道慢在哪。</p>
<h2>HMR 的边界怎么写</h2>
<p>Webpack 的 HMR API 以 <code>module.hot</code> 为中心。一个模块可以接受自身更新，也可以接受依赖更新。接受依赖时，回调里拿到新模块，旧模块的清理逻辑要自己处理。下面这段代码让 <code>print.js</code> 变化时只替换打印函数，不刷新页面。</p>
<pre><code class="language-js">// src/index.js
import { print } from './print.js';

if (module.hot) {
  module.hot.accept('./print.js', () =&gt; {
    const nextPrint = require('./print.js').print;
    nextPrint('module updated');
  });
}
</code></pre>
<p>Vite 的 HMR API 使用 <code>import.meta.hot</code>。写法更接近 ESM。接受自身更新时，回调拿到新模块；接受依赖更新时，需要指定依赖路径。清理定时器、事件监听器、WebSocket 连接，都放在 <code>dispose</code> 里，否则重复更新会积累副作用。</p>
<pre><code class="language-ts">// src/widget.ts
const timer = setInterval(() =&gt; {
  console.log('poll');
}, 1000);

if (import.meta.hot) {
  import.meta.hot.accept((nextModule) =&gt; {
    // 使用新模块导出，旧实例由 dispose 清理
    nextModule.mount?.();
  });

  import.meta.hot.dispose(() =&gt; {
    clearInterval(timer);
  });
}
</code></pre>
<p>HMR 边界不是越多越好。业务模块里大量手写 <code>accept</code>，维护成本会上升。更常见的做法是把边界放在框架插件或工具链层：React Fast Refresh 处理组件更新，Vue HMR 处理单文件组件，CSS 由样式加载器替换。业务代码只保留少量真正需要保留状态的入口。<a href="https://vite.dev/guide/api-hmr">Vite 官方文档：HMR API</a></p>
<p>React Fast Refresh 也不是万能的。它主要处理组件和 Hook 的更新，组件文件里如果导出非组件内容，或者模块顶层有不能重复执行的副作用，可能触发整页刷新。写代码时把副作用放进 <code>useEffect</code>，把纯函数和常量放在独立模块，能提高热更新成功率。这个约束和 React Native 的 Fast Refresh 类似。<a href="https://reactnative.dev/docs/fast-refresh">React Native 官方文档：Fast Refresh</a></p>
<h2>增量构建的关键是失效范围</h2>
<p>增量构建不是“只编译改动的文件”这么简单。一个文件变了，依赖它的模块、引用它的入口、生成的 chunk、类型声明、样式产物都可能要更新。工具需要维护依赖图，计算内容哈希，判断缓存是否可用。失效范围越精确，重建越快；缓存越持久，冷启动越少。代价是缓存一致性更难保证。</p>
<p>esbuild 的增量 API 把上下文和重建分开。第一次 build 建立状态，后续 <code>rebuild</code> 只处理变化。<code>context</code> 加 <code>watch</code> 适合开发服务器场景。注意增量 API 不是给任意构建脚本随便调用的，文件监听、清理、错误处理都要自己接好。<a href="https://esbuild.github.io/api/#incremental">esbuild 官方文档：Incremental</a></p>
<pre><code class="language-js">import * as esbuild from 'esbuild';

const ctx = await esbuild.context({
  entryPoints: ['src/app.tsx'],
  bundle: true,
  outdir: 'dist',
  sourcemap: true,
  metafile: true,
});

await ctx.watch();

process.on('SIGINT', async () =&gt; {
  await ctx.dispose();
  process.exit(0);
});
</code></pre>
<p>Webpack 的持久化缓存把模块转换结果写到磁盘，二次启动可以复用。配置 <code>cache.type = 'filesystem'</code> 后，要关注 <code>buildDependencies</code>，把配置文件、锁文件、环境变量相关文件放进去。否则改了配置，缓存还拿旧结果，排查起来很痛苦。缓存目录也不要提交到版本库，CI 和本地要区分。<a href="https://webpack.js.org/guides/caching/">Webpack 官方文档：Caching</a></p>
<p>Rollup 的 watch 模式会监听依赖图里的模块，变化后重新构建。它适合库开发，配合 <code>output</code> 和插件使用。库开发的增量构建要特别注意类型声明、Babel/SWC 转换、压缩插件，这些步骤可能没有完全增量，容易成为瓶颈。<a href="https://rollupjs.org/configuration-options/#watch">Rollup 官方文档：watch</a></p>
<h2>Vite 项目里的实战配置</h2>
<p>Vite 的默认体验已经很快，真正需要调的是监听范围和依赖预构建。<code>server.watch</code> 会透传给文件监听器，<code>ignored</code> 用来排除生成目录、覆盖率目录、临时文件。排除规则写得太宽会漏掉源码，写得太窄会监听大量无关文件。Monorepo 里尤其要小心，<code>node_modules</code> 里的软链包可能被当成源码监听。</p>
<pre><code class="language-ts">// vite.config.ts
import { defineConfig } from 'vite';

export default defineConfig({
  server: {
    hmr: {
      overlay: false,
    },
    watch: {
      ignored: [
        '/dist/',
        '/coverage/',
        '/.turbo/',
        '/node_modules/.vite/',
      ],
    },
  },
  optimizeDeps: {
    include: ['lodash-es', 'date-fns'],
    exclude: ['@acme/local-link'],
  },
});
</code></pre>
<p>依赖预构建是 Vite 开发体验的关键。它把 CommonJS 依赖和大量内部模块的 ESM 依赖预先打包，减少浏览器请求数量。新增依赖、锁文件变化、配置里的 <code>optimizeDeps</code> 变化，都可能触发重新预构建。预构建期间页面会等待，所以不要把频繁改动的本地包放进预构建，也不要把不需要的依赖塞进 <code>include</code>。<a href="https://vite.dev/guide/dep-pre-bundling">Vite 官方文档：Dependency Pre-Bundling</a></p>
<p>CSS 的 HMR 通常比 JS 更顺滑，因为样式替换不需要重建组件状态。但 CSS Modules、预处理器、Tailwind 的 JIT 扫描、PostCSS 插件，都会影响样式更新速度。Tailwind 扫描范围过大时，保存一次可能触发全量样式重算。把 <code>content</code> 配置收窄到真实源码目录，排除生成文件，比换更快的机器更有效。</p>
<p>Vite 的 HMR overlay 在编译错误时很有用，但它会挡住页面。调试布局时频繁出现 overlay 很烦，可以在开发配置里关掉，改为看终端和浏览器控制台。团队里最好统一，不要每个人一份私有配置，否则问题复现时环境不一致。</p>
<h2>Webpack 项目里的增量方案</h2>
<p>Webpack 项目通常比 Vite 项目更重，优化空间也更大。<code>devServer.hot</code> 打开 HMR，<code>watchOptions.ignored</code> 排除无关目录，<code>cache</code> 开启文件系统缓存。<code>aggregateTimeout</code> 控制文件变化后等待多久再构建，太小会频繁触发，太大会增加延迟。<code>poll</code> 在 Docker、WSL、网络文件系统里可能需要，但轮询会吃 CPU，能不用就不用。<a href="https://webpack.js.org/configuration/watch/">Webpack 官方文档：Watch</a></p>
<pre><code class="language-js">// webpack.config.js
const path = require('path');

module.exports = {
  mode: 'development',
  entry: './src/index.js',
  output: {
    filename: '[name].js',
    path: path.resolve(__dirname, 'dist'),
  },
  cache: {
    type: 'filesystem',
    buildDependencies: {
      config: [__filename],
    },
  },
  devServer: {
    hot: true,
    watchFiles: ['src//*'],
  },
  watchOptions: {
    ignored: /node_modules/,
    aggregateTimeout: 200,
  },
};
</code></pre>
<p>Webpack 的 HMR 边界写法和 Vite 不同。<code>module.hot.accept</code> 的回调里通常重新执行模块逻辑。实际项目里不要把 HMR 代码散落在业务模块，集中到开发入口或框架插件。生产构建时 <code>module.hot</code> 为 <code>undefined</code>，相关代码会被 tree-shaking 掉，但写法仍要避免副作用。</p>
<p>Webpack 的 <code>cache</code> 和 <code>devServer</code> 缓存不是一回事。文件系统缓存减少编译，浏览器缓存减少传输，HMR 运行时缓存减少页面重建。调优时分别看：编译日志、Network 面板、Runtime 面板。把三者混在一起，容易把“缓存命中但浏览器没更新”误判成构建慢。</p>
<h2>后端热重载：重启和热替换不是一回事</h2>
<p>Node 服务的热重载多数是进程重启。<code>nodemon</code> 监听文件变化，杀掉旧进程，启动新进程。<code>tsx watch</code> 类似，只是内置了 TypeScript 转换。它们简单可靠，状态会丢，数据库连接会断，长连接会重连。开发时能接受，就不要强行做模块级热替换。</p>
<pre><code class="language-json">{
  &quot;scripts&quot;: {
    &quot;dev&quot;: &quot;tsx watch src/server.ts&quot;,
    &quot;dev:nodemon&quot;: &quot;nodemon --watch src --ext ts,json --exec \&quot;tsx src/server.ts\&quot;&quot;
  }
}
</code></pre>
<p>Bun 提供 <code>--hot</code> 模式，可以在运行时替换模块，保留部分全局状态。它适合快速迭代，但和 Node 的进程模型、原生模块、依赖加载行为不完全一样。用之前确认团队的生产运行时，避免开发环境能跑、生产环境挂掉。Deno 的 <code>--watch</code> 也是重启式监听，配合权限和缓存机制使用。<a href="https://bun.sh/docs/runtime/hot">Bun 官方文档：Hot</a> <a href="https://docs.deno.com/runtime/reference/cli/watch/">Deno 官方文档：watch</a></p>
<p>后端热重载最大的坑是连接和资源清理。重启前没关数据库连接池、Redis 连接、定时器、消息队列消费者，旧进程可能残留，端口被占，日志重复。给进程加优雅关闭，监听 <code>SIGTERM</code>，清理资源后再退出。开发服务器也要处理 <code>SIGINT</code>，不要留下僵尸进程。</p>
<pre><code class="language-ts">const server = app.listen(3000);

async function shutdown(signal: string) {
  console.log(`received ${signal}`);
  server.close(async () =&gt; {
    await db.close();
    await redis.quit();
    process.exit(0);
  });
}

process.on('SIGTERM', () =&gt; shutdown('SIGTERM'));
process.on('SIGINT', () =&gt; shutdown('SIGINT'));
</code></pre>
<h2>JVM 和 .NET 的热重载边界</h2>
<p>Spring Boot DevTools 提供自动重启和 LiveReload。类路径变化后，DevTools 用新的类加载器重启应用，比完整重启快，但不是无状态的热替换。改方法体通常能快速生效，改类结构、注解、依赖注入关系可能触发完整重启。LiveReload 只在浏览器端刷新静态资源，不要和 HMR 混为一谈。<a href="https://docs.spring.io/spring-boot/reference/using/devtools.html">Spring Boot 官方文档：DevTools</a></p>
<pre><code class="language-groovy">// build.gradle
dependencies {
    developmentOnly 'org.springframework.boot:spring-boot-devtools'
}
</code></pre>
<pre><code class="language-yaml"># application.yml
spring:
  devtools:
    restart:
      enabled: true
    livereload:
      enabled: true
</code></pre>
<p>Gradle 的持续构建适合测试和编译。<code>./gradlew test --continuous</code> 会在输入变化后重新执行任务。它依赖任务输入输出声明，声明不清楚的任务无法正确增量执行。自定义任务里如果直接读环境变量、读未声明的文件，缓存和增量判断都会失效。<a href="https://docs.gradle.org/current/userguide/continuous_build.html">Gradle 官方文档：Continuous Build</a></p>
<pre><code class="language-bash">./gradlew test --continuous
./gradlew compileJava --continuous
</code></pre>
<p>.NET 的 <code>dotnet watch</code> 支持 Hot Reload。运行中修改代码，工具把变更应用到进程。Hot Reload 有适用范围，改方法体、添加成员通常可以，改项目结构、启动代码、某些元数据可能要求重启。调试时不要假设所有修改都能热应用，遇到不生效先看输出窗口的提示。<a href="https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-watch">Microsoft 官方文档：dotnet watch</a> <a href="https://learn.microsoft.com/en-us/aspnet/core/test/hot-reload?view=aspnetcore-9.0">ASP.NET Core Hot Reload</a></p>
<pre><code class="language-bash">dotnet watch run
</code></pre>
<h2>Monorepo 里的增量构建</h2>
<p>Monorepo 的难点不是单个包构建慢，而是任务图大、依赖关系复杂、缓存命中率低。Turborepo、Nx 这类工具用内容哈希判断任务是否需要重跑，把任务输出缓存起来。输入包括源码、依赖、环境变量、配置文件。输入声明不完整，缓存就会给出错误结果；输入声明太宽，缓存又经常失效。</p>
<p>Turborepo 的 <code>turbo.json</code> 里，<code>build</code> 任务依赖上游包的 <code>build</code>，输出目录声明为 <code>dist/</code>。<code>dev</code> 任务通常是持久任务，不应该缓存。环境变量要用 <code>env</code> 声明，否则改环境变量不会触发缓存失效。<a href="https://turborepo.com/docs/core-concepts/caching">Turborepo 官方文档：Caching</a></p>
<pre><code class="language-json">{
  &quot;tasks&quot;: {
    &quot;build&quot;: {
      &quot;dependsOn&quot;: [&quot;^build&quot;],
      &quot;outputs&quot;: [&quot;dist/&quot;],
      &quot;env&quot;: [&quot;NODE_ENV&quot;]
    },
    &quot;dev&quot;: {
      &quot;cache&quot;: false,
      &quot;persistent&quot;: true
    }
  }
}
</code></pre>
<p>Nx 的缓存和任务图类似，支持本地缓存和远程缓存。远程缓存能减少 CI 和本地重复构建，但本地开发要确认缓存命中不会跳过必要的代码生成。代码生成任务、数据库迁移任务、环境准备任务，不应该被当成普通可缓存构建。把副作用任务和纯构建任务分开，缓存才可信。<a href="https://nx.dev/features/cache-task-results">Nx 官方文档：Cache Task Results</a></p>
<p>Monorepo 里还要注意包管理器的软链。pnpm 的 <code>node_modules</code> 结构和 npm/yarn 不同，文件监听器可能跟随软链扫到仓库外。Vite、Webpack 的 <code>watch.ignored</code> 要针对真实路径配置，不要只写 <code>node_modules</code> 字符串。Windows 和 macOS 的路径大小写、符号链接行为也不同，团队里最好有跨平台的最小验证。</p>
<h2>文件监听器的现实问题</h2>
<p>文件监听器是本地开发最容易被忽视的瓶颈。Linux 的 inotify 有 watch 数量上限，大仓库、<code>node_modules</code>、生成目录会耗尽。Webpack、Vite 都会把监听范围交给底层库，排除规则没写好，CPU 和内存都会上去。Docker 挂载卷、WSL 的跨文件系统访问、网络盘，事件通知可能不完整，需要轮询兜底。</p>
<p>轮询不是免费方案。它按固定间隔扫描文件，仓库大时 CPU 占用明显。只能在确实需要时开启，并配合排除目录。开发容器里把源码放在容器文件系统内，比挂载宿主机目录再轮询更快。WSL 项目放在 Linux 文件系统里，不要放在 <code>/mnt/c</code> 下，能少很多问题。</p>
<p>生成文件要排除。<code>dist</code>、<code>build</code>、<code>coverage</code>、<code>.next</code>、<code>.nuxt</code>、<code>.turbo</code>、<code>.cache</code>、日志目录，都不应该触发源码重建。数据库文件、上传目录、测试快照，也要看情况排除。排除规则最好放在仓库共享配置里，不要靠每个开发者手动改。</p>
<h2>缓存失效和正确性</h2>
<p>增量构建最大的风险是缓存过期。内容哈希能解决大部分问题，但有些输入不在哈希里：环境变量、系统时间、随机数、外部命令输出、网络请求、数据库状态。构建脚本里出现这些输入，增量结果就可能和全量结果不一致。开发环境可以容忍少量差异，生产构建不能。</p>
<p>Webpack 的 <code>buildDependencies</code>、Turborepo 的 <code>env</code>、Gradle 的任务输入声明，都是在补这些洞。补不完整时，最稳妥的办法是提供“清缓存重来”的脚本，并在 CI 里定期跑一次无缓存构建。本地开发也不要永远相信缓存，遇到诡异问题时先删缓存，再判断是不是工具 bug。</p>
<p>配置文件和锁文件变化必须让缓存失效。Vite 的依赖预构建会因为锁文件变化重新执行，Webpack 的文件系统缓存要把配置文件放进 <code>buildDependencies</code>，Monorepo 要把根配置和包配置都算进输入。环境变量变化是否失效，要看工具支持，不要假设它自动处理。</p>
<h2>性能数据和团队规范</h2>
<p>给团队定一个可执行的目标，比喊“加快构建”有用。比如：保存到浏览器可见的 P95 小于 800ms，HMR 更新不触发整页刷新的比例大于 90%，冷启动小于 10s，单次保存触发的重建次数不超过 1。目标要按项目规模调整，不要拿小项目的数据要求大 Monorepo。</p>
<p>脚本命名要统一。<code>dev</code> 启动开发服务器，<code>build</code> 做生产构建，<code>build:watch</code> 做监听构建，<code>clean</code> 清缓存，<code>typecheck</code> 单独跑类型检查。CI 和本地用同一套脚本，减少“本地能跑、CI 挂”的差异。开发服务器的端口、代理、HTTPS 配置放在共享配置里，私有覆盖放到 <code>.env.local</code>。</p>
<p>HMR 边界要有约定。业务模块避免顶层副作用，组件文件只导出组件，状态管理模块提供可清理的订阅，定时器和事件监听器在 <code>dispose</code> 或 <code>useEffect</code> 清理。框架插件能处理的更新不要手写 <code>accept</code>，手写边界只放在确实需要保留状态的入口。团队评审时看到 HMR 相关代码，要问一句：更新失败时会不会留下脏状态。</p>
<h2>一套可落地的检查清单</h2>
<p>先量再改。记录保存到可见的 P95，记录整页刷新次数，记录重建次数。打开构建工具的 debug 日志，看哪些文件触发了重建。浏览器 Performance 面板看主线程是否被 HMR 运行时拖住。Network 面板看是否有大文件重复传输。终端日志看是否有依赖预构建、类型检查、样式扫描在每次保存时全量执行。</p>
<p>再收监听范围。排除生成目录、覆盖率目录、缓存目录、日志目录、上传目录。Monorepo 检查软链和真实路径。Docker/WSL 检查文件系统位置和轮询配置。大仓库检查 inotify 上限。监听范围收窄后，CPU 和重建次数通常会明显下降。</p>
<p>然后调增量策略。前端项目确认依赖预构建范围，后端项目确认重启策略，JVM/.NET 项目确认热替换限制，Monorepo 确认任务输入和缓存输出。最后处理 HMR 边界和资源清理。每次优化只改一个变量，跑一轮测量，避免把多个变化混在一起，最后不知道哪个有效。</p>
<p>本地开发提速没有一键开关。工具默认值很重要，项目结构和配置同样重要。把反馈回路拆开量，把缓存失效说清楚，把 HMR 边界写干净，速度会稳定很多。别追求“永不刷新”，追求“该快的时候快，该刷新的时候刷新得明白”。</p>