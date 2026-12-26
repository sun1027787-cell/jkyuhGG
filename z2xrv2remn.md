<h1>数据库变更评审：DDL风险与回滚方案</h1>
<p>数据库变更评审最容易变成一场“看一眼 SQL”的会。开发拿着一条 <code>ALTER TABLE</code> 进来，DBA 问有没有锁表，开发说用了 online DDL，会议结束。线上真出事时，问题往往不在语法，而在几个被忽略的角落：长事务占着元数据锁，主库加列很快，从库回放很慢，应用旧版本还在写旧字段，回滚脚本没演练，备份恢复时间没人算过。DDL 评审不是 SQL 语法评审，它更像一次小型的发布评审，把锁、复制、容量、兼容、回滚、窗口和责任人放在同一张桌子上看。</p>
<h2>DDL 评审到底评什么</h2>
<p>一条 DDL 至少有两条生命线。一条是数据库内部的生命线：元数据怎么改，表要不要重建，索引怎么建，undo 和 redo 写多少，binlog 产生多少，从库怎么回放。另一条是应用的生命线：旧代码能不能跑，新代码什么时候上，读写路径是否双写，缓存是否要清，消息队列里的旧数据会不会回来。只评第一条，变更可能“数据库成功，业务失败”；只评第二条，应用兼容了，数据库可能被锁死。</p>
<p>MySQL 的 Online DDL 经常被误读成“无锁 DDL”。官方文档把 <code>ALGORITHM</code>、<code>LOCK</code>、并发 DML、复制影响和临时空间都列得很清楚，评审时不能只看一句“支持 online”。<a href="https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html">MySQL 8.0 Reference Manual: Online DDL Operations</a></p>
<p>PostgreSQL 的 DDL 有事务性优势，很多 <code>ALTER TABLE</code> 可以放在事务里回滚，但锁级别并不温柔。<code>ALTER TABLE</code> 很多形态需要 <code>ACCESS EXCLUSIVE</code> 锁，锁排队会阻塞后面的查询和写入。事务性 DDL 解决的是“语句失败后元数据是否一致”，不解决“执行期间业务是否被堵”。<a href="https://www.postgresql.org/docs/current/sql-altertable.html">PostgreSQL Documentation: ALTER TABLE</a></p>
<p>回滚方案也不是把 <code>ADD COLUMN</code> 改成 <code>DROP COLUMN</code> 就结束了。加列可以删列，删列以后数据没了，反向 <code>ADD COLUMN</code> 只能恢复结构，恢复不了数据。改类型可能丢精度，改索引可能影响执行计划，改分区可能触发长时间锁。评审时要问的是“回滚后业务能恢复到什么程度”，不是“有没有反向 SQL”。</p>
<h2>DDL 风险地图</h2>
<h3>锁与元数据锁</h3>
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
<br><a href="https://386.4xieoy.cn/" target="_blank">https://386.4xieoy.cn/</a><br>
<p>MySQL 执行 DDL 需要元数据锁。长事务持有 MDL，DDL 等 MDL，后续查询又等 DDL，排队会迅速放大。评审时看到“表不大，应该很快”这种话，要追问当前有没有长事务、有没有未提交的批量任务、有没有定时任务正在扫这张表。MySQL 官方对 metadata locking 的说明值得每个评审人读一遍，尤其是 DDL 与长事务互相等待的场景。<a href="https://dev.mysql.com/doc/refman/8.0/en/metadata-locking.html">MySQL 8.0 Reference Manual: Metadata Locking</a></p>
<p>PostgreSQL 这边要看锁队列。<code>ALTER TABLE</code> 一旦拿不到锁，会排在队列里，后面的普通查询也可能被它挡住。评审时把 <code>lock_timeout</code> 写进变更脚本，比在会上说“我们会盯着”有用得多。超时失败可以重试，锁队列雪崩很难收场。<a href="https://www.postgresql.org/docs/current/explicit-locking.html">PostgreSQL Documentation: Explicit Locking</a></p>
<h3>复制延迟与从库回放</h3>
<p>大表 DDL 在主库执行快，不代表从库轻松。MySQL 主从复制里，DDL 和后续数据变更的回放可能造成延迟。用 gh-ost 或 pt-online-schema-change 把大表变更拆成影子表、拷贝、触发器和切表，能降低主库长锁风险，但会增加写放大、临时空间和切表复杂度。工具不是免死金牌，切表瞬间的锁、触发器带来的额外写入、从库延迟都要纳入评审。<a href="https://github.com/github/gh-ost">GitHub gh-ost</a></p>
<p>Percona 的 <code>pt-online-schema-change</code> 也是常见方案。它通过影子表、触发器和分块拷贝完成变更，适合很多 MySQL 大表场景。评审时要确认触发器数量、外键、表是否有主键或唯一键、切表窗口、复制延迟阈值和失败后的清理方式。没有主键或唯一键的表，工具行为要单独验证。<a href="https://docs.percona.com/percona-toolkit/pt-online-schema-change.html">Percona Toolkit Documentation: pt-online-schema-change</a></p>
<h3>存储、临时空间与日志</h3>
<p>加索引、改列类型、重建表、删列、改分区，都可能产生临时文件、undo、redo 和 binlog。评审时要看磁盘余量，不只看数据目录，还要看 <code>tmpdir</code>、binlog 目录、undo 表空间、备份盘。一个大表 DDL 把磁盘打满，恢复起来比锁表更难受。MySQL Online DDL 文档里对临时空间和日志的说明，应该在变更前逐项对照。<a href="https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html">MySQL 8.0 Reference Manual: Online DDL Operations</a></p>
<p>MySQL 8.0 的 atomic DDL 提升了 DDL 崩溃安全性，数据字典、存储引擎和 binlog 的原子性更好。它不等于“任何 DDL 都可以随便回滚”。原子性解决的是执行中断后的元数据一致性，不解决数据被删除、业务不兼容和复制延迟。<a href="https://dev.mysql.com/doc/refman/8.0/en/atomic-ddl.html">MySQL 8.0 Reference Manual: Atomic DDL</a></p>
<h3>应用兼容与发布顺序</h3>
<p>DDL 和应用发布顺序错了，数据库再稳也会出事故。加列相对安全，前提是旧代码不依赖 <code>SELECT *</code> 的列顺序，新列可空或有默认值。删列要先停写、停读、清缓存、确认没有旧版本实例，再删。改类型要确认驱动、ORM、序列化、报表、数仓抽取都能接受。改枚举值要确认旧代码不认识新值时不会崩。加非空列要确认默认值回填方式和锁行为。</p>
<p>扩展-收缩模式更适合线上大变更：先加新列，双写，分批回填，切读，观察，最后删旧列。每一步都可停、可观察、可回退。一次性 <code>ALTER TABLE</code> 把结构、数据、索引全做完，看起来干净，出问题时没有中间态可退。</p>
<h3>事务、锁等待与超时</h3>
<p>PostgreSQL 的 DDL 可以放在事务里，<code>BEGIN; ALTER TABLE ...; COMMIT;</code> 失败可以回滚。但事务里的 DDL 仍然持锁，事务越长，锁越久。评审时给 DDL 配 <code>lock_timeout</code> 和 <code>statement_timeout</code>，让它在拿不到锁时快速失败，别把队列拖死。<a href="https://www.postgresql.org/docs/current/sql-altertable.html">PostgreSQL Documentation: ALTER TABLE</a></p>
<p>MySQL 这边要关注 <code>innodb_lock_wait_timeout</code>、MDL 等待、长事务、未提交事务。评审材料里附上当前长事务检查结果，比口头保证更有价值。DDL 执行窗口避开批量任务、报表任务、数据同步任务，很多时候比换工具更有效。</p>
<h3>依赖对象与隐式影响</h3>
<p>表不是孤岛。视图、触发器、外键、存储过程、物化视图、分区、生成列、索引、统计信息、ORM 映射、数仓同步任务、缓存 key、消息体，都可能是隐式依赖。PostgreSQL 的 <code>ALTER TABLE</code> 文档里对依赖对象和锁的影响写得很细，改列类型、删列、改约束前要查依赖。<a href="https://www.postgresql.org/docs/current/sql-altertable.html">PostgreSQL Documentation: ALTER TABLE</a></p>
<p>MySQL 查视图、触发器、外键、索引可以用 <code>information_schema</code>。Oracle 这边还要看在线重定义、依赖对象、物化视图日志、触发器和权限。Oracle 官方管理员指南里对表管理和在线重定义的说明，适合在做大表结构变更前对照。<a href="https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tables.html">Oracle Database Administrator’s Guide: Managing Tables</a></p>
<h3>权限、审计与变更窗口</h3>
<p>DDL 账号权限要收口。生产库不应该让应用账号随便执行 DDL。变更单要记录执行人、复核人、执行时间、目标实例、SQL 全文、回滚脚本、验证 SQL、业务负责人。窗口要避开高峰、备份、批处理、主从切换演练。变更窗口不是“晚上没人”这么简单，要看业务低峰曲线和复制延迟曲线。</p>
<h3>回滚可行性</h3>
<p>评审时把回滚分成四层：语句级回滚、数据补偿、应用回滚、流量回滚。语句级回滚只解决结构；数据补偿解决被改写或删除的数据；应用回滚解决代码兼容；流量回滚解决入口切走。四层里任何一层没有方案，评审结论都不应该写“无风险”。</p>
<h2>评审材料与评审单</h2>
<p>一份能开会的 DDL 评审材料，至少包含这些内容：</p>
<ul>
<li>变更目标、业务背景、影响范围、负责人、执行窗口。</li>
<li>目标库类型、版本、实例规格、主从架构、复制方式。</li>
<li>表行数、数据大小、索引大小、增长趋势、是否有主键或唯一键。</li>
<li>SQL 全文，包括 <code>ALGORITHM</code>、<code>LOCK</code>、超时参数、分批参数。</li>
<li>依赖对象：视图、触发器、外键、存储过程、分区、生成列。</li>
<li>预计锁级别、预计执行时间、预计复制延迟、预计磁盘和日志增量。</li>
<li>应用发布顺序：先 DDL 还是先代码，是否双写，是否灰度读。</li>
<li>回滚脚本、数据补偿脚本、验证 SQL、备份点、恢复时间目标。</li>
<li>监控指标、熔断条件、谁有权终止变更。</li>
</ul>
<p>评审单不要只写“已评估”。写清楚最坏情况：锁等待 30 秒怎么办，复制延迟超过 60 秒怎么办，主库 CPU 超过 70% 怎么办，切表失败怎么办。没有熔断条件的变更，等于把决定权留给凌晨的告警电话。</p>
<h2>回滚方案怎么设计</h2>
<h3>先区分“结构回滚”和“数据回滚”</h3>
<p>结构回滚是恢复表结构、索引、约束。数据回滚是恢复被更新、删除、覆盖的数据。加列的结构回滚是删列，数据回滚不需要；删列的结构回滚是加列，数据回滚需要备份或补偿；改类型可能结构能回，数据精度回不来；分区切换可能结构能回，路由和数据分布回不来。评审时把这两件事分开写，能避免“反向 SQL 就是回滚”的错觉。</p>
<h3>扩展-收缩是默认思路</h3>
<p>线上大变更优先用扩展-收缩：加新列或新表，应用双写，分批回填，读路径灰度，确认旧路径无流量，再延迟删除旧结构。每一步都有观察点。出问题时停在新旧并存状态，应用回退，数据仍在。代价是变更周期长，代码要多写兼容逻辑。这个代价通常比一次性大 DDL 小。</p>
<p>版本管理工具能帮忙，但不能替代回滚设计。Liquibase 支持在 changelog 里声明 rollback，执行 <code>rollback</code> 命令可以回滚变更集。要注意，<code>dropColumn</code> 这类回滚会删数据，工具能回滚结构，不能替你恢复数据。<a href="https://docs.liquibase.com/commands/rollback/rollback.html">Liquibase Documentation: rollback</a></p>
<p>Flyway 用迁移脚本管理版本，社区版的核心思路是向前迁移。回滚策略要结合备份、补偿脚本和发布流程设计，不能假设每个迁移都有自动 undo。迁移脚本要进版本库，生产变更要能追溯到 commit。<a href="https://documentation.red-gate.com/flyway/flyway-concepts/migrations">Flyway Documentation: Migrations</a></p>
<h3>备份恢复是最后一道门</h3>
<p>备份恢复不是第一选择，但必须有。评审时要写清楚：最近一次可恢复备份时间，恢复到一个新实例需要多久，恢复后怎么校验，业务能接受丢多少数据。RTO 和 RPO 不是口号。删列、清数据、改类型、批量更新这类变更，备份点和恢复演练比反向 SQL 更可靠。</p>
<h3>回滚脚本要能执行</h3>
<p>很多回滚脚本只存在于文档里，没在测试库跑过。回滚脚本要包含：停止写入或切流量、应用版本回退、执行补偿 SQL、验证数据、恢复读流量。回滚脚本里要有幂等判断，避免重复执行把数据改坏。回滚窗口要算进变更窗口，不能假设回滚一瞬间完成。</p>
<h3>工具的回滚边界</h3>
<p>gh-ost 和 pt-online-schema-change 降低的是大表变更执行风险。它们通过影子表、拷贝、触发器、切表完成变更。切表前可以中止，切表后要回退通常需要反向变更或备份。评审时把“工具能中止”和“业务能回滚”分开看。工具中止不等于数据恢复。<a href="https://github.com/github/gh-ost">GitHub gh-ost</a></p>
<h2>不同数据库的评审重点</h2>
<p>MySQL 评审重点看：版本、Online DDL 支持矩阵、<code>ALGORITHM</code>、<code>LOCK</code>、MDL、长事务、复制延迟、binlog 格式、临时空间、触发器、外键、主键、切表窗口。MySQL 8.0 的 instant DDL 能减少部分加列成本，但支持范围随版本变化，别把“8.0 支持 instant”当成所有加列都 instant。执行时显式写 <code>ALGORITHM=INSTANT</code>，不支持就失败，避免优化器偷偷选 COPY。</p>
<p>PostgreSQL 评审重点看：锁级别、<code>lock_timeout</code>、事务边界、<code>CREATE INDEX CONCURRENTLY</code>、依赖对象、默认值回填、统计信息、复制槽、长事务。<code>CREATE INDEX CONCURRENTLY</code> 不能放在事务块里，失败可能留下 invalid 索引，需要清理。这个细节要在变更脚本里体现。<a href="https://www.postgresql.org/docs/current/sql-createindex.html">PostgreSQL Documentation: CREATE INDEX</a></p>
<p>Oracle 评审重点看：在线重定义、依赖对象、物化视图、触发器、权限、undo 表空间、归档空间、RAC 节点、Data Guard 延迟。Oracle 的在线重定义能降低大表变更停机时间，但准备、切换、清理步骤多，评审要按步骤演练。<a href="https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/managing-tables.html">Oracle Database Administrator’s Guide: Managing Tables</a></p>
<p>SQL Server 评审重点看：锁升级、在线索引重建、分区切换、事务日志、Always On 同步延迟、统计信息。不同数据库的“在线”含义不同，评审不能拿 MySQL 的经验套 PostgreSQL，也不能拿 PostgreSQL 的事务 DDL 套 MySQL。</p>
<h2>代码示例</h2>
<h3>MySQL 预检 SQL</h3>
<pre><code class="language-sql">-- 表规模
SELECT TABLE_SCHEMA, TABLE_NAME, TABLE_ROWS,
       ROUND((DATA_LENGTH + INDEX_LENGTH) / 1024 / 1024, 2) AS size_mb
