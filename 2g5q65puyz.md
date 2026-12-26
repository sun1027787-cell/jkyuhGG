<h1>同步调用改异步：解耦与削峰的手段</h1>
<p>订单接口慢到 3 秒，用户开始刷新，监控上 Tomcat 线程池先满，数据库连接池跟着满，库存服务超时，支付服务重试，最后整个下单链路像被人掐住脖子。这种场面我见过太多次。代码里往往只有几行同步 RPC：查库存、锁优惠券、调支付、写订单。每行都“只是远程调用一下”，串起来就是一条又长又脆的链路。</p>
<p>同步调用不是原罪。用户登录后要立刻看到订单详情，这种查询同步做很合理。问题出在把不该同步的副作用塞进主链路：发短信、加积分、写审计、更新搜索索引、推推荐特征。这些活儿晚几秒没关系，失败也不该让用户下单失败。把这部分挪到异步通道，接口响应时间会降，故障面会收窄，系统也终于能把突发流量先接住。</p>
<p>异步化通常有两个目标：解耦和削峰。解耦解决“谁依赖谁”，削峰解决“什么时候处理”。两件事经常被混在一起谈，落地手段却不一样。消息队列是常用工具，但它不是魔法箱子，消息进去不会自动消失，消费者能力不够，队列只会把问题从接口层搬到消费层。（来源：<a href="https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-messaging">Azure 异步消息模式</a>）</p>
<h2>同步调用到底贵在哪</h2>
<p>同步链路的时间是加法。库存 80ms，优惠券 60ms，支付 300ms，数据库 20ms，接口 p50 看起来还能忍。尾部延迟一抖，库存 1.2 秒，支付 2 秒，整条链路就变成 3 秒以上。上游客户端超时重试，流量翻倍，下游更慢。同步调用把下游的抖动直接放大成上游的排队。</p>
<pre><code class="language-java">@RestController
class OrderController {
    private final InventoryClient inventory;
    private final CouponClient coupon;
    private final PaymentClient payment;
    private final OrderRepository orders;

