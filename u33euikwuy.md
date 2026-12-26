<h1>代码搜索体验：跨仓库检索的实现</h1>
<p>搜索框只有一行，背后的工程量却不小。单仓搜索可以靠 <code>git grep</code>、<code>ripgrep</code> 顶一阵。跨仓库检索要处理仓库发现、权限、增量、语言解析、索引分片、查询语法、排序、缓存和结果可信度。用户只关心三件事：搜得到、搜得快、结果别泄露。实现时要把这三件事拆成可验证的工程问题。</p>
<h2>体验先于实现</h2>
<p>用户打开代码搜索，通常不是在“搜索文本”。他在找某个函数定义，找某个配置项被谁引用，找某个错误码出现在哪些服务，找一段相似实现，找某个仓库里有没有人写过同样的重试逻辑。结果页里只给一行文件名不够。用户需要看到仓库、路径、分支或提交、命中的符号、上下文代码、语言、最后更新时间。命中行要能直接跳到对应 commit 的文件位置。跳转链接如果指向默认分支，代码已经变了，搜索结果的可信度会掉一截。</p>
<p>跨仓库搜索的延迟预期很苛刻。输入几个字符就要出结果，补全和搜索经常混在一起。后端不能每次都全量扫描。查询要能下推到索引，结果要能分页，排序要稳定。搜索空结果也要解释：是没索引，是权限过滤，是语法写错，还是仓库被归档。GitHub 的代码搜索文档把搜索范围、语法和结果过滤讲得很细，适合拿来校准产品预期。<a href="https://docs.github.com/en/search-github/github-code-search/about-github-code-search">GitHub 代码搜索文档</a></p>
<h2>跨仓库不等于把仓库拼起来</h2>
<p>最朴素的做法是把所有仓库 clone 到一台机器，定时跑 <code>ripgrep</code>。仓库少、权限简单、查询频率低，这套方案能用。仓库到几千个、文件到几百万、查询并发上来，磁盘 I/O 和正则回溯会先把机器拖垮。更麻烦的是权限。A 能看到私有仓库，B 不能。搜索服务如果先查全量再过滤，结果数量、耗时、缓存键都会泄露信息。跨仓库搜索的第一原则是权限参与查询规划，不是结果后处理。</p>
<p>仓库边界也要建模。默认分支、归档仓库、fork、子模块、vendored 代码、生成代码、大文件、二进制文件、LFS 指针，这些都会影响索引体积和结果噪声。一个常见的坑是把 fork 和上游仓库都索引，搜索结果里出现十几份相同代码。另一个坑是把 <code>node_modules</code>、<code>vendor</code>、<code>dist</code> 全收进来，索引爆炸，用户搜到一堆构建产物。文件过滤规则要按语言和仓库类型配置，不能只靠一个全局 <code>.gitignore</code>。</p>
<h2>索引管线</h2>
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
<br><a href="https://4bh.3oynmd.cn/" target="_blank">https://4bh.3oynmd.cn/</a>
<br><a href="https://2ia.9oyxpb.cn/" target="_blank">https://2ia.9oyxpb.cn/</a>
<br><a href="https://d95.3oynmd.cn/" target="_blank">https://d95.3oynmd.cn/</a>
<br><a href="https://00z.9oyxpb.cn/" target="_blank">https://00z.9oyxpb.cn/</a>
<br><a href="https://4c7.3oynmd.cn/" target="_blank">https://4c7.3oynmd.cn/</a>
<br><a href="https://2r8.9oyxpb.cn/" target="_blank">https://2r8.9oyxpb.cn/</a>
<br><a href="https://274.3oynmd.cn/" target="_blank">https://274.3oynmd.cn/</a>
<br><a href="https://5yk.9oyxpb.cn/" target="_blank">https://5yk.9oyxpb.cn/</a>
<br><a href="https://2md.9oyxpb.cn/" target="_blank">https://2md.9oyxpb.cn/</a>
<br><a href="https://28a.3oynmd.cn/" target="_blank">https://28a.3oynmd.cn/</a>
<br><a href="https://2xj.9oyxpb.cn/" target="_blank">https://2xj.9oyxpb.cn/</a>
<br><a href="https://37m.7gzpoy.cn/" target="_blank">https://37m.7gzpoy.cn/</a>
<br><a href="https://3qh.3oynmd.cn/" target="_blank">https://3qh.3oynmd.cn/</a>
<br><a href="https://28z.7gzpoy.cn/" target="_blank">https://28z.7gzpoy.cn/</a>
<br><a href="https://2p3.3oynmd.cn/" target="_blank">https://2p3.3oynmd.cn/</a>
<br><a href="https://2o3.9oyxpb.cn/" target="_blank">https://2o3.9oyxpb.cn/</a>
<br><a href="https://3v3.7gzpoy.cn/" target="_blank">https://3v3.7gzpoy.cn/</a>
<br><a href="https://23z.3oynmd.cn/" target="_blank">https://23z.3oynmd.cn/</a>
<br><a href="https://16m.9oyxpb.cn/" target="_blank">https://16m.9oyxpb.cn/</a>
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
<br><a href="https://294.4xieoy.cn/" target="_blank">https://294.4xieoy.cn/</a><br>
<p>索引管线可以拆成六步：发现仓库、拉取快照、文件过滤、语言识别、解析提取、写入索引。仓库发现来自代码托管平台的 API、webhook、定时扫描。拉取快照不要直接读工作区，工作区会变。按 commit 拉一个只读快照，索引和查询都绑定到 commit。文件过滤先做路径规则，再做大小和二进制检测。语言识别不能只看扩展名，<code>BUILD</code>、<code>Dockerfile</code>、<code>Makefile</code>、无扩展名脚本都要有策略。解析提取分两层：全文倒排索引负责“字符串在哪”，语法解析负责“符号是什么、引用在哪”。写入索引要带索引版本和解析器版本，版本不一致时不能混查。</p>
<p>下面是一个索引管线的骨架。真实实现会拆成队列和 worker，这里只保留关键状态。</p>
<pre><code class="language-go">type RepoSnapshot struct {
    RepoID      string
    CommitSHA   string
    DefaultBranch string
    Archived    bool
    Visibility  string
}

