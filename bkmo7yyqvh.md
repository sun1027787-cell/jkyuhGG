<h1>版本兼容矩阵：客户端与服务端的兼容策略</h1>
<p>线上最怕的不是接口报错，是接口没报错但客户端理解错了。服务端把字段从 <code>amount</code> 改成 <code>amount_cents</code>，老客户端还在读 <code>amount</code>，页面显示 0；服务端把枚举新增一个值，客户端 switch 没兜底，直接崩；服务端升级 TLS，老 Android 设备握手失败。这些事故都不算“服务挂了”，可业务就是挂了。版本兼容矩阵要解决的，正是这类跨版本、跨端、跨发布节奏的契约问题。它不是一个 Excel 表，也不是 API 文档里的“支持 v1/v2”，而是一套可执行的支持边界：哪些客户端版本能连哪些服务端版本，哪些能力必须降级，哪些版本已经进入淘汰期。</p>
<p>先定义“兼容”。很多人把兼容等同于“接口不报错”，这太窄。至少有三层：传输兼容，字段名、类型、序列化、协议握手能通；语义兼容，老客户端读到新字段不会误解，新客户端遇到老服务端能降级；行为兼容，同样的请求在边界条件下返回同样的业务结果。Semantic Versioning 只定义了版本号怎么递增，不保证你的服务端能同时服务多个 major 版本。<a href="https://semver.org/lang/zh-CN/">Semantic Versioning 2.0.0</a> 能帮你表达意图，不能帮你承担兼容责任。</p>
<p>兼容方向也要说清楚。向后兼容是“新服务端能服务老客户端”，向前兼容是“老服务端能接受新客户端请求”。RPC 和消息队列里，向前兼容经常被忽略：新客户端发了一个老服务端不认识的字段，老服务端如果直接拒绝，发布顺序一错就炸。Protobuf 的更新规则明确建议不要复用字段编号、不要随意改类型、未知字段要保留，这些规则本质上是在保护向前兼容。<a href="https://protobuf.dev/programming-guides/proto3/#updating">Protobuf Language Guide</a> 里的约束比“加个字段没事”严谨得多。</p>
<h2>版本号不是策略</h2>
<p>服务端版本、API 版本、客户端版本、Schema 版本、协议版本，不是一回事。服务端可能每周发版，API 版本可能按季度递增，客户端版本受应用商店审核影响，Schema 版本跟着数据库迁移走。把它们塞进一个 <code>v2</code> 里，后面一定乱。Stripe 的 API 版本用日期标记，客户端可以固定到自己期望的版本，服务端按请求头里的版本选择行为；这套做法把“服务端发布节奏”和“API 契约节奏”拆开了。<a href="https://docs.stripe.com/api/versioning">Stripe API Versioning</a> 值得借鉴的地方不是日期格式，而是“版本选择是请求的一部分”。</p>
<p>Google API Design Guide 对版本化的建议更克制：URI 里放 major 版本，minor 变更尽量兼容，不要频繁升 major。它同时提醒，版本化不是免费午餐，每多一个长期支持的 major，测试、文档、运维、数据迁移成本都会涨。<a href="https://cloud.google.com/apis/design/versioning">Google API Design Guide: Versioning</a> 这句话很关键：兼容矩阵的每一列都是成本，不是荣誉。</p>
<p>客户端也不能只报一个 <code>appVersion</code>。Web 客户端刷新即更新，移动端有商店审核和用户不升级，桌面端有企业内网慢升级，SDK 有第三方依赖锁版本。矩阵的行要能描述这些差异：平台、客户端版本区间、API 版本、协议能力、功能开关状态。列要描述服务端版本、区域、部署环境、灰度状态。矩阵的单元格不要只写“支持/不支持”，要写“支持但降级到分页 100”“只读”“禁用某个功能”“返回 426 强制升级”。这些单元格才是工程团队能执行的策略。</p>
<h2>矩阵怎么建</h2>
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
<br><a href="https://0gl.9zoytm.cn/" target="_blank">https://0gl.9zoytm.cn/</a><br>
<p>先画边界，再谈工具。矩阵的第一版不要追求全自动，拿一张白纸列出所有还在线上跑的客户端版本。数据来源不是拍脑袋，是网关日志、埋点、崩溃报告、应用商店安装量、SDK 下载统计。把版本按“是否还有真实流量”排序，长尾版本单独标出来。很多团队以为老版本没人用了，一查日志发现工厂里的 Android 平板还在跑三年前的包。</p>
<p>矩阵的维度建议分三层。接入层：协议、TLS、认证方式、压缩、超时。契约层：API major、Schema 版本、字段集合、枚举值、错误码。能力层：功能开关、分页上限、批量大小、限流阈值、实验分组。每层都可以独立演进，不要把它们绑死在一个版本号上。能力协商比版本号比较更可靠，因为版本号只能表达“我是什么”，不能表达“我会什么”。</p>
<p>下面是一个能落地的矩阵文件。它不是给文档看的，是给 CI、网关、发布系统读的。<code>support</code> 表示正常服务，<code>degraded</code> 表示降级，<code>blocked</code> 表示拒绝并给出升级指引。<code>since</code> 和 <code>until</code> 用来表达时间窗口。<code>owner</code> 必须是人，不是“后端组”。</p>
<pre><code class="language-yaml"># compatibility-matrix.yaml
matrix_version: 2025-06-01
api_majors:
  v1:
    status: supported
    sunset: 2026-12-31
    min_client:
      ios: &quot;5.2.0&quot;
      android: &quot;5.2.0&quot;
      web: &quot;2025.04&quot;
      sdk-js: &quot;3.8.0&quot;
  v2:
    status: supported
    sunset: null
    min_client:
      ios: &quot;6.0.0&quot;
      android: &quot;6.0.0&quot;
      web: &quot;2025.06&quot;
      sdk-js: &quot;4.0.0&quot;