FROM information_schema.TABLES
WHERE TABLE_SCHEMA = 'app' AND TABLE_NAME = 'orders';

-- 索引
SELECT INDEX_NAME,
       GROUP_CONCAT(COLUMN_NAME ORDER BY SEQ_IN_INDEX) AS columns
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = 'app' AND TABLE_NAME = 'orders'
GROUP BY INDEX_NAME;

-- 触发器
SELECT TRIGGER_NAME, EVENT_MANIPULATION, ACTION_TIMING
FROM information_schema.TRIGGERS
WHERE EVENT_OBJECT_SCHEMA = 'app' AND EVENT_OBJECT_TABLE = 'orders';

-- 视图依赖粗查
SELECT TABLE_SCHEMA, TABLE_NAME
FROM information_schema.VIEWS
WHERE VIEW_DEFINITION LIKE '%orders%';
</code></pre>
<h3>MySQL 显式指定算法和锁</h3>
<pre><code class="language-sql">ALTER TABLE orders
  ADD COLUMN channel varchar(32) NULL,
  ALGORITHM=INSTANT,
  LOCK=NONE;
</code></pre>
<p>不支持 instant 时让语句失败，比让数据库自行选择 COPY 更可控。执行前确认版本支持范围，执行后看告警和复制延迟。</p>
<h3>PostgreSQL 带超时的 DDL</h3>
<pre><code class="language-sql">SET lock_timeout = '3s';
SET statement_timeout = '30s';