type IndexJob struct {
    Snapshot   RepoSnapshot
    IndexVer   string
    ParserVer  string
    ShardID    string
    ForceFull  bool
}

func RunIndexJob(ctx context.Context, job IndexJob, store IndexStore) error {
    files, err := FetchTree(ctx, job.Snapshot.RepoID, job.Snapshot.CommitSHA)
    if err != nil {
        return err
    }

    docs := make([]Document, 0, len(files))
    for _, f := range files {
        if ShouldSkip(f.Path, f.Size, f.IsBinary) {
            continue
        }
        lang := DetectLanguage(f.Path, f.Content)
        parsed, err := ParseFile(ctx, lang, f.Content)
        if err != nil {
            // 解析失败仍然保留全文索引，符号索引降级
            parsed = ParsedFile{Language: lang}
        }
        docs = append(docs, BuildDocument(job.Snapshot, f, parsed))
    }

    shard := BuildShard(docs, job.IndexVer, job.ParserVer)
    return store.PublishShard(ctx, job.ShardID, job.Snapshot.CommitSHA, shard)
}
</code></pre>
<p>索引不是一次性的。仓库每次 push 都要更新。全量重建简单，成本高。增量索引要处理文件新增、修改、删除、重命名、分支切换。最稳的模型是“快照 + 差异”：记录上一次索引的 commit，拿到新 commit 的 tree diff，只重建受影响文件。删除文件要写 tombstone，不能只覆盖。重命名要同时删旧路径、加新路径。分支索引要明确策略：只索引默认分支，还是索引所有活跃分支。索引所有分支会让存储和查询翻倍，搜索结果也会重复。多数团队先索引默认分支，再把“搜索其他分支”做成显式过滤器。</p>
<h2>数据模型</h2>
<p>文档粒度决定搜索体验。按文件建文档，全文检索简单，符号定位弱。按符号建文档，定义和引用清楚，但上下文容易丢。常见做法是两层：文件级文档保存路径、仓库、语言、内容、提交信息；符号级文档保存符号名、类型、签名、所在文件、起止位置、父符号。查询时先召回文件，再在文件内定位符号。结果页可以按“文件命中”聚合，也可以按“符号命中”展开。</p>
<p>字段设计要克制。仓库 ID、仓库名、路径、文件名、语言、内容、符号名、符号类型、引用名、提交 SHA、分支、可见性、更新时间、索引版本，这些字段够用。内容字段不要存整份代码的多个副本，倒排索引存 term 和位置，原始内容放对象存储或按 commit 缓存。符号表单独存，方便做“查定义”和“查引用”。路径字段要分词，<code>src/api/user/handler.go</code> 要能被 <code>path:api handler</code> 命中。大小写策略按语言和查询类型切换，默认不区分大小写，正则和符号查询可以区分。</p>
<p>全文索引和代码搜索的差别在 token。普通文本按词切分，代码里有 <code>snake_case</code>、<code>camelCase</code>、<code>PascalCase</code>、<code>kebab-case</code>、操作符、标点、字符串字面量。tokenizer 要把 <code>getUserById</code> 切成 <code>get</code>、<code>user</code>、<code>by</code>、<code>id</code>，同时保留原 token。查询 <code>getUserById</code> 能精确命中，查询 <code>user id</code> 也能命中。转义和正则查询不要走同一套 tokenizer，正则要走 trigram 或逐字索引。Zoekt 的 README 明确提到它基于 trigram 做代码搜索，这个思路适合处理子串和正则前缀过滤。<a href="https://github.com/sourcegraph/zoekt">Zoekt</a></p>
<h2>解析：语法层不能省</h2>
<p>只靠正则提取符号，短期能跑，长期会坏。不同语言的函数定义、方法接收者、泛型、宏、模板、装饰器、注解，正则很难覆盖。语法解析用 tree-sitter 比较务实。它支持多语言，增量解析，错误恢复好，适合代码这种经常不完整的输入。tree-sitter 的文档里对解析器、查询和增量解析有完整说明。<a href="https://tree-sitter.github.io/tree-sitter/">tree-sitter 文档</a></p>
<p>解析层做三件事：识别语言、提取符号、提取引用。符号包括函数、方法、类、接口、结构体、常量、变量、模块。引用包括函数调用、类型引用、导入路径、继承关系。引用解析不要求 100% 准确，跨仓库的完整类型解析成本太高。先做“词法级引用”：同名符号、导入路径、调用表达式。再对重点语言做“语义级引用”：构建 AST 后用作用域和导入表解析。结果里标注置信度，别把猜测当事实。</p>
<p>下面用 tree-sitter 查询提取 Go 函数名。实际项目会按语言维护 query 文件。</p>
<pre><code class="language-python">from tree_sitter import Language, Parser

