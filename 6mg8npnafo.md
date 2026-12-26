<h1>缓存命中率监控：业务缓存的效果评估怎么做</h1>
<p>缓存命中率这个指标，很多团队从上线第一天就盯着。看板上一根绿线，99.2%，大家安心。某天掉到96%，群里开始查 Redis。再往后，命中率回到99%，事故原因没查清，缓存里的脏数据还在。缓存命中率监控如果只做到这一步，价值很有限。它更像体检单上的一个数字，能提示问题，不能替代诊断。业务缓存的效果评估，要回答的是另一件事：这层缓存到底替业务省了多少回源、多少延迟、多少数据库压力，又带来了多少一致性风险和成本。</p>
<h2>命中率的口径先统一</h2>
<p>命中率最朴素的口径是命中次数除以命中次数加未命中次数。应用层埋点、Redis 实例统计、Nginx 缓存状态、CDN 日志，都能算出类似数字。问题在于分母。一次业务请求可能查十个 key，八个命中，两个未命中；也可能一个 key 命中，另一个 key 因为重试又查一次。按 key 算和按请求算，结果会差很多。看板不写清口径，团队讨论就会变成各说各话。Redis 官方 INFO 文档把 keyspace_hits、keyspace_misses 放在 stats 里，累计值可以直接读，这个口径适合看底层实例的总体访问情况，不适合直接代表某个业务接口的缓存效果。（<a href="https://redis.io/docs/latest/commands/info/">Redis INFO 文档</a>）</p>
<p>我习惯把命中率拆成三类。请求命中率：一个业务请求里所有缓存访问都命中，才算命中请求。key 命中率：命中 key 数除以总 key 访问数。字节命中率：命中数据字节数除以总访问字节数。商品详情页这种大对象场景，key 命中率高不代表带宽省得多；用户会话这种小对象场景，字节命中率又没那么关键。三类指标都保留，报表会复杂一点，排障时省很多口水。埋点里还要记录 miss 原因：key 不存在、value 过期、主动失效、反序列化失败、缓存连接失败。不同原因对应不同处理方式，混在一个 miss 里，后面只能猜。</p>
<p>另一个容易忽略的点是时间窗口。缓存有冷启动，有 TTL 集中过期，有批量任务在凌晨刷新。用一个5分钟窗口看命中率，抖动会很大；用一个天级窗口看，又可能把短时故障平均掉。我的做法是保留短窗口做告警，保留小时级和天级窗口做趋势，再用业务高峰窗口做效果评估。命中率不是越平稳越好，关键是波动能不能解释。解释不了，指标再漂亮也没用。</p>
<h2>高命中率不等于有效果</h2>
<p>高命中率经常骗人。一个缓存里放了大量低频数据，命中率可能很好看，回源压力却没降多少。原因很简单，热点请求本来就集中，缓存没命中时，回源成本最高的那部分请求占比不大。反过来，某个慢查询接口命中率只有60%，但每次未命中都要扫一张大表，数据库 CPU 立刻上来，这层缓存的价值可能比99%命中率的配置缓存大得多。评估缓存效果，得把命中率和回源成本放在一起看。Google SRE 书里讨论缓存时，重点也不在单一命中率，而在缓存一致性、失效策略、容量和回源压力这些相互牵制的问题。（<a href="https://sre.google/sre-book/caching/">Google SRE 缓存章节</a>）</p>
<p>我见过一个典型案例。订单查询接口加了一层本地缓存，命中率98%。业务方很满意。数据库侧一看，慢查询没降，连接数也没降。排查发现，缓存命中的都是按订单号查询的热点请求，真正压数据库的是按用户维度拉订单列表的请求，这部分 key 设计有问题，几乎全部 miss。命中率把问题盖住了。后来把指标按接口、查询维度、租户拆开，才看到列表查询的 miss 占比高得离谱。缓存效果评估不能只看总命中率，要看“谁在 miss，miss 之后打到了哪里，代价是什么”。</p>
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
<br><a href="https://3es.9oyxpb.cn/" target="_blank">https://3es.9oyxpb.cn/</a><br>
<p>还有一类高命中率来自“缓存了不该缓存的东西”。权限判断、库存余量、风控名单，这些数据缓存命中率越高，脏数据风险越大。它们需要短 TTL、主动失效、版本号或者事件驱动刷新。看板上如果只有命中率，没有失效延迟、版本分布、脏读告警，这层缓存就是黑盒。业务缓存的效果评估要同时看收益和风险，收益是回源减少和延迟下降，风险是一致性窗口和故障扩散。两个方向都要有指标，不能只报喜。</p>
<h2>评估框架：命中率只是入口</h2>
<p>我通常把业务缓存效果评估分成四层。访问层看命中率、miss 原因、key 分布、热点 key。回源层看回源 QPS、回源成功率、回源延迟、批量回源次数。数据层看数据库 QPS、慢查询、连接数、CPU、锁等待。体验层看接口 P95/P99、错误率、超时率、业务转化。四层指标能串起来，命中率才有解释力。Prometheus 的直方图实践文档强调延迟分布和分位数聚合的坑，缓存延迟不能只看平均值，命中路径和未命中路径要分开画直方图，否则平均值会把长尾吃掉。（<a href="https://prometheus.io/docs/practices/histograms/">Prometheus 直方图实践</a>）</p>
<p>这套框架里，回源层最容易被低估。缓存命中率下降10%，如果回源 QPS 只涨2%，数据库扛得住，业务无感，这不算事故。命中率下降10%，回源 QPS 涨80%，数据库连接池打满，这就是故障前兆。回源指标要能区分“正常回源”和“缓存故障导致的回源”。缓存连接失败、超时、序列化异常，都应该有独立计数。否则 Redis 抖动时，应用层看到的是 miss 升高，数据库看到的是 QPS 升高，两个团队各查各的，排障时间拉长。</p>
<p>体验层指标要选业务真正关心的。商品详情缓存评估，看首屏耗时和详情页转化；会话缓存评估，看登录态校验延迟和鉴权错误率；配置缓存评估，看配置生效延迟和错误配置回滚时间。不要拿一个通用命中率套所有业务。不同业务的缓存目标不一样：有的省数据库，有的省网络，有的保可用性，有的降低跨机房调用。目标不同，评估指标权重不同。看板可以统一，评估结论不能统一。</p>
<h2>采集：应用层和服务端都要有</h2>
<p>缓存监控采集分两层。应用层在自己的缓存客户端里埋点，能拿到业务语义：哪个接口、哪个 key 模式、哪个租户、这次 miss 是空值还是过期。服务端采集 Redis、Memcached、CDN、Nginx 的统计，能拿到实例级真实情况：连接数、内存、淘汰、命中、慢查询。两层数据要能对上。应用层说 miss 1000 次，Redis 说 keyspace_misses 900 次，差出来的100次可能是连接失败或者本地缓存短路。对不上就要查，别急着下结论。OpenTelemetry 的 Metrics 文档把指标、属性和聚合讲得比较清楚，标签设计要控制基数，不要把完整 key 当标签，不然监控系统先被自己的埋点打垮。（<a href="https://opentelemetry.io/docs/concepts/signals/metrics/">OpenTelemetry Metrics 文档</a>）</p>
<p>标签怎么设计，我的经验是“业务维度粗，排障维度细”。接口名、缓存名、租户类型、key 模式、miss 原因，这些可以做标签。完整 key、用户 ID、订单 ID 不要做标签，放到日志或者 trace 里。key 模式可以用通配符或者前缀归类，比如 <code>order:detail:{id}</code>、<code>user:profile:{id}</code>。前缀太多也会爆炸，前期先按业务线分，后面再细化。命中率看板按缓存名和接口拆，排障时再下钻到 key 模式。这样既能看到总体效果，又不会让 Prometheus 基数失控。</p>
<p>采样也要想清楚。全量埋点成本高，采样埋点又可能漏掉低频重要接口。我的做法是命中/未命中计数全量，延迟直方图按比例采样，日志按错误和慢请求全量。命中率这种比率指标对采样敏感，分子分母要同源采样，不能命中全量、未命中采样，否则比率会偏。批量接口要特殊处理：一次批量查100个 key，命中80个，key 命中率是80%，请求命中率是0%。两个指标都要报，不然业务方会误判。Memcached 协议文档里的 get_hits、get_misses 也是按 key 统计的口径，和业务请求命中率不是一回事，使用时要注明。（<a href="https://github.com/memcached/memcached/blob/master/doc/protocol.txt">Memcached 协议文档</a>）</p>
<h2>代码示例：应用层埋点</h2>
<p>下面这个 Python 装饰器示例，把命中、未命中、命中路径延迟、未命中路径延迟分开记。生产环境还要加异常处理、空值缓存、singleflight，这里只保留核心埋点。</p>
<pre><code class="language-python">import time
from functools import wraps
from prometheus_client import Counter, Histogram