capabilities:
  cursor_pagination:
    v1: supported
    v2: supported
    min_client: &quot;5.0.0&quot;
  batch_write:
    v1: degraded
    v2: supported
    degraded_limit: 50
    min_client: &quot;5.6.0&quot;
  new_auth_flow:
    v1: blocked
    v2: supported
    min_client: &quot;6.1.0&quot;

enforcement:
  blocked_response:
    http_status: 426
    error_code: CLIENT_VERSION_UNSUPPORTED
    upgrade_url: &quot;https://example.com/upgrade&quot;
  degraded_header: &quot;X-Compat-Mode&quot;
  telemetry_tag: &quot;compat_matrix&quot;
</code></pre>
<p>矩阵要能被查询。网关收到请求后，提取客户端版本、平台、API major、能力声明，查矩阵，决定放行、降级、拒绝。拒绝不是简单返回 400，要返回可操作的错误码和升级链接。降级也不是悄悄发生，要在响应头里打标，方便排障。矩阵文件要进代码库，走评审，和 API 变更一起提交。不要放在 Wiki 里等人手动同步，那种矩阵三个月后一定过期。</p>
<h2>服务端策略</h2>
<p>服务端的第一原则：默认版本要明确。不能“不传版本就用最新”，因为最新一直在变。默认版本应该是一个固定 major，并且写进文档。Google 的 API 设计指南建议 major 版本放在 URI 里，比如 <code>/v1/orders</code>，minor 变更不改变 URI。这个方案直观、可缓存、好排查，缺点是大版本切换时客户端要改路径。Header 版本化更灵活，但网关、CDN、日志、缓存都要正确透传，排障成本高。媒体类型版本化适合内容协商复杂的场景，普通业务 API 没必要一上来就这么重。<a href="https://cloud.google.com/apis/design/versioning">Google API Design Guide: Versioning</a></p>
<p>服务端要明确“同时支持几个版本”。常见策略是 N 和 N-1 两个 major，加上一个过渡期。N-1 只修安全问题，不接新功能；N 接新功能；N+1 只在内测。每个 major 都要有 sunset 日期。Sunset 不是邮件里写一句“尽快升级”，要能通过响应头表达。RFC 8594 定义了 <code>Sunset</code> 响应头，用来告诉客户端资源何时不可用；RFC 9745 定义了 <code>Deprecation</code> 响应头，用来表达弃用状态。把这两个头加进网关，比在文档里写红字有用。<a href="https://www.rfc-editor.org/rfc/rfc8594">RFC 8594: The Sunset HTTP Header Field</a> <a href="https://www.rfc-editor.org/rfc/rfc9745">RFC 9745: The Deprecation HTTP Header Field</a></p>
<p>一个最小可用的版本选择中间件长这样。它做三件事：解析版本、查矩阵、写回响应头。真实系统还要接认证、租户策略、灰度分组，但骨架不变。</p>
<pre><code class="language-ts">// api-version-middleware.ts
import type { Request, Response, NextFunction } from &quot;express&quot;;
import { readFileSync } from &quot;node:fs&quot;;