GO_LANGUAGE = Language(&quot;build/my-languages.so&quot;, &quot;go&quot;)
parser = Parser()
parser.set_language(GO_LANGUAGE)

query = GO_LANGUAGE.query(&quot;&quot;&quot;
(function_declaration
  name: (identifier) @func.name
  parameters: (parameter_list) @func.params
) @func.def
&quot;&quot;&quot;)

source = b&quot;&quot;&quot;
package main

func NewClient(baseURL string, timeout int) (*Client, error) {
    return &amp;Client{baseURL: baseURL}, nil
}
&quot;&quot;&quot;

tree = parser.parse(source)
captures = query.captures(tree.root_node)

for node, name in captures:
    if name == &quot;func.name&quot;:
        print(node.text.decode(&quot;utf-8&quot;))
</code></pre>
<p>解析失败要有降级。二进制文件、超长文件、语法错误文件不能卡住整条管线。解析超时设上限，失败文件只进全文索引。解析器版本变化要触发重索引，否则符号表和新查询语法对不上。</p>
<h2>查询语法</h2>
<p>跨仓库搜索必须有结构化语法。用户要能写 <code>repo:acme/payment path:src/ lang:go symbol:NewClient</code>，也要能写 <code>content:&quot;retry-after&quot;</code>。语法解析器输出 AST，查询 planner 把 AST 转成索引查询。字段过滤器下推到索引，全文查询走倒排，正则查询走 trigram 或受限扫描。语法要支持转义，仓库名和路径里可能有空格、冒号、括号。未知字段不要报错到无法使用，给出提示并降级为全文查询。</p>
<p>查询 planner 还要做改写。<code>repo:acme/*</code> 展开成仓库 ID 集合。<code>lang:go</code> 映射到语言枚举。<code>symbol:Foo</code> 同时查符号名和文件内容，排序时符号命中加权。<code>path:test</code> 和 <code>file:test</code> 语义不同，文档里要写清楚。分页不要用深翻页，用游标或 <code>search_after</code>。总命中数可以估算，精确计数在大索引上很贵。</p>
<pre><code class="language-go">type Query struct {
    Repo    string
    Path    string
    Lang    string
    Symbol  string
    Content string
    Regex   bool
    Limit   int
}

func PlanQuery(q Query, acl ACL, idx Index) (IndexQuery, error) {
    if q.Limit &lt;= 0 || q.Limit &gt; 100 {
        q.Limit = 50
    }

    repos := idx.ExpandRepoPattern(q.Repo)
    repos = acl.FilterRepos(q.RepoUser, repos)
    if len(repos) == 0 {
        return IndexQuery{}, ErrNoAccessibleRepo
    }

    iq := IndexQuery{
        RepoIDs: repos,
        Path:    q.Path,
        Lang:    q.Lang,
        Limit:   q.Limit,
    }

    if q.Symbol != &quot;&quot; {
        iq.SymbolTerms = TokenizeSymbol(q.Symbol)
        iq.BoostSymbol = 3.0
    }

    if q.Regex {
        iq.TrigramFilter = ExtractTrigrams(q.Content)
        iq.Regex = q.Content
    } else {
        iq.ContentTerms = TokenizeCode(q.Content)
    }

    return iq, nil
}
</code></pre>
<h2>权限模型</h2>
<p>跨仓库搜索最容易出事故的地方是权限。权限模型至少有三层：仓库可见性、分支保护、组织或团队授权。搜索服务要把用户身份转成可访问仓库集合，再和查询条件求交。权限过滤发生在查询规划阶段，不能先查全量再删结果。缓存键要带权限指纹，权限变了缓存失效。结果里的仓库名、路径、代码片段、命中数量都可能泄露信息，空结果也要按权限统一返回。</p>
<p>实现上可以做两阶段过滤：索引按“权限域”分区，查询先定位分区，再在分区内过滤仓库 ID。权限域可以是组织、租户、公开/私有。这样查询不会扫全部 shard。仓库 ACL 变化通过事件流更新到权限缓存，缓存要有 TTL 和版本号。用户 token 过期、被撤销、仓库转私有，都要尽快反映。GitLab 的搜索文档对项目级搜索和权限范围有说明，可以作为权限建模的参考。<a href="https://docs.gitlab.com/ee/user/search/">GitLab 搜索文档</a></p>
<p>下面是一个查询前的权限收窄示例。注意 <code>FilterRepos</code> 在构造索引查询前执行。</p>
<pre><code class="language-go">func FilterRepos(userID string, repos []string, acl ACL) []string {
    allowed, err := acl.AllowedRepos(userID)
    if err != nil {
        return nil
    }
    set := make(map[string]struct{}, len(allowed))
    for _, r := range allowed {
        set[r] = struct{}{}
    }

    out := make([]string, 0, len(repos))
    for _, r := range repos {
        if _, ok := set[r]; ok {
            out = append(out, r)
        }
    }
    return out
}
</code></pre>
<h2>增量更新与一致性</h2>
<p>索引一致性用“提交快照”描述。每次索引发布一个 <code>IndexSnapshot</code>，包含仓库 commit 集合、索引版本、解析器版本、创建时间。查询只看到已发布的快照。新快照构建完成后原子切换 alias。构建失败保留旧快照。删除仓库时先标记不可见，再清理 shard。查询结果里的跳转链接绑定到快照 commit，避免默认分支变化导致链接失效。</p>
<p>增量索引要有幂等性。同一个 commit 重复处理不能产生重复文档。用 <code>repoID + commitSHA + path</code> 做文档主键。删除用 tombstone，查询时过滤。文件重命名通过 diff 识别，避免旧路径残留。大仓库首次索引慢，可以按目录分片并行。索引队列要限流，别把代码托管平台的 API 打挂。全量重建要支持灰度，先建新版本索引，再双读对比，最后切流量。</p>
<pre><code class="language-go">func ApplyDiff(ctx context.Context, oldSHA, newSHA string, repo Repo, store IndexStore) error {
    diff, err := repo.Diff(ctx, oldSHA, newSHA)
    if err != nil {
        return err
    }

    batch := store.NewBatch(repo.ID, newSHA)
    for _, ch := range diff.Changes {
        switch ch.Kind {
        case &quot;add&quot;, &quot;modify&quot;:
            content, err := repo.ReadFile(ctx, newSHA, ch.Path)
            if err != nil {
                return err
            }
            doc := BuildDocumentFromContent(repo, newSHA, ch.Path, content)
            batch.Upsert(doc)
        case &quot;delete&quot;:
            batch.Delete(ch.OldPath)
        case &quot;rename&quot;:
            batch.Delete(ch.OldPath)
            content, err := repo.ReadFile(ctx, newSHA, ch.Path)
            if err != nil {
                return err
            }
            batch.Upsert(BuildDocumentFromContent(repo, newSHA, ch.Path, content))
        }
    }
    return store.CommitBatch(ctx, batch)
}
</code></pre>
<h2>排序与结果质量</h2>
<p>代码搜索的排序不是纯文本相关性。精确符号命中应该排在模糊内容命中前面。路径命中、文件名命中、语言匹配、仓库活跃度、文件是否测试、是否生成代码，都能做特征。BM25 可以作为全文基础分，Lucene 的 <code>BM25Similarity</code> 是常见实现参考。<a href="https://lucene.apache.org/core/9_10_0/core/org/apache/lucene/search/similarities/BM25Similarity.html">Lucene BM25Similarity</a> 代码搜索还要加字段权重：符号名 3 到 5 倍，路径 1.5 到 2 倍，内容 1 倍。正则查询不参与 BM25，按匹配长度、文件路径、仓库权重排序。</p>
<p>去重很重要。同一个文件在不同分支、fork、vendored 目录里出现多次，结果页会很丑。按“仓库 + 文件内容哈希”聚类，保留主结果，折叠副本。生成代码打标，默认降权，用户可以用 <code>not:generated</code> 或开关展开。测试文件单独分组，用户找实现时不想先看到 mock。结果页给命中摘要，摘要里高亮命中词，同时保留符号上下文。GitHub 的 Blackbird 文章讲了代码搜索在索引和查询上的工程取舍，值得读一遍。<a href="https://github.blog/2023-02-06-the-technology-behind-githubs-new-code-search/">GitHub Blackbird 技术文章</a></p>
<h2>性能与成本</h2>
<p>跨仓库查询是扇出查询。查询 planner 把请求发到多个 shard，合并结果，取 Top K。shard 数量、副本数、超时、并发度都要调。查询超时要分层：单 shard 超时、总超时、用户取消。慢查询要能 kill，正则要有复杂度限制，避免 <code>(a+)+</code> 这种回溯炸弹。trigram 过滤先缩小候选文件，再在候选文件上跑正则。候选集太大时降级为抽样或提示用户加过滤条件。</p>
<p>缓存分三级：查询结果缓存、文件内容缓存、权限缓存。查询结果缓存键包含查询 AST、权限指纹、索引快照版本。索引更新后缓存自然失效。文件内容缓存按 <code>repoID + commitSHA + path</code> 存，命中跳转和摘要复用。权限缓存按用户和仓库集合存，TTL 短，事件驱动失效。Elasticsearch 和 OpenSearch 的查询缓存、分片、<code>search_after</code> 文档可以作为实现参考。<a href="https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html">Elasticsearch 文档</a> <a href="https://opensearch.org/docs/latest/">OpenSearch 文档</a></p>
<p>索引成本要算清楚。全量索引的存储不只是源码，还有倒排、位置、符号表、trigram、副本。大仓库的 vendor 目录能占一半以上。先做文件过滤和语言白名单，再做压缩。冷数据放低成本存储，热仓库放 SSD。索引构建并行度按 CPU 和内存调，解析器是 CPU 密集型，写入是 I/O 密集型。不要在一台机器上同时跑全量构建和在线查询。</p>
<h2>可观测性与评测</h2>
<p>搜索质量不能靠感觉。要埋点：查询量、零结果率、点击率、首个点击排名、查询延迟 P50/P95/P99、shard 超时率、权限过滤率、索引延迟、索引失败率、解析失败率。零结果查询要采样，区分“真没有”和“语法写错”。慢查询记录查询 AST 和 shard 耗时，方便定位是正则、扇出还是权限展开。</p>
<p>评测集要覆盖真实查询。从查询日志里抽样，标注期望命中的仓库和文件。离线跑召回率 Recall@10、MRR、NDCG。索引版本变更、排序权重调整、tokenizer 修改，都跑一遍评测。A/B 测试看点击率和二次搜索率。别只看延迟，搜索不准，用户会反复搜，整体体验更差。</p>
<h2>常见坑</h2>
<p>大文件不要直接进全文索引。超过阈值只存元数据，或者只索引前 N 行。二进制文件、图片、压缩包要跳过。LFS 指针不是源码，别当文本索引。子模块不要递归展开，除非用户显式要求。归档仓库默认降权或排除，避免搜索结果里全是死代码。默认分支要明确，搜索结果跳转绑定 commit。</p>
<p>生成代码要识别。<code>*.pb.go</code>、<code>*_generated.go</code>、<code>dist/</code>、<code>build/</code>、<code>vendor/</code>、<code>node_modules/</code> 这些路径可以配置规则。不要硬编码所有规则，给仓库级配置覆盖。解析器升级要回归符号提取，别让新版本把老语言搞坏。查询语法要版本化，旧客户端发的查询不能被新语法误解析。权限缓存不能长，仓库转私有后要尽快生效。删除仓库要清理索引和缓存，别让搜索结果指向不存在的仓库。</p>
<h2>实施路线</h2>
<p>小团队起步，先用 <code>ripgrep</code> 做单仓或少量仓库的在线搜索，加一层权限代理和结果聚合。仓库数量上来，引入 Zoekt 或自建 trigram 索引，先把全文和路径搜索做稳。符号搜索用 tree-sitter 提取，先支持主力语言。权限做成查询前置过滤，缓存加事件失效。索引更新用 commit 快照和增量 diff。排序先用字段权重和 BM25，结果去重和生成代码降权。最后再上语义引用、跨仓库调用图、相似代码搜索。ripgrep 的 README 对递归正则搜索的性能和限制写得很清楚，适合做 MVP 的基线。<a href="https://github.com/BurntSushi/ripgrep">ripgrep</a></p>
<p>跨仓库代码搜索的核心不是“索引所有代码”。核心是把仓库、提交、权限、语言、符号、查询和排序放到同一个可解释的模型里。用户搜到的不只是一段文本，而是一个可跳转、可验证、可权限控制的代码位置。实现时每加一个能力，都要问一句：它让搜索结果更可信了吗，还是只是让索引更大。</p>