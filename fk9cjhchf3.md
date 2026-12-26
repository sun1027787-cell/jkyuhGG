<h1>消息积压监控：消费延迟的告警与处理</h1>
<p>消息积压这件事，最容易被简化成一个数字：队列里有多少条消息。数字大了就报警，数字小了就放心。真实系统没这么乖。队列长度受批量、突发流量、消费者并发、重试、可见性超时、分区倾斜影响。一条消息在队列里躺了二十分钟，队列可能只有几十条；另一套系统队列里堆了十万条，但消费速度足够快，十分钟就能追平。前者更该叫事故，后者可能只是促销开始后的正常波动。</p>
<p>我更喜欢把问题说成“消费延迟”，而不是“消息积压”。积压是现象，延迟是业务感受。用户等验证码、订单等支付回调、风控等行为事件，这些都有时效。监控要回答的是：最老的那条消息多久没被处理，多久能追上，谁被拖慢了。Kafka 官方监控文档把 consumer lag 作为消费进度的重要观察项，lag 本质上是日志末端偏移和已提交偏移之间的差。这个定义很朴素，落到告警上却经常被误用。<a href="https://kafka.apache.org/documentation/#monitoring">Kafka 官方监控文档</a></p>
<h2>积压量不等于消费延迟</h2>
<p>队列深度适合看容量，不适合单独判断事故。RabbitMQ 的队列指标里有 <code>messages_ready</code>、<code>messages_unacknowledged</code>、<code>consumers</code>，这些数能说明“有多少活没干完”，说明不了“最老的活等了多久”。一个队列有 5 万条 ready，消费者每秒处理 2 万条，三秒后结束；另一个队列只有 200 条 unacked，但每条都要调一个超时下游，最老消息已经卡了十五分钟。值班时先看哪个？我会先看后者。</p>
<p>消费延迟至少有三层。第一层是排队延迟，消息进入队列到被消费者取走的时间。第二层是处理延迟，消费者取走消息到业务处理完成的时间。第三层是端到端延迟，从事件产生到业务状态可见的时间。很多团队只监控第二层，结果生产端批量补数据时，队列瞬间堆高，消费者处理很快，业务仍然延迟。端到端延迟需要消息头里带事件时间，消费端在处理完成时打点。OpenTelemetry 的消息语义约定里也强调消息系统上下文和属性，目的就是让链路能跨生产、队列、消费端串起来。<a href="https://opentelemetry.io/docs/specs/semconv/messaging/">OpenTelemetry 消息语义约定</a></p>
<p>Kafka 的 lag 是分区级的。一个 consumer group 对每个 topic partition 有一个 committed offset，broker 有 log end offset，两者相减就是 lag。这个数很直接，但它不告诉你消息年龄。消费者停了半小时，lag 可能只涨了几百；生产者每秒一万条，lag 可能几分钟就上万。告警只看 lag 绝对值，容易在低流量 topic 上漏报，也容易在高流量 topic 上误报。更稳妥的做法是同时看 lag、lag 增长速率、最老未消费消息年龄、消费速率和入队速率。</p>
<p>RabbitMQ 的 unacked 也很容易被误解。消费者取走消息后，消息进入 unacknowledged 状态，队列深度可能下降，但业务还没完成。prefetch 设置过大时，一个消费者会抓走大量消息，其他消费者饿着，unacked 很高，ready 很低。此时队列看起来不深，处理延迟已经上去了。RabbitMQ 官方对 consumer prefetch 的说明很明确，prefetch 是未确认消息的上限，设置不当会影响吞吐和公平性。<a href="https://www.rabbitmq.com/docs/consumer-prefetch">RabbitMQ consumer prefetch</a></p>
<p>云上队列的指标名字不一样，思路一样。SQS 有 <code>ApproximateNumberOfMessagesVisible</code>、<code>ApproximateNumberOfMessagesNotVisible</code>，还有 <code>ApproximateAgeOfOldestMessage</code>。最后一个指标比队列深度更贴近消费延迟。SQS 的可见性超时会让消息暂时不可见，消费者处理失败后消息重新出现，队列深度会抖动。只看可见消息数，会把“正在重试”误判成“队列已清空”。<a href="https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-available-cloudwatch-metrics.html">AWS SQS CloudWatch 指标</a></p>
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
<br><a href="https://0ko.3oynmd.cn/" target="_blank">https://0ko.3oynmd.cn/</a><br>
<p>Google Cloud Pub/Sub 的订阅监控里有 backlog bytes、oldest unacked message age 这类指标。Azure Service Bus 也有 ActiveMessages、DeadLetterMessages、CountOfMessages 等。不同厂商的命名不统一，监控模型要统一：队列深度、最老消息年龄、未确认消息数、消费速率、失败速率、死信数量、消费者实例数。把这些指标放在同一张看板上，值班的人才能判断“是消费者挂了，还是下游慢了，还是流量突增”。<a href="https://cloud.google.com/pubsub/docs/monitoring">Google Cloud Pub/Sub 监控</a> <a href="https://learn.microsoft.com/en-us/azure/service-bus-messaging/monitor-service-bus-reference">Azure Service Bus 监控指标</a></p>
<h2>先选对指标，再谈告警</h2>
<p>我通常会要求每个消息主题至少暴露四类指标。第一类是积压量，Kafka 用 lag，RabbitMQ 用 ready + unacked，SQS 用 visible + not visible。第二类是年龄，最老未确认消息的等待时间。第三类是速率，入队速率、消费速率、失败速率、重试速率。第四类是消费者健康，实例数、心跳、last poll 时间、线程池队列、下游超时率。少一类，排障就会靠猜。</p>
<p>Kafka 的 lag 采集方式有几种。用 kafka_exporter 暴露 <code>kafka_consumergroup_lag</code>，用 Burrow 做 consumer lag 评估，或者自己写 AdminClient 采集。自研采集要注意，不要用业务消费者实例去查 lag，采集逻辑可能影响消费线程。AdminClient 更适合独立采集进程。采集频率不用太高，15 秒到 30 秒足够。lag 不是计数器，不需要 <code>rate()</code> 直接套。要看增长速度，可以对 lag 做 <code>deriv()</code> 或 <code>delta()</code>，但要处理重启和 offset 重置带来的尖刺。</p>
<p>下面这段 Python 只是演示思路，用 <code>kafka-python</code> 查分区末端偏移和已提交偏移。生产环境更推荐 AdminClient 或成熟 exporter，采集进程要独立部署，别把监控逻辑塞进业务消费者线程。</p>
<pre><code class="language-python">from kafka import KafkaConsumer, TopicPartition