BEGIN;
ALTER TABLE orders ADD COLUMN IF NOT EXISTS channel varchar(32);
COMMIT;
</code></pre>
<h3>PostgreSQL 锁等待预检</h3>
<pre><code class="language-sql">SELECT pid, state, wait_event_type, wait_event, query
FROM pg_stat_activity
WHERE datname = current_database()
  AND state &lt;&gt; 'idle';
</code></pre>
<h3>PostgreSQL 并发建索引</h3>
<pre><code class="language-sql">CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_channel
ON orders (channel);
</code></pre>
<p><code>CONCURRENTLY</code> 不能在事务块里执行。失败后检查 invalid 索引，清理后再重试。</p>
<h3>gh-ost 示例</h3>
<pre><code class="language-bash">gh-ost \
  --host=127.0.0.1 \
  --port=3306 \
  --user=ghost \
  --password='' \
  --database=app \
  --table=orders \
  --alter=&quot;ADD COLUMN channel varchar(32) NULL&quot; \
  --allow-on-master \
  --throttle-control-replicas=replica1:3306,replica2:3306 \
  --max-load=Threads_running=30 \
  --critical-load=Threads_running=100 \
  --chunk-size=1000 \
  --exact-rowcount \
  --execute
</code></pre>
<h3>pt-online-schema-change 示例</h3>
<pre><code class="language-bash">pt-online-schema-change \
  --alter &quot;ADD COLUMN channel varchar(32) NULL&quot; \
  --max-load Threads_running=30 \
  --critical-load Threads_running=100 \
  --chunk-size 1000 \
  --dry-run \
  D=app,t=orders,h=127.0.0.1,P=3306,u=ptuser