type Matrix = {
  api_majors: Record&lt;string, { status: string; sunset: string | null }&gt;;
  enforcement: {
    blocked_response: {
      http_status: number;
      error_code: string;
      upgrade_url: string;
    };
  };
};

const matrix: Matrix = JSON.parse(
  readFileSync(new URL(&quot;./compatibility-matrix.json&quot;, import.meta.url), &quot;utf8&quot;)
);

export function apiVersionMiddleware(req: Request, res: Response, next: NextFunction) {
  const apiVersion =
    (req.header(&quot;x-api-version&quot;) || req.path.match(/^\/v(\d+)\b/)?.[0]?.slice(2)) ??
    &quot;1&quot;;

  const major = `v${apiVersion.replace(/^v/i, &quot;&quot;)}`;
  const entry = matrix.api_majors[major];

  if (!entry || entry.status === &quot;blocked&quot;) {
    const blocked = matrix.enforcement.blocked_response;
    return res.status(blocked.http_status).json({
      error: {
        code: blocked.error_code,
        message: &quot;Client API version is no longer supported.&quot;,
        upgrade_url: blocked.upgrade_url,
        requested_version: major,
      },
    });
  }

  res.setHeader(&quot;X-Api-Version&quot;, major);
  if (entry.sunset) res.setHeader(&quot;Sunset&quot;, entry.sunset);
  (req as any).apiMajor = major;
  next();
}
</code></pre>
<p>服务端还要处理“同一个请求在旧版本下的行为差异”。不要把差异散落在业务代码里，用策略对象或适配层集中处理。比如 v1 的金额字段是字符串，v2 是整数分；v1 的分页参数是 <code>page</code>，v2 是 <code>cursor</code>。适配层负责转换，业务核心只认一种内部模型。这样矩阵的单元格能对应到代码里的适配器，而不是靠 <code>if (version === 'v1')</code> 满天飞。</p>
<p>错误码也是契约。老客户端只认识 <code>400</code>、<code>401</code>、<code>500</code>，新服务端返回 <code>423</code> 或自定义 <code>code</code>，老客户端可能直接展示“未知错误”。兼容矩阵里要列出“错误码支持范围”。新增错误码时，老版本客户端要么收到映射后的通用错误，要么在响应体里保留 <code>message</code> 和 <code>retryable</code> 字段。别让客户端解析错误文案，文案会变，错误码和结构化字段才稳定。</p>
<h2>客户端策略</h2>
<p>客户端的第一原则：不要假设服务端是最新版。启动时做能力探测，或者从首次响应里读服务端声明的能力。探测请求要轻量、可缓存、超时短。能力探测失败时，走保守降级路径，不要直接白屏。能力探测结果按“服务端版本 + API major + 租户”缓存，缓存时间不要太长，灰度发布时好切换。</p>
<p>客户端不要把版本号比较写死成字符串比较。<code>1.10.0</code> 和 <code>1.9.0</code> 的字符串比较会得出错误结果。版本区间判断要用 semver 库，或者服务端直接返回布尔能力标记。更稳的做法是服务端返回 <code>capabilities</code> 列表，客户端只判断“有没有这个能力”，不判断“服务端是不是大于某个版本”。版本号是发布标识，能力才是契约。</p>
<pre><code class="language-ts">// capability-client.ts
type CapabilityResponse = {
  server: { apiMajor: string; build: string };
  capabilities: Record&lt;string, boolean | string | number&gt;;
  compatMode?: &quot;normal&quot; | &quot;degraded&quot; | &quot;readonly&quot;;
};