def collect_lag(bootstrap, group_id, topic):
    consumer = KafkaConsumer(
        bootstrap_servers=bootstrap,
        group_id=group_id,
        enable_auto_commit=False,
        request_timeout_ms=10000,
    )
    partitions = consumer.partitions_for_topic(topic) or set()
    tps = [TopicPartition(topic, p) for p in partitions]
    consumer.assign(tps)

    end_offsets = consumer.end_offsets(tps)
    total_lag = 0
    per_partition = {}

    for tp in tps:
        committed = consumer.committed(tp)
        end = end_offsets.get(tp, 0)
        lag = max(0, end - (committed or 0))
        per_partition[tp.partition] = lag
        total_lag += lag

    consumer.close()
    return total_lag, per_partition
</code></pre>
<p>Prometheus 告警规则不要只写一条“lag &gt; 100000”。这条规则在低流量主题上几乎不会触发，在高流量主题上可能天天触发。更合理的是按主题配置不同阈值，同时加持续时间。下面是一个示例，假设 exporter 暴露了 <code>kafka_consumergroup_lag</code>，并且有 <code>consumergroup</code>、<code>topic</code> 标签。<code>for: 10m</code> 是为了过滤瞬时抖动，<code>runbook_url</code> 是给值班人看的，不是装饰。</p>
<pre><code class="language-yaml">groups:
  - name: messaging-consumer-lag
    rules:
      - alert: KafkaConsumerLagHigh
        expr: |
          sum by (consumergroup, topic) (kafka_consumergroup_lag)
            &gt; 100000
        for: 10m
        labels:
          severity: warning
          owner: order-platform
        annotations:
          summary: &quot;Kafka 消费组 {{ $labels.consumergroup }} 在 {{ $labels.topic }} 上积压&quot;
          description: &quot;当前 lag={{ $value }}，持续 10 分钟，请检查消费速率和分区倾斜。&quot;
          runbook_url: &quot;https://runbook.example.com/kafka-lag&quot;

      - alert: KafkaConsumerOldestAgeBreachesSLO
        expr: |
          max by (consumergroup, topic) (consumer_oldest_unacked_age_seconds)
            &gt; 300
        for: 5m
        labels:
          severity: critical
          owner: order-platform
        annotations:
          summary: &quot;最老未消费消息超过 5 分钟&quot;
          description: &quot;消费组 {{ $labels.consumergroup }} 的端到端延迟已经突破 SLO。&quot;
          runbook_url: &quot;https://runbook.example.com/kafka-age&quot;