CACHE_HIT = Counter(
    &quot;app_cache_hit_total&quot;,
    &quot;Application cache hit count&quot;,
    [&quot;cache_name&quot;, &quot;key_pattern&quot;],
)
CACHE_MISS = Counter(
    &quot;app_cache_miss_total&quot;,
    &quot;Application cache miss count&quot;,
    [&quot;cache_name&quot;, &quot;key_pattern&quot;, &quot;reason&quot;],
)
CACHE_LATENCY = Histogram(
    &quot;app_cache_access_seconds&quot;,
    &quot;Cache access latency&quot;,
    [&quot;cache_name&quot;, &quot;result&quot;],
    buckets=(0.001, 0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0),
)

def cached(cache_name, key_pattern, cache, ttl):
    def decorator(fn):
        @wraps(fn)
        def wrapper(key, *args, kwargs):
            cache_key = f&quot;{cache_name}:{key}&quot;
            start = time.perf_counter()
            value = cache.get(cache_key)

            if value is not None:
                CACHE_HIT.labels(cache_name, key_pattern).inc()
                CACHE_LATENCY.labels(cache_name, &quot;hit&quot;).observe(
                    time.perf_counter() - start
                )
                return value

            CACHE_MISS.labels(cache_name, key_pattern, &quot;not_found&quot;).inc()
            value = fn(key, *args, kwargs)

            if value is not None:
                cache.set(cache_key, value, ttl)

            CACHE_LATENCY.labels(cache_name, &quot;miss&quot;).observe(
                time.perf_counter() - start
            )
            return value

        return wrapper
    return decorator