</code></pre>
<p><code>--dry-run</code> 通过后再加 <code>--execute</code>。执行前确认主键、触发器、外键、复制延迟阈值和临时空间。</p>
<h3>Liquibase 回滚声明</h3>
<pre><code class="language-xml">&lt;changeSet id=&quot;20240501-01&quot; author=&quot;dba&quot;&gt;
  &lt;addColumn tableName=&quot;orders&quot;&gt;
    &lt;column name=&quot;channel&quot; type=&quot;varchar(32)&quot;/&gt;
  &lt;/addColumn&gt;
  &lt;rollback&gt;
    &lt;dropColumn tableName=&quot;orders&quot; columnName=&quot;channel&quot;/&gt;
  &lt;/rollback&gt;
&lt;/changeSet&gt;
</code></pre>
<p>这里的 rollback 只回滚结构。<code>dropColumn</code> 会删数据，生产环境要配合备份和补偿方案。</p>
<h3>扩展-收缩 SQL 骨架</h3>
<pre><code class="language-sql">-- 阶段 1：加可空新列
ALTER TABLE orders ADD COLUMN channel_new varchar(32) NULL;

-- 阶段 2：分批回填，避免一条 UPDATE 打满
UPDATE orders
SET channel_new = channel
WHERE id &gt;= ? AND id &lt; ?
  AND channel_new IS NULL;