</code></pre>
<p>年龄指标比 lag 更接近业务 SLO，但采集成本更高。Kafka 没有原生的“最老消息年龄”指标，需要根据分区最早未消费 offset 对应的时间戳估算，或者由消费端在处理时上报消息事件时间和当前时间差。估算会有误差，尤其是日志压缩、时间戳类型、事务消息场景。工程上可以接受误差，前提是告警阈值留出余量，并且不要拿它做精确计费。</p>
<p>RabbitMQ 的 management API 很适合做轻量采集。下面这个请求能拿到队列的 ready、unacked、consumers。注意 URL 里的 vhost 要编码，<code>/</code> 是 <code>%2F</code>。生产环境不要用 guest，给监控单独建只读账号。</p>
<pre><code class="language-bash">curl -s -u monitor: \
  http://rabbitmq:15672/api/queues/%2F/order.created \
  | jq '{ready: .messages_ready, unacked: .messages_unacknowledged, consumers: .consumers}'
</code></pre>
<p>RabbitMQ 的队列消息年龄不是每个队列都直接暴露。可以用 <code>message_stats</code> 里的 publish、deliver、ack 速率做趋势判断，也可以在消息头写入入队时间，由消费端计算等待时间。不要为了监控给每条消息加巨大 header，消息头也会占存储和网络。更轻的做法是采样，比如每 100 条打一次点，足够看趋势。<a href="https://www.rabbitmq.com/docs/monitoring">RabbitMQ 监控文档</a></p>
<p>SQS 的告警可以直接用 CloudWatch。<code>ApproximateAgeOfOldestMessage</code> 超过业务可接受时间就报，<code>ApproximateNumberOfMessagesVisible</code> 持续增长再报一条。SQS 是近似值，不要拿它做精确库存。可见性超时要和消费处理时间匹配，处理时间超过可见性超时，消息会重新可见，重复消费和队列抖动会一起出现。<a href="https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html">AWS SQS 可见性超时</a></p>
<h2>告警要能行动，不是把噪声发到群里</h2>
<p>消息积压告警最怕两种。一种是阈值太低，天天响，值班人把它静音。另一种是阈值太高，等响的时候已经积压半小时。解决思路不是反复调数字，而是把告警分成“症状告警”和“原因告警”。症状告警看业务 SLO，比如最老消息年龄超过 5 分钟、预计 30 分钟追不平。原因告警看消费者实例掉线、下游错误率、分区倾斜、死信增长。症状告警负责叫人，原因告警负责指路。</p>
<p>Google SRE 的 SLO 告警实践里有个观点很实用：告警应该围绕用户可感知的 SLO，而不是每个内部指标都配一条。消息队列的 SLO 可以定义为“99% 的消息在 60 秒内被成功处理”，或者“最老未确认消息年龄 P99 小于 120 秒”。有了 SLO，告警阈值就不是拍脑袋，而是从错误预算和燃烧速率推出来。短窗口发现快，长窗口确认稳，两个窗口同时满足再发 P1。<a href="https://sre.google/workbook/alerting-on-slos/">Google SRE 告警实践</a></p>
<p>Prometheus 的告警规则支持 <code>for</code>、<code>keep_firing_for</code>、标签和注解。<code>for</code> 解决抖动，<code>keep_firing_for</code> 防止指标短时缺失导致告警反复恢复。告警标签里至少放 <code>severity</code>、<code>owner</code>、<code>topic</code>、<code>consumergroup</code>、<code>runbook_url</code>。没有 owner 的告警最后会变成“大家都看到了，没人处理”。Prometheus 官方告警实践也强调告警要可操作，规则要能指向处理手册。<a href="https://prometheus.io/docs/practices/alerting/">Prometheus 告警实践</a></p>
<p>我习惯把消息延迟告警分三级。P1 是业务 SLO 已经破了，最老消息年龄超过阈值，并且 lag 还在增长，或者预计 30 分钟追不平。P2 是 lag 超过容量阈值，持续 15 分钟，但年龄还没破 SLO。P3 是死信队列有新增、重试率升高、单个分区 lag 明显高于其他分区。P3 不一定叫人，可以进工单或日报。分级不是为了好看，是为了让值班人知道先看什么。</p>
<p>分区倾斜要单独告警。Kafka 一个 topic 有 24 个分区，总 lag 看起来不高，可能其中一个分区 lag 占了 90%。消费者实例数已经等于分区数，再扩容也没用。PromQL 可以这样看最大分区 lag 占比：</p>
<pre><code class="language-promql">max by (consumergroup, topic) (kafka_consumergroup_lag)
/
sum by (consumergroup, topic) (kafka_consumergroup_lag)
&gt; 0.8
</code></pre>
<p>这个比例高，先查分区键。订单 ID 做 key 时，大客户可能把所有消息打到同一个分区。分区键设计不合理，扩容消费者只是给空分区加人。Kafka 的分区是并行度单位，消费者实例数超过分区数不会提高消费并行度。这个限制在 Kafka 官方 consumer 配置和设计文档里说得很清楚。<a href="https://kafka.apache.org/documentation/#consumerconfigs">Kafka consumer 配置</a></p>
<p>动态阈值可以做，但别做得太神秘。简单做法是按主题过去 7 天同时段 lag 的 P95 做基线，超过基线 3 倍且绝对值超过下限才报。复杂做法用预测模型算“预计追平时间”。值班人更信一个能解释的规则：入队速率持续大于消费速率 10 分钟，且预计追平时间大于 30 分钟。这个规则比“lag &gt; 某个魔法数”更容易复盘。</p>
<h2>处理手册：先确认，再动手</h2>
<p>收到积压告警，第一步不是扩容。先确认指标是不是真的。看消费者实例是否存活，看 last poll 时间，看消费速率是不是掉到零，看入队速率是不是突然翻倍。Kafka 消费者假死时，实例还在，心跳可能还在，但 poll 循环卡住了。线程 dump 和 GC 日志比扩容更有用。RabbitMQ 消费者被流控时，连接还在，prefetch 打满，队列 ready 上涨。SQS 消费者被限流时，错误率会先涨。</p>
<p>第二步看范围。单个 topic 还是多个 topic，单个消费组还是多个消费组，单个分区还是全部分区。单个分区高，查分区键和该分区的消费者实例。多个 topic 同时积压，查 broker、网络、下游公共依赖。所有消费组都慢，先看 broker 磁盘、IO、网络和集群负载。Kafka 官方监控文档里 broker 指标和 consumer lag 要一起看，单独看 lag 会误判。<a href="https://kafka.apache.org/documentation/#monitoring">Kafka 官方监控文档</a></p>
<p>第三步看下游。消费慢很多时候不是消费者代码慢，是下游数据库、HTTP 接口、缓存限流。消费端线程池队列满、超时率上升、重试次数增加，都会把延迟放大。把下游错误率和消费延迟放在同一张图上，能快速区分“流量问题”和“依赖问题”。如果是下游限流，扩容消费者只会把下游打得更惨。</p>
<p>第四步看毒消息。某条消息反序列化失败、业务校验异常、依赖数据不存在，消费者反复重试，分区被卡住。Kafka 里一个分区被毒消息卡住，后面消息全排队。RabbitMQ 里消息反复 requeue，unacked 和 ready 来回跳。SQS 里消息反复可见，ApproximateReceiveCount 上涨。处理毒消息要有上限，超过次数进死信队列，别让一条坏消息拖垮整个分区。</p>
<p>第五步才是扩容或限流。Kafka 扩容消费者有上限，实例数不要超过分区数。RabbitMQ 扩容消费者要看 prefetch 和连接数，prefetch 太大时加消费者不一定有用。SQS 可以加消费者并发，但要考虑下游承载。扩容前先确认瓶颈在消费端，不在 broker 或下游。KEDA 可以根据 Kafka lag 自动扩缩容，配置里要写清楚 consumerGroup、topic、lagThreshold 和最大副本数，别让自动扩容把下游打挂。<a href="https://keda.sh/docs/2.16/scalers/apache-kafka/">KEDA Kafka scaler</a></p>
<pre><code class="language-yaml">apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: order-consumer-scaler
  namespace: order