</code></pre>
<p>Go 的 Redis 封装也类似，重点是把 <code>redis.Nil</code> 和其他错误分开。<code>redis.Nil</code> 是正常未命中，连接超时是缓存故障，两者都算 miss 会误导排障。</p>
<pre><code class="language-go">package cache

import (
    &quot;context&quot;
    &quot;time&quot;

    &quot;github.com/prometheus/client_golang/prometheus&quot;
    &quot;github.com/redis/go-redis/v9&quot;
)

var (
    cacheHits = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: &quot;app_redis_cache_hit_total&quot;,
            Help: &quot;Redis cache hit count&quot;,
        },
        []string{&quot;cache_name&quot;, &quot;key_pattern&quot;},
    )
    cacheMisses = prometheus.NewCounterVec(
        prometheus.CounterOpts{
            Name: &quot;app_redis_cache_miss_total&quot;,
            Help: &quot;Redis cache miss count&quot;,
        },
        []string{&quot;cache_name&quot;, &quot;key_pattern&quot;, &quot;reason&quot;},
    )
)

func GetJSON(ctx context.Context, rdb *redis.Client, cacheName, keyPattern, key string) ([]byte, error) {
    start := time.Now()
    val, err := rdb.Get(ctx, key).Bytes()

    if err == redis.Nil {
        cacheMisses.WithLabelValues(cacheName, keyPattern, &quot;not_found&quot;).Inc()
        return nil, redis.Nil
    }
    if err != nil {
        cacheMisses.WithLabelValues(cacheName, keyPattern, &quot;redis_error&quot;).Inc()
        return nil, err
    }

    cacheHits.WithLabelValues(cacheName, keyPattern).Inc()
    _ = start
    return val, nil
}
</code></pre>
<h2>服务端统计怎么读</h2>
<p>Redis 的 <code>INFO stats</code> 适合做实例级体检。<code>keyspace_hits</code> 和 <code>keyspace_misses</code> 是累计值，监控系统要算速率，不能直接拿累计值画曲线。<code>evicted_keys</code> 升高说明内存紧张，命中率下降可能不是 key 设计问题，是容量不够。<code>expired_keys</code> 突增可能是 TTL 集中过期。<code>rejected_connections</code> 和 <code>blocked_clients</code> 也要看，连接打满时应用层 miss 会飙升，但根因不在缓存键。下面这段解析代码只做演示，生产环境用现成 exporter 更稳。</p>
<pre><code class="language-python">def parse_redis_info(text: str) -&gt; dict:
    result = {}
    for line in text.splitlines():
        line = line.strip()
        if not line or line.startswith(&quot;#&quot;) or &quot;:&quot; not in line:
            continue
        key, value = line.split(&quot;:&quot;, 1)
        result[key] = value
    return result

info = parse_redis_info(redis_client.info(&quot;stats&quot;))
hits = int(info.get(&quot;keyspace_hits&quot;, 0))
misses = int(info.get(&quot;keyspace_misses&quot;, 0))
hit_ratio = hits / (hits + misses) if hits + misses else 0
</code></pre>
<p>AWS ElastiCache 的 CloudWatch 指标里也有 CacheHits、CacheMisses、Evictions、CurrConnections、BytesUsedForCache 这些项，云上团队可以直接接。注意云监控的统计周期和业务埋点周期可能不同，做对账时先对齐时间窗口。ElastiCache 文档把这些指标的口径和采集方式列得比较清楚，实例级命中率和应用层命中率不要混着用。（<a href="https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/CacheMetrics.html">AWS ElastiCache 指标文档</a>）</p>
<h2>PromQL 和告警</h2>
<p>命中率看板至少要有总量、分缓存名、分接口、分 key 模式四层。总量看趋势，分缓存名看哪层出问题，分接口看业务影响，分 key 模式看 key 设计。PromQL 里分母不要漏掉错误计数。下面这个查询算的是应用层 key 命中率，按缓存名聚合。</p>
<pre><code class="language-promql">sum by (cache_name) (rate(app_cache_hit_total[5m]))
/
sum by (cache_name) (
  rate(app_cache_hit_total[5m])
  + rate(app_cache_miss_total[5m])
)
</code></pre>
<p>告警不要直接配“命中率低于90%”。低流量接口命中率抖动很大，凌晨批量任务也会让比率掉下去。需要加请求量门槛，再用多窗口。比如5分钟低于阈值，同时1小时趋势也低于阈值，才发告警。冷启动期间可以静默，或者用动态基线。Prometheus 告警实践文档里提到告警要可执行、要控制噪音，命中率告警尤其要这样，不然值班同学很快会把它静音。（<a href="https://prometheus.io/docs/practices/alerting/">Prometheus 告警实践</a>）</p>
<pre><code class="language-yaml">groups:
  - name: cache-hit-ratio
    rules:
      - alert: CacheHitRatioLow
        expr: |
          (
            sum by (cache_name) (rate(app_cache_hit_total[5m]))
            /
            sum by (cache_name) (
              rate(app_cache_hit_total[5m])
              + rate(app_cache_miss_total[5m])
            )
          ) &lt; 0.7
          and
          sum by (cache_name) (
            rate(app_cache_hit_total[5m])
            + rate(app_cache_miss_total[5m])
          ) &gt; 20
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: &quot;缓存命中率偏低 {{ $labels.cache_name }}&quot;
          description: &quot;过去15分钟命中率低于70%，且请求量超过阈值，请检查回源压力和缓存错误。&quot;
</code></pre>
<p>告警内容要写清下一步动作。只写“命中率低”没用。应该提示先看 miss 原因、回源 QPS、Redis 错误、淘汰数、最近发布。告警分级也要有：命中率下降但业务无感，发工单；命中率下降且回源延迟升高，发值班；命中率下降且数据库连接数逼近上限，直接电话。这个分级比统一阈值更接近真实运维。</p>
<h2>穿透、击穿、雪崩要分别监控</h2>
<p>缓存穿透是查不存在的数据，缓存里没有，数据库也没有，请求每次都打库。空值缓存能挡一部分，短 TTL 加布隆过滤器也能挡。监控上要看“空值缓存命中率”和“不存在 key 的回源 QPS”。空值缓存命中率低，说明攻击或者爬虫在扫不存在的 ID。击穿是热点 key 过期，瞬间大量请求回源。监控上看热点 key 的过期时间分布、回源并发、singleflight 合并次数。雪崩是大量 key 同时过期或者缓存集群故障，监控上看 TTL 集中度、回源 QPS 突增、数据库连接数。三类问题都表现为 miss 升高，处理手段完全不同。</p>
<p>Nginx 的 <code>$upstream_cache_status</code> 能把缓存状态拆成 MISS、BYPASS、EXPIRED、STALE、UPDATING 等，比一个布尔命中细很多。业务层也可以借鉴这种思路，把 miss 原因拆成 not_found、expired、invalidated、bypass、error。Nginx proxy_cache 文档里这些状态的定义可以直接参考，日志里带上状态，排障时比猜快。（<a href="https://nginx.org/en/docs/http/ngx_http_proxy_module.html#proxy_cache">Nginx proxy_cache 文档</a>）</p>
<p>热点 key 还要单独看。命中率高不代表没有热点，某个 key 每秒十万次访问，命中率100%，Redis 单分片 CPU 照样打满。监控要能发现“高命中、高 QPS”的 key 模式。大 key 也一样，命中率高但网络往返大，序列化慢，应用层 P99 会被拖累。命中率看板旁边放一个热点 key 和大 key 面板，排障会顺很多。</p>
<h2>分层缓存：L1 和 L2 要分开算</h2>
<p>本地缓存加分布式缓存很常见。L1 命中率高，L2 命中率低，整体效果可能很好；L1 命中率低，L2 命中率高，说明本地缓存容量或者 TTL 有问题。两层混在一起算一个命中率，看不出问题在哪。Caffeine 的统计文档里有 hitCount、missCount、evictionCount、loadTime 这些指标，<code>recordStats()</code> 打开后可以直接读。本地缓存还要关注淘汰策略和刷新开销，命中率高但每次 miss 都同步加载很久，同样会拖慢接口。（<a href="https://github.com/ben-manes/caffeine/wiki/Statistics">Caffeine 统计文档</a>）</p>
<pre><code class="language-java">Cache&lt;String, String&gt; cache = Caffeine.newBuilder()
    .maximumSize(100_000)
    .expireAfterWrite(Duration.ofMinutes(5))
    .recordStats()
    .build();

CacheStats stats = cache.stats();
double hitRate = stats.hitRate();
long hitCount = stats.hitCount();
long missCount = stats.missCount();
long evictionCount = stats.evictionCount();
double loadPenalty = stats.averageLoadPenalty();
</code></pre>
<p>分层缓存的评估要看“每一层省了什么”。L1 省网络往返，L2 省数据库回源，CDN 省回源带宽。每层目标不同，命中率阈值也不同。L1 命中率低一点但延迟低，可能仍然值得；L2 命中率低一点导致数据库压力上来，就要扩容或者调 TTL。分层缓存还要看一致性：L1 更新后 L2 和数据库什么时候同步，失效消息有没有丢，版本号有没有传递。命中率不回答这些问题，但缓存效果评估必须回答。</p>
<h2>容量和成本：命中率的边际收益</h2>
<p>缓存容量和命中率不是线性关系。加到某个点，命中率提升很明显；再往上加，淘汰少了，命中率只涨一点点，内存成本却翻倍。评估容量时要看边际收益：多给10GB内存，回源 QPS 降多少，数据库 CPU 降多少，P99 降多少。如果回源压力已经不高，再扩容就是浪费。AWS ElastiCache 的 Evictions、BytesUsedForCache、CurrConnections 这些指标可以配合命中率一起看，淘汰率高、内存使用率高、命中率低，才说明容量真的紧张。（<a href="https://docs.aws.amazon.com/AmazonElastiCache/latest/red-ug/CacheMetrics.html">AWS ElastiCache 指标文档</a>）</p>
<p>对象大小也要算。缓存10万个1KB的对象和10万个100KB的对象，内存差100倍，命中率可能差不多。大对象缓存要评估序列化成本、网络带宽、GC 压力。小对象缓存要评估 key 数量、元数据开销、连接数。缓存成本不只是内存账单，还包括应用 CPU、网络、运维复杂度和一致性风险。业务缓存效果评估如果只报“命中率提升5%”，不报成本变化，决策会偏。</p>
<h2>业务效果：用实验说话</h2>
<p>命中率是技术指标，业务缓存最终要落到业务效果。比较稳的做法是做灰度或者 A/B：一小部分流量走缓存，一部分不走，或者新旧缓存策略各跑一部分，观察回源 QPS、接口延迟、错误率、业务转化。实验周期要覆盖高峰和低峰，样本量要够，不能拿凌晨两小时的数据下结论。Google SRE 书里强调用可观测性和 SLO 来评估系统行为，缓存实验也一样，先定义成功标准，再看指标。（<a href="https://sre.google/sre-book/caching/">Google SRE 缓存章节</a>）</p>
<p>缓存实验有风险。直接关缓存可能把数据库打挂。更安全的做法是切一小部分流量到“短 TTL 缓存”或者“旁路缓存”，观察回源压力。也可以在生产回放流量到预发环境，回放时保留真实 key 分布和 TTL。压测要模拟缓存冷启动、热点 key、批量过期、Redis 超时。只压命中路径，压不出问题。缓存效果评估要包含故障场景：Redis 不可用时应用能不能降级，回源限流有没有，数据库连接池会不会瞬间打满。这些指标平时不显眼，出事时决定生死。</p>
<h2>一致性：命中率之外的另一条线</h2>
<p>缓存命中率再高，数据是旧的，业务效果就是负的。评估一致性要看失效延迟、版本分布、脏读次数、回滚次数。写数据库后删缓存，删失败怎么办；延迟双删的时间窗口；版本号能不能防止旧值回填；缓存更新事件有没有堆积。监控上可以做“缓存值与数据库版本号不一致”的抽样校验，低比例采样，发现脏数据告警。命中率看板旁边放一致性面板，团队讨论缓存时就不会只盯收益。</p>
<p>有些业务可以接受短暂旧数据，有些完全不能。商品标题缓存5分钟没问题，库存余量缓存5秒都可能超卖。评估时要给每个缓存名标注一致性等级和允许的陈旧窗口。命中率阈值也按等级区分：允许陈旧的缓存可以追求高命中率，强一致的缓存宁可多回源。这个决策要写进文档，不能靠开发口口相传。看板上直接显示“允许陈旧时间”和“当前平均陈旧时间”，比单独一个命中率有用。</p>
<h2>看板和复盘</h2>
<p>缓存看板我一般分四块。第一块总览：总命中率、回源 QPS、回源延迟、错误率、Redis 连接数、内存使用率。第二块分业务：接口命中率、key 模式命中率、miss 原因分布、热点 key。第三块分层：L1/L2 命中率、淘汰数、TTL 分布、加载耗时。第四块风险：一致性校验、失效延迟、降级开关状态、最近发布。四块放在一屏，值班同学先看总览，再下钻。不要做十几个页面，没人看。</p>
<p>复盘要固定问题模板：命中率变化多少，回源变化多少，数据库变化多少，业务影响多少，根因是什么，修复动作是什么，指标补了什么。每次缓存事故后补一个监控项，比开大会有用。常见反模式包括：只看总命中率；标签基数爆炸；TTL 统一设置；热点 key 不治理；大 key 不拆；缓存当数据库；没有回源限流；没有降级开关；告警阈值拍脑袋；实验不做对照。这些坑不一定都犯，犯一个就够排半天。</p>
<h2>落地顺序</h2>
<p>落地时先选一个业务价值高、回源压力大的缓存做样板。定义清楚业务目标：省数据库、降延迟、抗热点还是保可用。统一命中率口径，补应用层埋点，接服务端指标，做一张最小看板。跑两周基线，找到高峰和低峰的正常范围，再配告警。然后做一次容量评估和一次故障演练，确认回源限流和降级开关有效。最后推广到其他缓存。不要一上来铺全公司指标，埋点成本高，数据质量差，最后没人用。</p>
<p>缓存命中率监控的终点不是一张漂亮报表。它是业务缓存效果评估的入口。命中率告诉你缓存有没有被用上，回源指标告诉你省了多少，数据库指标告诉你压力去了哪里，体验指标告诉你用户有没有受益，一致性指标告诉你风险有多大，成本指标告诉你这笔账划不划算。把这些放在一起看，才能判断这层缓存该扩、该缩、该改 key、该调 TTL，还是该下线。命中率可以追求，但别追求100%。有些 miss 是必要的，有些命中是危险的。业务效果评估要做的，是把“命中”翻译成“值得”。</p>