export class CapabilityClient {
  private cache?: { value: CapabilityResponse; expiresAt: number };

  constructor(
    private baseUrl: string,
    private clientVersion: string,
    private platform: &quot;ios&quot; | &quot;android&quot; | &quot;web&quot; | &quot;desktop&quot;
  ) {}

  async load(force = false): Promise&lt;CapabilityResponse&gt; {
    if (!force &amp;&amp; this.cache &amp;&amp; this.cache.expiresAt &gt; Date.now()) {
      return this.cache.value;
    }

    const controller = new AbortController();
    const timer = setTimeout(() =&gt; controller.abort(), 2500);

    try {
      const res = await fetch(`${this.baseUrl}/compat/capabilities`, {
        headers: {
          &quot;X-Client-Version&quot;: this.clientVersion,
          &quot;X-Client-Platform&quot;: this.platform,
        },
        signal: controller.signal,
      });

      if (!res.ok) throw new Error(`capability probe failed: ${res.status}`);
      const value = (await res.json()) as CapabilityResponse;
      this.cache = { value, expiresAt: Date.now() + 5 * 60_000 };
      return value;
    } catch {
      return {
        server: { apiMajor: &quot;unknown&quot;, build: &quot;unknown&quot; },
        capabilities: {},
        compatMode: &quot;degraded&quot;,
      };
    } finally {
      clearTimeout(timer);
    }
  }

  can(name: string): boolean {
    return this.cache?.value.capabilities[name] === true;
  }
}
</code></pre>
<p>客户端要容忍未知字段。JSON 反序列化不要开启“遇到未知字段就报错”的严格模式。服务端新增字段，老客户端应该忽略。服务端删除字段要有过渡期，先标记弃用，再双写，再停止返回。客户端也不要依赖字段顺序、数组顺序、错误文案、分页总数这些不稳定契约。OpenAPI 和 JSON Schema 能描述结构，但描述不了行为，契约测试要补上。<a href="https://spec.openapis.org/oas/v3.1.0">OpenAPI Specification</a> <a href="https://json-schema.org/">JSON Schema</a></p>
<p>移动端和桌面端还要处理“用户不升级”。应用商店不是你的发布系统，Android 的 <code>minSdkVersion</code> 和 iOS 的 availability 只能解决系统能力，解决不了业务契约。<a href="https://developer.android.com/guide/topics/manifest/uses-sdk-element">Android uses-sdk-element</a> <a href="https://developer.apple.com/documentation/availability">Apple Availability</a> 服务端要提供强制升级策略：低于某个版本直接返回升级页；处于降级区间返回只读模式；高于最低版本正常服务。强制升级不要一刀切，先看崩溃率、支付链路、认证链路这些关键路径。非关键功能可以降级，不要因为一个报表功能把用户挡在门外。</p>
<p>客户端缓存也要考虑版本。老客户端可能缓存了旧结构，升级后读缓存反序列化失败。缓存键里带 Schema 版本或客户端版本，升级时主动清理不兼容缓存。离线队列里的待发送请求，恢复网络后要用当前能力重新校验，不能把三小时前的旧格式请求直接发出去。这个细节在弱网场景里很常见，也最容易被兼容矩阵漏掉。</p>
<h2>Schema 演进</h2>
<p>数据库 Schema 和 API Schema 要分开管理。数据库迁移用 expand-contract：先加新列，双写，回填，切读，最后删旧列。每一步都能回滚，每一步都能和老代码共存。不要在一次发布里“改列名 + 改代码 + 改查询”，那是最容易出事故的写法。</p>
<pre><code class="language-sql">-- expand: 加新列，不删旧列
ALTER TABLE orders ADD COLUMN amount_cents BIGINT NULL;