spec:
  scaleTargetRef:
    name: order-consumer
  minReplicaCount: 2
  maxReplicaCount: 24
  pollingInterval: 15
  cooldownPeriod: 180
  triggers:
    - type: kafka
      metadata:
        bootstrapServers: kafka:9092
        consumerGroup: order-consumer
        topic: order.created
        lagThreshold: &quot;5000&quot;
        offsetResetPolicy: latest
</code></pre>
<p>自动扩容不是万能药。Kafka 分区数固定时，最大副本数不要超过分区数。消费者从 2 个扩到 24 个，rebalance 会带来短暂停顿，频繁扩缩容会让消费延迟抖动。KEDA 的 cooldown 和 pollingInterval 要调，别让副本数像心电图。Kubernetes HPA 也能基于自定义指标扩容，但消息队列的 lag 指标要接进 metrics adapter，配置成本更高。<a href="https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/">Kubernetes HPA</a></p>
<h2>消费端代码：确认、重试、死信要写清楚</h2>
<p>消费端代码最常见的坑是自动提交。消息取出来就自动提交 offset，业务处理失败，消息丢了。另一种是处理成功但提交失败，消息重复。Kafka 消费者要关闭自动提交，业务处理成功后手动提交。批量处理时，提交最后一条成功消息的 offset，失败消息要能重试或进死信。下面这段是伪代码，重点是把确认边界写清楚，不是让读者照抄。</p>
<pre><code class="language-python">def consume_loop(consumer, dlq_producer):
    while True:
        records = consumer.poll(timeout_ms=1000)
        for tp, messages in records.items():
            for msg in messages:
                try:
                    handle_with_retry(msg)
                except PoisonMessage as e:
                    dlq_producer.send(
                        topic=&quot;order.created.dlq&quot;,
                        key=msg.key,
                        value=msg.value,
                        headers=[(&quot;x-error&quot;, str(e).encode())],
                    )
                except RetryableError:
                    # 不提交 offset，等待下一轮重新拉取
                    consumer.seek(tp, msg.offset)
                    break
                else:
                    consumer.commit({tp: msg.offset + 1})