-- 阶段 3：应用双写，读路径灰度
-- 阶段 4：确认旧读无流量后，延迟删除旧列
</code></pre>
<h3>回滚验证 SQL</h3>
<pre><code class="language-sql">-- 应用先回退到只读旧列，不要立刻 DROP 新列
-- 检查新列是否被写入
SELECT COUNT(*) AS new_only_rows
FROM orders
WHERE channel_new IS NOT NULL
  AND channel IS NULL;
</code></pre>
<h2>演练、监控与熔断</h2>
<p>评审通过不等于变更安全。生产执行前要在测试库或影子库演练，记录实际锁等待、执行时长、复制延迟、磁盘增量。小表演练不能替代大表估算，但能验证脚本语法、回滚顺序、应用兼容和监控指标。</p>
<p>执行时盯这些指标：主库活跃线程、锁等待、CPU、IO、临时空间、binlog 增长、undo 增长、从库延迟、应用错误率、接口耗时、缓存命中率。给变更设熔断条件：复制延迟超过阈值暂停，活跃线程超过阈值暂停，锁等待超过阈值终止，应用错误率上升回滚。熔断条件要提前写进变更单，现场不要靠争论。</p>
<p>评审会最有价值的五个问题：最坏情况下锁多久？复制延迟最高多少？回滚需要几分钟？回滚会不会丢数据？谁有权在异常时终止变更？五个问题答不上来，评审结论不应该通过。</p>
<h2>两个常见事故场景</h2>
<p>一个场景是大表加索引。开发在测试库几十万行上执行很快，生产两亿行直接用 <code>ALTER TABLE</code>。主库开始拷贝，临时空间上涨，从库延迟增大，长事务导致 MDL 排队，业务查询超时。事后复盘发现，测试库没开复制，变更单没写临时空间估算，执行时没人看复制延迟。这个事故的根因不是索引不该加，是评审没把复制和容量放进来。</p>
<p>另一个场景是删列。开发确认代码不再使用旧列，直接 <code>DROP COLUMN</code>。上线后发现报表任务还在读旧列，备份恢复花了四十分钟。回滚脚本写了 <code>ADD COLUMN</code>，结构恢复了，数据没有。这个事故的根因是把结构回滚当成数据回滚。删列前要查依赖、停读、清缓存、保留备份、延迟删除，必要时先改名为废弃列观察一个发布周期。</p>
<h2>评审清单</h2>
<ul>
<li>变更目标写清楚，影响表、实例、业务线、负责人明确。</li>
<li>SQL 全文进变更单，包含算法、锁、超时、分批参数。</li>
<li>表规模、索引、主键、外键、触发器、视图依赖已查。</li>
<li>长事务、批量任务、定时任务、复制延迟已确认。</li>
<li>磁盘、临时空间、binlog、undo、备份空间已估算。</li>
<li>应用发布顺序明确：先 DDL 还是先代码，是否双写，是否灰度读。</li>
<li>回滚分四层：结构、数据、应用、流量，每层有脚本或步骤。</li>
<li>备份点、恢复演练、RTO、RPO 已确认。</li>
<li>监控指标和熔断条件写进变更单。</li>
<li>执行人、复核人、终止权限、回滚决策人明确。</li>
<li>变更后验证 SQL 和观察窗口明确。</li>
<li>评审结论写“通过”“有条件通过”“不通过”，条件要可执行。</li>
</ul>
<p>数据库变更评审不需要把每次变更搞成大型项目。它需要的是把最坏情况提前说清楚，把回滚路径提前跑通，把应用和数据库的发布顺序排好。DDL 风险从来不是单点风险，锁、复制、容量、兼容、回滚、窗口、责任，任何一项漏掉，都可能在凌晨三点变成告警。评审的价值，是让变更在可控的范围内发生，也让失败有路可退。</p>