    @PostMapping(&quot;/orders&quot;)
    Order create(@RequestBody CreateOrder cmd) {
        inventory.reserve(cmd.sku(), cmd.qty());      // 远程调用
        coupon.lock(cmd.userId(), cmd.couponId());    // 远程调用
        payment.charge(cmd.userId(), cmd.amount());   // 远程调用
        return orders.save(Order.from(cmd));
    }
}
</code></pre>
<p>这段代码看起来直白，问题藏在资源占用里。一个请求占着一个线程，线程等着远程调用返回。线程不是免费的，线程池也不是无限大。按 Little's Law 粗算，200 QPS、平均延迟 200ms，需要 40 个并发线程；延迟涨到 2 秒，同样 QPS 需要 400 个并发线程。线程池一满，新请求排队，排队又拉高延迟，最后连健康检查都超时。很多“服务雪崩”不是下游挂了，是上游线程先被慢调用耗光。</p>
<p>同步调用还会把失败传播得很快。库存服务超时，订单接口报错；优惠券服务抖一下，支付已经扣款，订单却没落库；支付回调慢，用户看到“系统繁忙”，实际钱已经走了。超时、重试、退避、熔断这些手段能缓解，但不能改变同步链路“一荣俱荣、一损俱损”的结构。（来源：<a href="https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/">AWS Builders Library：超时、重试与抖动退避</a>）</p>
<p>耦合也在同步调用里悄悄长大。订单服务直接依赖库存接口、优惠券接口、支付接口、短信接口、积分接口。每加一个副作用，订单服务就要多改一次代码、多配一个超时、多处理一种异常。下游换个字段，订单服务跟着发版。调用方知道太多被调用方的细节，系统边界就糊了。</p>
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
<br><a href="https://3hc.4xieoy.cn/" target="_blank">https://3hc.4xieoy.cn/</a><br>
<h2>解耦和削峰不是一回事</h2>
<p>解耦的核心是依赖方向变了。订单服务只负责把“订单已创建”这个事实说清楚，谁关心谁订阅。库存服务关心预占，积分服务关心加积分，搜索服务关心索引，通知服务关心短信。订单服务不需要知道有多少个消费者，也不需要知道它们什么时候处理完。新增一个“风控画像”消费者，订单服务不用发版。消息契约稳定，消费者可以独立部署、独立扩容、独立失败。</p>
<p>命令和事件要分清。命令是“请你做某事”，通常一个接收方，比如“预占库存”；事件是“已经发生某事”，可以有多个订阅方，比如“订单已创建”。把命令当事件广播，容易让多个消费者重复做同一件事；把事件当命令点对点发，又丢了解耦的意义。消息里放稳定 ID、业务字段、版本号，别把整张数据库表序列化进去。消费者需要详情就回查，或者做读模型，别让消息体变成第二个数据库。</p>
<p>削峰的核心是时间和容量。队列把突发请求接住，消费者按自己的节奏处理。假设秒杀流量 10,000 次/秒，持续 30 秒，消费者只能处理 2,000 次/秒。30 秒内到达 300,000 条消息，消费者处理 60,000 条，队列积压 240,000 条。突发结束后，按 2,000 次/秒排空，需要 120 秒。这个账要提前算，队列保留期、磁盘、消费者扩容速度、下游承载能力都要算进去。队列不是无限水池，保留期过了消息就没了。（来源：<a href="https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/welcome.html">AWS SQS 开发人员指南</a>）</p>
<p>削峰也不是“把延迟藏起来”。用户下单接口返回 202，订单状态是“处理中”，用户迟早要看到结果。队列积压 10 分钟，用户体验就是 10 分钟后才收到短信、积分才到账。某些业务能接受，某些不能。支付确认、库存扣减、优惠券核销这类强一致步骤，不能靠队列“先收着再说”。异步化之前先画清楚：哪些步骤必须当场给结果，哪些步骤可以最终一致。</p>
<h2>哪些调用适合改异步</h2>
<p>适合异步的调用有几个共同点：不在用户立即感知的关键路径上；失败可以重试；重复执行有办法收敛；下游不要求调用方立刻拿到返回值。发短信、写审计日志、更新搜索索引、加积分、推推荐特征、生成报表、同步数据到数仓，这些都很适合。它们失败一次，重试就行；重复一次，幂等就行；晚几秒，用户基本无感。</p>
<p>不适合异步的调用也要说清楚。用户点“提交订单”后要立刻知道库存够不够、优惠券能不能用、支付是否成功，这些步骤要么同步返回，要么用异步请求-响应模式给用户一个明确状态。余额查询、权限校验、风控决策这类强依赖结果的操作，硬改成“发消息然后猜结果”，只会把简单问题复杂化。异步不是让所有接口都返回“处理中”，是让不该阻塞主链路的工作离开主链路。</p>
<p>这里要特别提 <code>@Async</code>。很多团队把方法上加个 <code>@Async</code> 就叫异步化，实际上只是把任务丢进本机线程池。线程池满了照样阻塞，服务重启任务就丢，多实例之间没有统一缓冲，事务上下文和请求上下文也不会自动传过去。它适合短小的、可丢的、非关键的副作用，不适合承担解耦和削峰。把本机线程池当消息队列用，流量一上来，线程池队列先爆，问题只是换了地方。（来源：<a href="https://docs.spring.io/spring-framework/reference/integration/scheduling.html#scheduling-annotation-support-async">Spring Framework 异步执行文档</a>）</p>
<pre><code class="language-java">@Service
class SmsService {
    @Async(&quot;smsExecutor&quot;)
    public void send(String phone, String text) {
        // 本机线程池执行，服务重启后任务丢失
    }
}
</code></pre>
<p>需要返回值怎么办？用异步请求-响应。接口返回 <code>202 Accepted</code> 和 <code>correlationId</code>，调用方轮询状态，或者服务端通过 webhook、SSE 推送结果。消息里带 <code>correlationId</code>，消费端处理完写结果表，查询接口按 ID 返回。这样调用方拿到的是“已受理”，不是“已完成”。状态机要设计清楚：<code>PENDING</code>、<code>PROCESSING</code>、<code>SUCCEEDED</code>、<code>FAILED</code>，失败要能查原因，不能只返回一个“处理中”就消失。（来源：<a href="https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply">Azure 异步请求-响应模式</a>）</p>
<h2>从同步到异步的改造路径</h2>
<p>改造别一上来就换中间件。先把调用分类：主链路必须同步的，副作用可异步的，查询可缓存的，失败可补偿的。分类完再定消息契约。消息体别贪大，放业务 ID、事件类型、版本号、幂等键、发生时间、必要快照字段。消费者需要更多数据就回查订单服务或读模型。消息版本要能共存，老消费者不认识新字段就忽略，新消费者兼容老消息。</p>
<p>生产者这边最容易踩的坑是“数据库写成功，消息发失败”或者“消息发成功，数据库写失败”。在事务里直接调 MQ，事务回滚了消息已经发出去；先发消息再写库，写库失败消费者已经收到。Transactional Outbox 是常用解法：业务数据和待发消息写在同一张本地事务表，后台发布器扫描 outbox 发消息，发成功标记已发布。数据库事务保证业务和 outbox 原子，消息系统保证至少一次投递，消费端保证幂等。链路长一点，可靠性高很多。（来源：<a href="https://microservices.io/patterns/data/transactional-outbox.html">Transactional Outbox 模式</a>）</p>
<pre><code class="language-sql">CREATE TABLE outbox (
  id            BIGSERIAL PRIMARY KEY,
  aggregate_id  VARCHAR(64)  NOT NULL,
  event_type    VARCHAR(64)  NOT NULL,
  payload       JSONB        NOT NULL,
  created_at    TIMESTAMPTZ  NOT NULL DEFAULT now(),
  published_at  TIMESTAMPTZ,
  UNIQUE (aggregate_id, event_type)
);
</code></pre>
<pre><code class="language-java">@Transactional
public Order createOrder(CreateOrder cmd) {
    Order order = orders.save(Order.from(cmd));
    outbox.save(OutboxEvent.of(order.id(), &quot;OrderCreated&quot;, order.toEvent()));
    return order;
}
</code></pre>
<p>发布器要处理确认和重试。Kafka 生产者有 <code>acks</code>、重试、幂等生产者配置；RabbitMQ 有 publisher confirm；SQS 有发送确认。发布器崩溃可能重复发，消费端必须幂等。发布器扫描频率、批量大小、锁策略要按吞吐调，别用一条一条同步 <code>send().get()</code> 把发布器拖死。生产环境更常见的是 CDC 抽 outbox，Debezium 这类工具把 outbox 表变更转成事件，业务代码更干净。（来源：<a href="https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html">Debezium Outbox Event Router</a>）</p>
<pre><code class="language-java">@Scheduled(fixedDelay = 500)
public void publishOutbox() {
    List&lt;OutboxEvent&gt; batch = outbox.lockUnpublished(100);
    for (OutboxEvent e : batch) {
        ProducerRecord&lt;String, String&gt; record =
            new ProducerRecord&lt;&gt;(&quot;order-events&quot;, e.aggregateId(), e.payload());
        kafka.send(record).get(2, TimeUnit.SECONDS); // 示例写法，生产环境应批量、异步确认
        outbox.markPublished(e.id());
    }
}
</code></pre>
<p>消费端先保证幂等，再谈其他。至少一次投递意味着重复消息一定会出现：生产者重试、消费者重启、网络超时、ack 丢失。幂等键可以用业务唯一键，比如订单 ID + 事件类型，也可以用消息 ID。消费前先写去重表，唯一约束冲突就跳过；业务操作和去重记录放在同一个本地事务里。别用“先查有没有，再插入”，并发下会漏。数据库唯一约束、Redis SETNX、状态机条件更新都能做幂等，选适合业务语义的。（来源：<a href="https://microservices.io/patterns/communication-style/idempotent-consumer.html">Idempotent Consumer 模式</a>）</p>
<pre><code class="language-sql">CREATE TABLE consumed_message (
  message_id  VARCHAR(128) PRIMARY KEY,
  consumer    VARCHAR(64)  NOT NULL,
  consumed_at TIMESTAMPTZ  NOT NULL DEFAULT now()
);
</code></pre>
<pre><code class="language-java">@Transactional
public void onOrderCreated(OrderCreated msg) {
    int inserted = jdbc.update(&quot;&quot;&quot;
        INSERT INTO consumed_message(message_id, consumer)
        VALUES (?, ?) ON CONFLICT DO NOTHING
        &quot;&quot;&quot;, msg.messageId(), &quot;inventory&quot;);

    if (inserted == 0) return;
    inventory.reserve(msg.orderId(), msg.sku(), msg.qty());
}
</code></pre>
<p>重试要有边界。瞬时错误可以重试，参数错误、业务规则拒绝、消息格式错误重试一万次也没用。重试加退避和抖动，别让失败消费者在同一秒集体重试，把下游再打一遍。重试次数到阈值进死信队列，死信要有告警、有查询入口、有重放工具。死信不是垃圾桶，堆着没人看，等于消息丢了。（来源：<a href="https://learn.microsoft.com/en-us/azure/architecture/patterns/retry">Azure 重试模式</a>；<a href="https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html">AWS SQS 死信队列</a>）</p>
<p>顺序问题别想当然。Kafka 只保证分区内有序，消息按 key 进同一分区才有顺序；RabbitMQ 单队列单消费者能保序，多消费者就不保证；SQS 标准队列不保序，FIFO 队列有吞吐限制。订单状态变更要保序，就用订单 ID 做分区 key；库存扣减和释放要保序，也得按 SKU 或订单维度路由。全局有序代价很高，大多数业务只需要局部有序。消费端还要处理乱序：状态机只接受合法迁移，旧消息迟到就丢弃或记录，别把“已支付”改回“待支付”。（来源：<a href="https://kafka.apache.org/documentation/#consumerconfigs">Kafka 消费者配置文档</a>）</p>
<p>消费端背压比生产者限流更重要。RabbitMQ 的 prefetch 设太大，消费者一次拉一堆消息在内存里排队，故障时消息全压在客户端；设太小，吞吐上不去。Kafka 的 <code>max.poll.records</code>、<code>fetch.min.bytes</code>、<code>max.poll.interval.ms</code> 会影响消费节奏和 rebalance。消费者并发度要和下游连接池、数据库容量匹配，别把消费端扩到 100 个实例，下游数据库先挂了。（来源：<a href="https://www.rabbitmq.com/docs/consumer-prefetch">RabbitMQ Consumer Prefetch</a>）</p>
<pre><code class="language-yaml">spring:
  rabbitmq:
    listener:
      simple:
        prefetch: 20
        concurrency: 4
        max-concurrency: 8