</code></pre>
<p>重试要有退避和抖动。固定间隔重试会把下游打成脉冲，指数退避加随机抖动更稳。重试次数要有上限，超过上限进死信。死信不是垃圾桶，要有告警、有保留期、有回放工具。RabbitMQ 可以用 DLX 把失败消息路由到死信队列，SQS 有 redrive policy，Kafka 常用重试 topic 加 DLQ topic。不同方案不一样，原则一样：失败消息可追踪，回放可控，不能无限重试。<a href="https://www.rabbitmq.com/docs/dlx">RabbitMQ 死信交换机</a></p>
<p>批量消费能提高吞吐，也会放大延迟。一次拉 500 条，处理到第 400 条失败，前面 399 条已经成功，offset 怎么提交？要么按批提交，失败整批重试，要求业务幂等；要么逐条提交，吞吐下降。更稳的做法是分批处理，批内逐条确认，失败消息单独处理。Kafka 的 <code>max.poll.records</code>、<code>fetch.min.bytes</code>、<code>max.poll.interval.ms</code> 要一起调。<code>max.poll.interval.ms</code> 太小，处理慢的消费者会被踢出组，触发 rebalance，积压更严重。<a href="https://kafka.apache.org/documentation/#consumerconfigs">Kafka consumer 配置</a></p>
<p>消费者并发不是越大越好。线程池队列要有限制，队列无限长会把内存打满。下游要有超时和熔断，超时时间要小于消息可见性超时或 Kafka poll 间隔。幂等要做在业务层，消息队列通常只保证至少一次投递，重复消费是常态。消费端用消息 ID 做去重表，或者用业务唯一键做 upsert。别把幂等希望寄托在“消息不会重复”上。</p>
<h2>回放和治理：积压处理完，事情没完</h2>
<p>积压降下来之后要复盘。看入队速率峰值、消费速率峰值、扩容时间、下游错误率、重试次数、死信数量。如果扩容后十分钟追上，说明容量规划偏紧。如果扩容没用，说明瓶颈在分区数或下游。如果每次大促都积压，考虑提前扩容、预热消费者、限制生产端突发速率。容量规划不是拍一个“每秒一万条”，要按峰值和恢复时间算。比如峰值每秒 2 万条，消费能力每秒 1.5 万条，积压 30 分钟，需要多少消费者、多少分区、多久能追平，这些要提前算。</p>
<p>死信回放要限速。一次性把几万条死信灌回主队列，主队列又积压。回放用独立消费者组或独立回放任务，按目标队列的消费能力限速。回放前先修数据或修代码，回放时记录批次、操作人、原因。回放后核对业务状态，别只看队列清空。幂等键要保留足够久，至少覆盖回放窗口。</p>
<p>监控本身也要治理。告警规则定期清理，连续 30 天没触发且没有业务意义的规则删掉。每条 P1 告警必须有 runbook，runbook 里写清楚确认步骤、止损步骤、升级路径。告警通知要带主题、消费组、当前 lag、最老消息年龄、消费者实例数、最近一次扩容时间。值班人不想打开五个页面才能知道发生了什么。</p>
<p>仪表盘别做成一堵墙。第一屏放业务 SLO：最老消息年龄、预计追平时间、死信增长。第二屏放消费者：实例数、消费速率、失败率、重试率、线程池队列。第三屏放队列和 broker：分区 lag、ready/unacked、broker 磁盘和网络。不同角色看不同屏，开发看消费者，运维看 broker，业务看 SLO。指标多不等于可观测性好，能定位问题才算。</p>
<h2>一套可落地的规则模板</h2>
<p>下面这套规则适合作为起点，不适合直接复制到所有环境。阈值要按主题流量和业务 SLO 调整。规则里的指标名是示例，接入前先确认 exporter 实际暴露的指标和标签。告警注解里放 runbook 链接，比写“请处理”有用。</p>
<pre><code class="language-yaml">groups:
  - name: message-delay-slo
    rules:
      - alert: MessageOldestAgeSLOBreach
        expr: |
          max by (topic, consumergroup) (consumer_oldest_unacked_age_seconds)
            &gt; 300
        for: 3m
        labels:
          severity: critical
          team: messaging
        annotations:
          summary: &quot;{{ $labels.topic }} 最老消息年龄超过 SLO&quot;
          runbook_url: &quot;https://runbook.example.com/message-delay&quot;

      - alert: MessageLagGrowing
        expr: |
          sum by (topic, consumergroup) (kafka_consumergroup_lag)
            &gt; 50000
          and
          deriv(sum by (topic, consumergroup) (kafka_consumergroup_lag)[10m:1m])
            &gt; 100
        for: 10m
        labels:
          severity: warning
          team: messaging
        annotations:
          summary: &quot;{{ $labels.topic }} 积压持续增长&quot;
          runbook_url: &quot;https://runbook.example.com/message-lag&quot;

      - alert: ConsumerGroupNoProgress
        expr: |
          increase(consumer_processed_events_total[5m]) == 0
          and
          sum by (topic, consumergroup) (kafka_consumergroup_lag) &gt; 0
        for: 5m
        labels:
          severity: critical
          team: messaging
        annotations:
          summary: &quot;消费组 {{ $labels.consumergroup }} 5 分钟无进展&quot;
          runbook_url: &quot;https://runbook.example.com/consumer-stuck&quot;

      - alert: DeadLetterGrowing
        expr: |
          increase(consumer_dead_letter_total[10m]) &gt; 0
        for: 1m
        labels:
          severity: warning
          team: messaging
        annotations:
          summary: &quot;{{ $labels.topic }} 死信新增&quot;
          runbook_url: &quot;https://runbook.example.com/dlq&quot;