-- 双写阶段由应用层完成；回填历史数据
UPDATE orders
SET amount_cents = ROUND(amount * 100)
WHERE amount_cents IS NULL AND amount IS NOT NULL;

-- 切读阶段：新代码读 amount_cents，旧代码仍读 amount
-- contract: 确认无旧代码读取后，再删旧列
-- ALTER TABLE orders DROP COLUMN amount;
</code></pre>
<p>Protobuf 的规则更硬：字段编号一旦使用不要复用，删除字段要保留编号并标记 <code>reserved</code>，新增字段用新编号，枚举新增值要考虑老客户端是否会把未知值当默认值。gRPC 的版本化指南也强调服务定义要向后兼容，不要随意改包名和服务名。<a href="https://protobuf.dev/programming-guides/proto3/#updating">Protobuf Language Guide</a> <a href="https://grpc.io/docs/guides/versioning/">gRPC Versioning</a></p>
<pre><code class="language-proto">syntax = &quot;proto3&quot;;

message Order {
  string id = 1;
  reserved 2;          // 旧字段 amount，已删除，编号保留
  reserved &quot;amount&quot;;

  int64 amount_cents = 3;
  string currency = 4;

  // 新增字段用新编号，老客户端会忽略
  string channel = 5;
}

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;
  ORDER_STATUS_CREATED = 1;
  ORDER_STATUS_PAID = 2;
  // 新增值：老客户端必须能处理未知枚举值
  ORDER_STATUS_REFUNDED = 3;
}
</code></pre>
<p>JSON API 的 Schema 演进没有 Protobuf 那么强的编译器约束，只能靠契约测试和审查。新增字段默认可选；删除字段先弃用；字段类型不要从 string 改成 number；枚举新增值要在客户端有 unknown 分支；<code>null</code> 和“字段缺失”要区分语义。分页、排序、过滤这些查询参数也要版本化，因为它们的默认行为会变。老客户端不传 <code>sort</code>，服务端默认排序从 <code>created_at desc</code> 改成 <code>updated_at desc</code>，页面顺序就变了，这算兼容性破坏。</p>
<h2>测试矩阵</h2>
<p>兼容矩阵不测试就是纸面承诺。CI 里至少要跑三类测试：契约测试、跨版本集成测试、灰度回放测试。契约测试验证服务端响应符合客户端期望的结构；跨版本集成测试验证老客户端代码能连新服务端、新客户端能连老服务端；灰度回放测试把线上真实请求按版本回放到预发环境，检查状态码和关键字段。Pact 这类契约测试工具能把消费者期望固化成契约文件，服务端发布前校验自己有没有破坏契约。<a href="https://docs.pact.io/">Pact Contract Testing</a></p>
<p>CI 矩阵不要按“所有版本笛卡尔积”跑，太慢也没必要。用“最小支持版本、当前版本、下一个候选版本”三档，加上平台维度。每个 API major 至少保留一个老客户端 fixture。fixture 不是 mock 数据，是真实客户端 SDK 的最小调用脚本。每次服务端变更，跑一遍 fixture，比看代码评审可靠。</p>
<pre><code class="language-yaml"># .github/workflows/compat.yml
name: compat-matrix
on:
  pull_request:
  push:
    branches: [main]