</code></pre>
<p>削峰参数要算账。队列积压看两个指标：消息数量和最老消息年龄。数量大但年龄小，可能只是吞吐高；数量不大但年龄大，说明消费者卡住或消息一直失败。消费者利用率长期 80% 以上，突发一来就排空不了。保留期要覆盖最长故障窗口，SQS 默认保留 4 天，最大 14 天；Kafka 按 topic 配 retention；RabbitMQ 要配队列长度和溢出策略。队列满了是拒写还是丢消息，要提前定，别等生产环境自己选。</p>
<h2>异步请求-响应与一致性</h2>
<p>用户提交订单后要看到结果，异步化不能只返回一个空壳。接口层做三件事：校验参数、落订单、写 outbox，然后返回 <code>202</code> 和订单 ID。库存预占、优惠券核销、支付发起、积分、通知由消费者处理。订单状态机记录 <code>PENDING</code>、<code>STOCK_RESERVED</code>、<code>PAID</code>、<code>FAILED</code>。查询接口按订单 ID 返回状态和失败原因。前端轮询或 SSE 订阅状态，用户体验从“转圈等 3 秒”变成“提交成功，处理中，几秒后刷新”。这个体验是否可接受，要和产品确认。</p>
<pre><code class="language-java">@PostMapping(&quot;/orders&quot;)
public ResponseEntity&lt;Map&lt;String, String&gt;&gt; create(@RequestBody CreateOrder cmd) {
    String orderId = orderService.accept(cmd);
    return ResponseEntity.accepted()
        .header(&quot;X-Correlation-Id&quot;, orderId)
        .body(Map.of(&quot;orderId&quot;, orderId, &quot;status&quot;, &quot;PENDING&quot;));
}
</code></pre>
<p>跨服务一致性用 Saga 或补偿事务。订单创建后库存预占成功，支付失败，要释放库存；优惠券锁定成功，订单取消，要解锁优惠券。每个正向操作配一个补偿操作，补偿也要幂等、可重试。Saga 分编排式和协同式，简单链路用事件协同，复杂链路用编排器集中管理状态。别把 Saga 当成分布式事务的银弹，它保证最终一致，不保证隔离性，中间状态可能被读到，业务要能接受。（来源：<a href="https://microservices.io/patterns/data/saga.html">Saga 模式</a>）</p>
<p>强一致步骤别硬异步。支付扣款、库存实际扣减、优惠券核销，这些要么同步返回结果，要么用可靠的异步请求-响应加状态机，别发个消息就当成功。异步化是把“等待”从请求线程挪到后台，不是把“责任”丢掉。接口返回 202 之后，系统必须有人对最终状态负责：失败要补偿，超时要告警，积压要扩容，死信要处理。</p>
<h2>可观测性与容量</h2>
<p>异步系统最怕黑盒。消息从生产者到消费者，要能串起来：trace ID、message ID、correlation ID、业务 ID、重试次数、消费耗时、队列名、分区号。OpenTelemetry 的消息语义约定定义了消息系统的 span 属性和上下文传播方式，接入后能在链路追踪里看到“接口 → 生产者 → 队列 → 消费者 → 下游”的完整路径。日志里别只打“消费成功”，把消息 ID 和业务 ID 打上，排查重复消费和丢失才有抓手。（来源：<a href="https://opentelemetry.io/docs/specs/semconv/messaging/">OpenTelemetry Messaging Semantic Conventions</a>）</p>
<p>指标至少覆盖：生产速率、消费速率、积压消息数、最老消息年龄、消费失败率、重试次数、死信数量、消费者并发利用率、下游 p99、数据库连接池使用率。告警别只配队列长度，配最老消息年龄和消费停滞时间。队列长度 10 万不一定有事，最老消息 30 分钟没动一定有事。消费者实例数为 0、分区没有消费者、DLQ 突然增长，这些都要告警。</p>
<p>压测要压突发，不是只压平均。先压 10 分钟稳定流量，再压 30 秒 5 倍突发，观察队列积压和排空时间；再模拟消费者宕机、下游超时、数据库慢查询、消息重复投递。压测时把重试和死信打开，别让消费者无限重试把队列堵死。容量规划按“峰值到达率 × 峰值持续时间”和“消费者排空能力”算，留 30% 到 50% 余量。队列是缓冲，不是免费扩容。</p>
<h2>一个订单链路的落地示例</h2>
<p>改造前，订单接口同步调用库存、优惠券、支付、积分、短信。改造后，订单接口只做参数校验、订单落库、写 outbox，返回 <code>202</code>。库存消费者订阅 <code>OrderCreated</code>，预占库存后发 <code>StockReserved</code>；优惠券消费者订阅 <code>OrderCreated</code>，锁定优惠券后发 <code>CouponLocked</code>；编排器收到两个事件后发起支付；支付成功发 <code>OrderPaid</code>，积分消费者加积分，通知消费者发短信，搜索消费者更新索引。每个消费者独立扩容，失败进各自重试队列和死信队列。</p>
<p>消息契约要写清楚。<code>OrderCreated</code> 包含 <code>messageId</code>、<code>orderId</code>、<code>userId</code>、<code>sku</code>、<code>qty</code>、<code>amount</code>、<code>occurredAt</code>、<code>version</code>。消费者不依赖消息体里的所有字段，只取自己需要的。字段变更走版本兼容：新增字段可选，删除字段先废弃再下线，枚举值新增要能让老消费者忽略。消息体里别放手机号、身份证、银行卡全量明文，敏感字段脱敏或只放引用 ID，消费者需要时回查授权接口。</p>
<p>灰度切换要稳。先双写：同步链路继续跑，同时写 outbox 发消息，消费者只记录不执行，比对两边结果。再切读：查询接口读新状态表，老链路结果做对账。最后切写：关闭同步副作用，只走异步。切写前准备好回滚开关，出问题能切回同步。对账任务每天跑，比较订单状态、库存流水、优惠券流水、积分流水，差异进人工处理队列。别指望一次上线就完美，异步系统靠对账和补偿兜底。</p>
<h2>常见坑和检查清单</h2>
<p>最常见的坑是把线程池当队列。<code>@Async</code> 一加，接口确实快了，线程池队列一满，任务被拒绝，异常还没人接。服务重启，内存里的任务全丢。这个方案只适合可丢的短任务，不适合订单、支付、库存这类必须可靠的处理。</p>
<p>第二个坑是事务和消息不原子。数据库提交了，消息没发；消息发了，数据库回滚。Outbox 不是唯一解，但它是目前最朴素可靠的解。用 CDC 抽 outbox 更省事，业务代码不用在事务里碰 MQ。</p>
<p>第三个坑是消费端不做幂等。至少一次投递下，重复消息是常态。没有唯一约束、没有状态机校验、没有去重表，重复扣库存、重复加积分、重复发短信迟早发生。幂等不是“查一下有没有”，是“唯一约束 + 事务 + 状态机”组合。</p>
<p>第四个坑是重试没有边界。失败就无限重试，消费者被一条坏消息卡死，队列后面全堵。重试要有次数、退避、抖动、死信。死信要有告警和重放工具，重放前先修数据或修代码。</p>
<p>第五个坑是顺序假设错误。以为 Kafka 全局有序，以为 RabbitMQ 多消费者还能保序，以为 SQS 标准队列不丢不重。消息系统只提供有限语义，业务自己要用分区 key、状态机、版本号处理乱序和重复。</p>
<p>第六个坑是只监控队列长度。队列长不代表故障，队列不动才是故障。最老消息年龄、消费速率、失败率、DLQ 增长、消费者实例数，这些指标比长度更早暴露问题。</p>
<p>第七个坑是把异步当甩锅。接口返回 202 之后，订单最终失败没人管，用户永远看到“处理中”。异步系统必须有状态查询、失败通知、补偿任务、对账任务。用户可以不等待，但系统不能不知道结果。</p>
<p>检查清单可以很短：这条调用必须同步吗？失败能重试吗？重复执行会怎样？消息丢了怎么办？消息积压谁报警？消费者扩得动吗？下游扛得住吗？回滚怎么切？对账谁来做？这些问题答不上来，先别改异步。</p>
<p>同步改异步，先把边界画清楚，再把消息可靠性和消费幂等做扎实，最后才是队列选型和参数调优。队列能解耦，也能削峰，但它不会替你处理一致性，也不会替你承担业务责任。接口变快只是表面，系统能不能在突发、重复、失败、积压里保持正确，才是这件事的真正难点。</p>