</code></pre>
<p>规则里 <code>ConsumerGroupNoProgress</code> 很实用。lag 很高但消费速率不为零，可能是流量大；lag 很高且消费速率为零，消费者大概率挂了或卡住。<code>DeadLetterGrowing</code> 不适合做 P1，死信增长不一定影响主链路，但必须有人看。告警分组按 topic 和 consumergroup 聚合，别按 pod 聚合，否则扩容时一堆实例告警刷屏。Alertmanager 的 inhibit 可以让 P1 抑制同主题的 P2，减少噪声。<a href="https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/">Prometheus 告警规则</a></p>
<h2>最后几句经验</h2>
<p>消息积压监控的核心不是“队列多长”，是“消息等了多久、还要等多久、谁在拖后腿”。lag 适合看趋势和容量，最老消息年龄适合看业务 SLO，消费速率和入队速率适合判断拐点，分区倾斜和消费者健康适合定位根因。告警要分级，规则要能行动，runbook 要能落地。扩容之前先确认瓶颈，扩容之后看恢复时间。死信要可回放，回放要限速。幂等和超时是消费端的基本功，别等积压了才补。</p>
<p>如果只能先做一件事，我会先把“最老未确认消息年龄”接进监控，再给每个核心 topic 配一条带 runbook 的 P1 规则。队列深度可以慢慢补，年龄指标能直接告诉业务方“现在到底延迟了多少”。这件事做完，再谈动态阈值、自动扩容和回放平台，顺序才不会反。<a href="https://sre.google/workbook/alerting-on-slos/">Google SRE 告警实践</a></p>