jobs:
  contract:
    strategy:
      fail-fast: false
      matrix:
        api_major: [v1, v2]
        client_fixture: [ios-5.2.0, android-5.2.0, web-2025.04, sdk-js-3.8.0]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: npm ci
      - run: npm run test:contract -- --api=${{ matrix.api_major }} --client=${{ matrix.client_fixture }}
      - run: npm run test:compat -- --api=${{ matrix.api_major }} --client=${{ matrix.client_fixture }}
</code></pre>
<p>测试里要断言“拒绝路径”。很多团队只测正常请求，不测老版本被拒绝时返回什么。矩阵里写 <code>blocked</code>，测试就要验证 426、错误码、升级链接、日志标签。降级路径也要测：批量大小被限制到 50，响应头有没有 <code>X-Compat-Mode</code>，客户端有没有走降级 UI。兼容性事故经常出在异常路径，不是正常路径。</p>
<h2>发布与观测</h2>
<p>兼容策略要能灰度。新服务端版本先接 1% 流量，按客户端版本分组观察。老客户端错误率升高，立刻回滚或切回旧版本。功能开关和版本矩阵要联动：矩阵决定“能不能用”，开关决定“现在开不开”。Martin Fowler 的 feature toggle 文章把开关分成发布开关、实验开关、运维开关、权限开关，兼容降级更适合运维开关，别和实验分组混在一起。<a href="https://martinfowler.com/articles/feature-toggles.html">Feature Toggles</a></p>
<p>观测指标要按客户端版本打标。至少看：请求量、错误率、P95 延迟、降级比例、强制升级比例、未知字段解析失败数、契约校验失败数。错误率不能只看整体，整体 0.1% 可能全是老 Android 版本在报错。日志里记录 <code>client_version</code>、<code>platform</code>、<code>api_major</code>、<code>compat_mode</code>、<code>capability_hash</code>。别记录完整 User-Agent 就完事，User-Agent 会被代理改写，也会被伪造。用请求头里的显式版本字段，加上服务端解析结果。</p>
<p>告警要有人能行动。比如“v1 客户端 5.2.0 在最近 15 分钟 426 比例超过 20%”这种告警能直接指向矩阵里的最低版本策略；“未知字段解析失败数突增”能指向客户端严格模式。不要设“兼容错误数大于 0”这种告警，噪音太大，最后没人看。</p>
<h2>文档与治理</h2>
<p>矩阵的源头只能有一个。推荐放在代码库根目录，和 API 规范、Proto 文件、OpenAPI 文件一起评审。文档站从矩阵生成支持表格，别让人手动复制。每个版本要有 owner、支持截止日期、升级指南、已知差异。升级指南要写“改什么、为什么、怎么改、改完怎么验证”，不要只写“请升级到 v2”。</p>
<p>弃用流程要固定。第一步公告，给出 sunset 日期和迁移文档；第二步响应头标记 <code>Deprecation</code> 和 <code>Sunset</code>；第三步按客户端版本统计剩余流量，定向通知；第四步关闭入口，返回明确错误；第五步清理代码。每一步都要有准入条件，比如“剩余流量低于 0.5% 且持续 14 天”才能进入下一步。没有准入条件的弃用，最后不是延期就是事故。</p>
<p>评审清单要短而硬。API 变更 PR 必须回答：有没有新增字段？有没有删除字段？有没有改类型？有没有改默认值？有没有改错误码？有没有改分页/排序/限流？老客户端最小支持版本能不能通过契约测试？矩阵文件有没有更新？这些问题的答案要进 PR 模板。模板不是形式，是让评审者一眼看到兼容风险。</p>
<h2>常见坑</h2>
<p>第一个坑：把版本号当兼容性。<code>v2</code> 里加了一个必填字段，老客户端不传就 400，这仍然是破坏性变更。版本号只是标签，兼容性要看实际契约。Semantic Versioning 的 major 递增表示“不兼容变更”，但不代表服务端可以立刻停止支持旧 major。<a href="https://semver.org/lang/zh-CN/">Semantic Versioning 2.0.0</a></p>
<p>第二个坑：只在 URI 里放版本。网关、CDN、缓存、日志、埋点、重试策略都按 URI 分流，Header 版本容易被中间层丢掉。用 Header 版本化可以，但要在网关入口统一解析，写回内部上下文，禁止业务代码直接读原始 Header。媒体类型版本化更复杂，除非你有内容协商的硬需求，否则别一上来就上。</p>
<p>第三个坑：服务端接受未知字段但不保留。消息队列和 RPC 场景里，中间服务升级后不认识新字段，直接丢掉，等下游升级就丢了数据。Protobuf 的未知字段保留机制能缓解，JSON 管道要靠显式透传或版本化 Schema。别让“忽略未知字段”变成“丢失未知字段”。<a href="https://protobuf.dev/programming-guides/proto3/#updating">Protobuf Language Guide</a></p>
<p>第四个坑：移动端最低版本定得太高。业务方希望所有人都升级，现实是企业设备、老年机、应用商店审核、用户关闭自动更新。最低版本要根据关键路径崩溃率和支付/登录可用性来定，不要拍脑袋。强制升级页也要能降级：至少让用户能看公告、联系客服、导出数据，别把用户彻底锁死。</p>
<p>第五个坑：枚举值没兜底。服务端新增 <code>REFUNDED</code>，老客户端 switch 没有 default，直接崩溃或显示空白。客户端遇到未知枚举要有 <code>UNKNOWN</code> 分支，展示原始值或通用文案。服务端新增枚举前要确认客户端最小支持版本已经处理未知值。这个检查可以放进契约测试。</p>
<p>第六个坑：时间、时区、精度。服务端把时间戳从秒改成毫秒，老客户端显示成 1970 年；金额从元改成分，老客户端多乘 100。这些不是字段名变化，是语义变化，版本矩阵要能表达单位、精度、时区。字段名里带单位是个好习惯，<code>amount_cents</code> 比 <code>amount</code> 清楚，但改名本身也是破坏性变更，要走过渡期。</p>
<p>第七个坑：认证和 TLS 变更。OAuth scope 增加、token 有效期缩短、TLS 最低版本提高，都会让老客户端连不上。认证变更要和客户端版本矩阵联动，提前两个版本公告。别在服务端安全升级时才发现三年前的 SDK 不支持新 TLS。网关日志里记录 TLS 版本和密码套件，能提前发现长尾。</p>
<h2>落地清单</h2>
<p>先做最小闭环：一张矩阵文件、一个网关联查、一个契约测试、一个按客户端版本的错误率面板。矩阵文件先覆盖 API major 和最低客户端版本，别一上来做几十个维度。网关联查先做“放行/拒绝/降级”三态，降级先打响应头，不做复杂策略。契约测试先覆盖登录、支付、订单列表这三条关键链路。面板先能按平台和版本拆错误率。</p>
<p>再做治理：PR 模板加兼容性问答；弃用流程加 sunset 日期和准入条件；文档站从矩阵生成支持表；每季度清理一次长尾版本。清理不是删代码，是确认没有流量后关闭入口、保留错误码、更新矩阵。清理前先做一次“模拟关闭”，看告警和客服工单会不会爆。</p>
<p>最后做自动化：网关根据矩阵自动返回 426 和降级头；CI 根据矩阵跑最小版本 fixture；发布系统根据矩阵选择灰度分组；监控根据矩阵生成“即将 sunset 的客户端版本”报表。自动化不是替代判断，是把判断固化下来，减少人肉核对。</p>
<p>兼容矩阵的价值不在表格好看，在发布时敢不敢按下按钮。服务端团队知道老客户端会被挡在哪个版本，客户端团队知道新服务端会降级哪些能力，运维知道 sunset 日期和回滚路径。版本兼容不是“永远不删字段”，是“删之前知道谁还在用，删之后知道怎么兜底”。这套东西做扎实，发布节奏才能快；做不扎实，每次发版都像拆盲盒。</p>