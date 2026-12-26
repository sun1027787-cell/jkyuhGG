<h1>K8s 事件监控：Pod 重启与调度失败，别等用户先喊</h1>
<p>Pod 又在重启，用户先发现，监控后知道。这种事在 K8s 集群里很常见。<code>kubectl get pods</code> 看到 <code>Running</code>，不代表服务正常。容器可能刚被 OOMKilled，可能探针失败被 kubelet 杀掉，可能镜像拉取失败卡在 <code>ImagePullBackOff</code>。另一种情况更隐蔽：Pod 一直是 <code>Pending</code>，调度器没找到合适节点，事件里写着 <code>FailedScheduling</code>，但应用侧只会表现为副本数不够、容量上不去。</p>
<p>这篇文章聊两件事：Pod 重启怎么监控，调度失败怎么监控。重点不在“装一个 Prometheus 就完事”，而在事件、指标、日志三条线怎么配合，告警怎么不吵，排障时怎么快速定位。文章里会给 PromQL、告警规则、事件采集示例，也会说清楚哪些坑容易踩。</p>
<h2>先分清：Pod 重启和调度失败不是一类问题</h2>
<p>Pod 重启和调度失败经常被放在同一个“Pod 异常”面板里，实际处理路径完全不同。重启是 Pod 已经调度到节点，容器在运行阶段退出或被杀死。调度失败是 Pod 还没落到节点，卡在调度阶段。一个要找容器退出原因、节点压力、探针配置，一个要找资源请求、节点亲和性、污点容忍、PVC、配额和调度器状态。</p>
<p>重启还要再拆一层：容器重启和 Pod 重建。容器重启发生在同一个 Pod 内，<code>restartCount</code> 会增加，Pod 名字不变。Pod 重建是 Deployment、StatefulSet、Job 控制器创建了新 Pod，名字变了，旧 Pod 的指标序列消失，新 Pod 的 <code>restartCount</code> 从零开始。只看 <code>kube_pod_container_status_restarts_total</code>，会漏掉“Pod 被频繁重建但每次都没重启”的情况。Pod 生命周期里，容器重启策略、Pod phase、容器状态是分开的，监控要把这些状态拆开看。<a href="https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/">Kubernetes 官方文档：Pod Lifecycle</a></p>
<p>调度失败也有假阳性。新 Pod 刚创建时短暂 <code>Pending</code> 很正常，镜像拉取、卷挂载、CNI 初始化也会让 Pod 处于 <code>Pending</code>。真正要抓的是 <code>PodScheduled=False</code>，并且 reason 是 <code>Unschedulable</code>，事件里能看到 <code>FailedScheduling</code>。调度器把 Pod 放进队列、过滤节点、打分、绑定，任何一步失败都可能留下事件。调度器行为和调度约束的细节，官方文档写得比较清楚。<a href="https://kubernetes.io/docs/concepts/scheduling-eviction/kube-scheduler/">Kubernetes 官方文档：kube-scheduler</a> <a href="https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/">Kubernetes 官方文档：Assigning Pods to Nodes</a></p>
<h2>Events 是短命数据，不能当审计日志用</h2>
<p>Kubernetes Events 是集群里发生事情的记录。控制器、kubelet、scheduler、kube-proxy 都会写事件。Event 对象里有 <code>reason</code>、<code>message</code>、<code>type</code>、<code>involvedObject</code>、<code>count</code>、<code>firstTimestamp</code>、<code>lastTimestamp</code>。同一个原因重复发生，Event 会聚合，<code>count</code> 增加，<code>lastTimestamp</code> 更新。这个设计适合看“最近发生了什么”，不适合长期保存。Event 默认保留时间受 kube-apiserver 的 <code>--event-ttl</code> 控制，常见默认是 1 小时。集群里事件量大时，etcd 里的事件也会被清理。把告警完全建立在 <code>kubectl get events</code> 上，晚上出问题，早上再看，事件已经没了。<a href="https://kubernetes.io/docs/reference/kubernetes-api/cluster-resources/event-v1/">Kubernetes API 参考：Event v1</a> <a href="https://kubernetes.io/docs/reference/using-api/api-concepts/#events">Kubernetes API Concepts：Events</a></p>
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
<br><a href="https://3ie.4xieoy.cn/" target="_blank">https://3ie.4xieoy.cn/</a><br>
<p>事件采集要做持久化。常见做法是部署 event-exporter，把 Events 写到 stdout、Kafka、Elasticsearch、Loki 或其他 sink。event-exporter 监听 apiserver 的 Event 流，按规则过滤，再转发。生产环境里不要把所有 Normal 事件都打成告警，Events 量很大，Deployment 扩缩容、探针成功、卷挂载成功都会产生事件。采集层做过滤，存储层做保留，查询层做聚合。event-exporter 的项目和配置说明在这里。<a href="https://github.com/kubernetes/event-exporter">kubernetes/event-exporter</a></p>
<p>事件字段里最容易忽略的是 <code>involvedObject</code>。一个 <code>FailedScheduling</code> 事件可能挂在 Pod 上，也可能和 ReplicaSet、Node 有关。告警里要带 <code>namespace</code>、<code>pod</code>、<code>reason</code>、<code>message</code>，最好再带 <code>node</code>。没有这些维度，值班同学只看到“调度失败 3 次”，还得回去翻 Pod 名字。事件消息里经常包含调度器给出的原因，比如 <code>0/12 nodes are available: 3 Insufficient cpu, 4 node(s) had untolerated taint</code>。这类 message 对排障很有价值，但不要直接拿整段 message 做告警分组键，消息里的数字和节点名会变，容易造成告警风暴。</p>
<h2>监控架构：指标看趋势，事件看原因，日志看现场</h2>
<p>一套能落地的 K8s 事件监控，通常有三层。指标层用 kube-state-metrics 暴露对象状态，Prometheus 抓取，Alertmanager 告警。事件层用 event-exporter 或自建 watcher 把 Events 送到日志/事件存储。现场层用容器日志、节点日志、apiserver 审计日志、kube-scheduler 日志补齐上下文。三层不是互相替代。kube-state-metrics 能告诉你“这个 Pod 重启了 3 次”，Event 能告诉你“原因是 OOMKilled”，容器日志能告诉你“哪段代码吃掉了内存”。<a href="https://github.com/kubernetes/kube-state-metrics/tree/main/docs">kube-state-metrics 文档</a></p>
<p>kube-state-metrics 不是事件源。它定期 list/watch Kubernetes 对象，把对象状态转成 Prometheus 指标。它适合看 Pod phase、容器等待原因、终止原因、重启次数、节点条件、Deployment 副本状态。它不适合保存每一条 Event。Prometheus 的抓取间隔决定了指标精度，短命事件可能落在两次抓取之间。调度失败如果只持续几秒，指标可能看不到，Event 能看到。反过来，Event 没有长期趋势，指标能看“过去 7 天重启率”。Prometheus 告警规则和抓取配置的写法，官方文档有完整说明。<a href="https://prometheus.io/docs/prometheus/latest/configuration/configuration/">Prometheus 文档：Configuration</a> <a href="https://prometheus.io/docs/practices/alerting/">Prometheus 文档：Alerting</a></p>
<p>Grafana 适合做面板和告警路由，但不要把所有逻辑塞进面板。面板是给人看的，告警规则是给系统执行的。告警规则里要有 <code>for</code>，要有分组，要有抑制。Pod 重启告警按 workload 聚合，调度失败告警按 namespace 和 reason 聚合。Grafana 告警文档里对告警规则、联系点、通知策略有说明，团队用 Grafana Alerting 的话可以对照落地。<a href="https://grafana.com/docs/grafana/latest/alerting/">Grafana 文档：Alerting</a></p>
<h2>重启监控：别只看 restartCount</h2>
<p><code>kube_pod_container_status_restarts_total</code> 是容器重启计数器。它是 counter，Pod 删除后序列消失，新 Pod 从零开始。直接查 <code>restarts_total &gt; 3</code> 很粗糙，重启次数会随时间累积，老 Pod 永远在告警。更合理的是看增量：过去 10 分钟、30 分钟、1 小时增加了多少次。PromQL 用 <code>increase()</code>，不要用 <code>rate()</code> 再乘时间，容易在短窗口里抖动。</p>
<pre><code class="language-promql"># 过去 10 分钟每个容器的重启增量
sum by (namespace, pod, container) (
  increase(kube_pod_container_status_restarts_total[10m])
) &gt; 0
</code></pre>
<p>这个查询能看到“谁在重启”。告警规则里再按 workload 聚合，避免一个 Deployment 下多个 Pod 同时重启产生几十条告警。Deployment 的 workload 标签不一定在 Pod 指标上，可以用 <code>kube_pod_owner</code> 关联 owner。实际环境里标签规范不统一，最稳妥的方式是给 Pod 打上 <code>app.kubernetes.io/name</code>、<code>team</code>、<code>env</code> 这类标签，kube-state-metrics 会把 Pod labels 带进指标。</p>
<pre><code class="language-promql"># 按 namespace 和 app 聚合 30 分钟重启增量
sum by (namespace, app) (
  increase(kube_pod_container_status_restarts_total[30m])
) &gt; 5
</code></pre>
<p><code>restartCount</code> 高不等于服务不可用。一个 Pod 重启后恢复，可能只是偶发 OOM；一个 Pod 持续 CrashLoopBackOff，才是大问题。监控要同时看“重启增量”和“当前等待原因”。<code>kube_pod_container_status_waiting_reason</code> 能暴露 <code>CrashLoopBackOff</code>、<code>ImagePullBackOff</code>、<code>ErrImagePull</code>、<code>CreateContainerConfigError</code> 等状态。这个指标是当前状态，不是计数器，适合加 <code>for</code> 持续时间。</p>
<pre><code class="language-promql"># 当前处于 CrashLoopBackOff 的容器
kube_pod_container_status_waiting_reason{reason=&quot;CrashLoopBackOff&quot;} == 1
</code></pre>
<pre><code class="language-promql"># 当前处于镜像拉取失败的容器
kube_pod_container_status_waiting_reason{reason=~&quot;ImagePullBackOff|ErrImagePull&quot;} == 1
</code></pre>
<p>OOMKilled 要看终止原因。<code>kube_pod_container_status_last_terminated_reason</code> 记录容器上一次终止原因，<code>reason=&quot;OOMKilled&quot;</code> 很常见。这个指标在容器重启后仍然保留上一次终止原因，所以它适合做“最近是否发生过 OOM”的判断，不适合直接当“正在 OOM”的告警。更稳的写法是结合重启增量：过去 15 分钟有重启，并且 last terminated reason 是 OOMKilled。</p>
<pre><code class="language-promql">(
  sum by (namespace, pod, container) (
    increase(kube_pod_container_status_restarts_total[15m])
  ) &gt; 0
)
and on (namespace, pod, container)
(
  kube_pod_container_status_last_terminated_reason{reason=&quot;OOMKilled&quot;} == 1
)
</code></pre>
<p>探针失败导致的重启，指标里不一定直接写 “LivenessProbeFailed”。容器会被 kubelet 杀死，终止原因可能是 <code>Error</code> 或 <code>Completed</code>，Event 里会出现 <code>Unhealthy</code>、<code>Killing</code>。这类问题要看事件和容器日志。<code>kubectl describe pod</code> 的 Events 区域能看到最近事件，<code>kubectl get events --field-selector involvedObject.name=&lt;pod&gt;</code> 可以按 Pod 查。官方排障文档里对 <code>describe pod</code>、容器日志、事件检查有步骤说明。<a href="https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/">Kubernetes 官方文档：Debug Pods</a></p>
<pre><code class="language-bash">kubectl describe pod -n prod api-7d9c8f6b5-abcde
kubectl get events -n prod \
  --field-selector involvedObject.name=api-7d9c8f6b5-abcde \
  --sort-by=.lastTimestamp
kubectl logs -n prod api-7d9c8f6b5-abcde --previous
</code></pre>
<p><code>--previous</code> 很关键。容器重启后，当前容器日志是新的，崩溃前的日志要用 <code>--previous</code> 看。很多“重启原因不明”的问题，最后都落在上一个容器的 stderr 里。</p>
<h2>调度失败监控：抓 PodScheduled=False，不要抓所有 Pending</h2>
<p>调度失败的核心信号是 Pod 的 <code>PodScheduled</code> condition 为 <code>False</code>，reason 为 <code>Unschedulable</code>。kube-state-metrics 暴露 <code>kube_pod_status_scheduled</code>，带 <code>condition</code> 标签。查询时匹配 <code>condition=&quot;false&quot;</code>。再结合 Pod phase 是 <code>Pending</code>，能过滤掉已经运行但 condition 数据异常的噪音。</p>
<pre><code class="language-promql"># 调度失败的 Pod
kube_pod_status_phase{phase=&quot;Pending&quot;} == 1
and on (namespace, pod)
kube_pod_status_scheduled{condition=&quot;false&quot;} == 1
</code></pre>
<p>这个查询会返回所有调度失败的 Pod。告警不能一有就发。新 Pod 创建后几秒内可能还没调度，加 <code>for: 5m</code> 或 <code>10m</code>。不同业务对启动时间容忍度不同，在线服务 5 分钟没调度就该告警，离线 Job 可以 15 分钟。告警分组按 <code>namespace</code> 和 <code>reason</code> 做，不要把 <code>pod</code> 放进分组键，否则一次节点资源不足可能触发几十条。</p>
<pre><code class="language-promql"># 按 namespace 聚合调度失败 Pod 数
count by (namespace) (
  kube_pod_status_phase{phase=&quot;Pending&quot;} == 1
  and on (namespace, pod)
  kube_pod_status_scheduled{condition=&quot;false&quot;} == 1
)
</code></pre>
<p>调度失败原因要看 Event。<code>FailedScheduling</code> 事件的 message 通常包含调度器过滤结果。常见原因有几类：资源不足，<code>Insufficient cpu</code>、<code>Insufficient memory</code>；节点亲和性或选择器不匹配，<code>node(s) didn't match Pod's node affinity/selector</code>；污点不容忍，<code>node(s) had untolerated taint</code>；PVC 没绑定或拓扑不匹配，<code>pod has unbound immediate PersistentVolumeClaims</code>；拓扑分布约束不满足，<code>node(s) didn't match pod topology spread constraints</code>；优先级和抢占没有合适节点；节点达到最大 Pod 数。调度约束的官方说明覆盖了这些维度。<a href="https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/">Kubernetes 官方文档：Assigning Pods to Nodes</a></p>
<pre><code class="language-bash"># 最近 30 分钟的 FailedScheduling 事件
kubectl get events -A \
  --field-selector reason=FailedScheduling \
  --sort-by=.lastTimestamp

# 看某个 namespace 的调度失败事件
kubectl get events -n prod \
  --field-selector reason=FailedScheduling \
  --sort-by=.lastTimestamp
</code></pre>
<p><code>kubectl get events</code> 的 field selector 支持 <code>reason</code>、<code>type</code>、<code>involvedObject.name</code>、<code>involvedObject.kind</code> 等字段。临时排障够用，生产告警不要依赖它。Event TTL 短，apiserver 重启或事件清理后，历史就没了。需要长期保留时，event-exporter 把 <code>FailedScheduling</code> 事件打到日志平台，按 <code>reason</code> 和 <code>involvedObject.name</code> 建索引。</p>
<h2>事件采集示例：写一个小 watcher，比“全靠 describe”靠谱</h2>
<p>很多团队一开始没有 event-exporter，排障靠 <code>kubectl describe</code>。人可以这么干，告警系统不行。下面这个 Python 示例用 Kubernetes Python client watch Events，只保留 <code>FailedScheduling</code> 和容器重启相关事件，输出 JSON 到 stdout。生产环境要加断线重连、去重、限流、字段裁剪。这里给的是最小可运行骨架。</p>
<pre><code class="language-python">from kubernetes import client, config, watch
import json
import time

config.load_incluster_config()  # 集群内运行
v1 = client.CoreV1Api()

REASONS = {
    &quot;FailedScheduling&quot;,
    &quot;CrashLoopBackOff&quot;,
    &quot;OOMKilled&quot;,
    &quot;Unhealthy&quot;,
    &quot;Killing&quot;,
    &quot;Evicted&quot;,
    &quot;BackOff&quot;,
}

def main():
    w = watch.Watch()
    while True:
        try:
            for event in w.stream(
                v1.list_event_for_all_namespaces,
                timeout_seconds=300,
                field_selector=&quot;type=Warning&quot;,
            ):
                obj = event[&quot;object&quot;]
                reason = obj.reason or &quot;&quot;
                if reason not in REASONS:
                    continue
                payload = {
                    &quot;namespace&quot;: obj.metadata.namespace,
                    &quot;name&quot;: obj.metadata.name,
                    &quot;reason&quot;: reason,
                    &quot;message&quot;: obj.message,
                    &quot;count&quot;: obj.count,
                    &quot;firstTimestamp&quot;: obj.first_timestamp.isoformat() if obj.first_timestamp else None,
                    &quot;lastTimestamp&quot;: obj.last_timestamp.isoformat() if obj.last_timestamp else None,
                    &quot;involvedObject&quot;: {
                        &quot;kind&quot;: obj.involved_object.kind,
                        &quot;name&quot;: obj.involved_object.name,
                        &quot;namespace&quot;: obj.involved_object.namespace,
                    },
                }
                print(json.dumps(payload, ensure_ascii=False), flush=True)
        except Exception as e:
            print(json.dumps({&quot;error&quot;: str(e)}), flush=True)
            time.sleep(5)

if __name__ == &quot;__main__&quot;:
    main()
</code></pre>
<p>这个 watcher 只抓 Warning 事件。Normal 事件里也有有用信息，比如 <code>Scheduled</code>、<code>Pulled</code>、<code>Created</code>，但不适合直接告警。采集层可以把 Warning 全量落盘，查询层按 reason 过滤。事件消息里包含 <code>count</code> 和 <code>lastTimestamp</code>，做告警时按 <code>involvedObject.name</code> 去重，避免同一个 Pod 的重复事件刷屏。</p>
<h2>告警规则：重启和调度失败要分开写</h2>
<p>告警规则不要把所有异常塞进一个大表达式。Pod 重启和调度失败的处理人、处理时限、抑制关系不同。重启告警通常发给业务 owner，调度失败告警发给平台/资源 owner。告警规则里带 runbook 链接，值班同学点开就能看到排查步骤。</p>
<pre><code class="language-yaml">apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: k8s-pod-restart-scheduling
  namespace: monitoring
spec:
  groups:
    - name: k8s.pod.restart
      rules:
        - alert: KubePodContainerRestartHigh
          expr: |
            sum by (namespace, pod, container) (
              increase(kube_pod_container_status_restarts_total[15m])
            ) &gt; 2
          for: 5m
          labels:
            severity: warning
            team: app
          annotations:
            summary: &quot;Pod 容器频繁重启&quot;
            description: &quot;{{ $labels.namespace }}/{{ $labels.pod }} 容器 {{ $labels.container }} 15 分钟重启超过 2 次&quot;
            runbook_url: &quot;https://runbook.example.com/k8s/pod-restart&quot;

        - alert: KubePodCrashLoopBackOff
          expr: |
            kube_pod_container_status_waiting_reason{reason=&quot;CrashLoopBackOff&quot;} == 1
          for: 10m
          labels:
            severity: critical
            team: app
          annotations:
            summary: &quot;Pod 处于 CrashLoopBackOff&quot;
            description: &quot;{{ $labels.namespace }}/{{ $labels.pod }} 容器 {{ $labels.container }} 持续 CrashLoopBackOff&quot;
            runbook_url: &quot;https://runbook.example.com/k8s/crashloop&quot;

    - name: k8s.pod.scheduling
      rules:
        - alert: KubePodUnschedulable
          expr: |
            count by (namespace) (
              kube_pod_status_phase{phase=&quot;Pending&quot;} == 1
              and on (namespace, pod)
              kube_pod_status_scheduled{condition=&quot;false&quot;} == 1
            ) &gt; 0
          for: 10m
          labels:
            severity: warning
            team: platform
          annotations:
            summary: &quot;存在调度失败的 Pod&quot;
            description: &quot;namespace {{ $labels.namespace }} 有 Pod 持续无法调度，检查 FailedScheduling 事件&quot;
            runbook_url: &quot;https://runbook.example.com/k8s/scheduling&quot;
</code></pre>
<p><code>for</code> 的值不要拍脑袋。CrashLoopBackOff 的 <code>for</code> 太短会误报，容器刚失败正在退避，可能 10 秒后又起来。调度失败 <code>for</code> 太短会抓到正常创建过程中的 Pending。告警阈值要和业务 SLO 对齐。核心支付服务 5 分钟没调度就该打电话，离线报表任务 30 分钟没调度可能只是集群忙。</p>
<p>告警分组和抑制也要配。一个节点 NotReady，可能导致大量 Pod 重启和调度失败。节点级告警触发时，抑制同节点 Pod 的重启告警，避免风暴。Alertmanager 的 inhibition 规则可以按 <code>node</code>、<code>namespace</code> 标签匹配。Prometheus 告警实践文档里对告警质量、分组、抑制有建议。<a href="https://prometheus.io/docs/practices/alerting/">Prometheus 文档：Alerting</a></p>
<h2>排障路径：先看事件，再看状态，最后看日志</h2>
<p>Pod 重启排障，顺序可以固定。先看 <code>kubectl describe pod</code> 的 Events，确认最近一次重启原因。看 <code>Last State</code> 里的 <code>Reason</code> 和 <code>Exit Code</code>。<code>OOMKilled</code> 查内存 limit 和实际使用，<code>Error</code> 查应用日志，<code>Completed</code> 查启动命令是否正常退出。再看 <code>kubectl logs --previous</code>。最后看节点条件，<code>MemoryPressure</code>、<code>DiskPressure</code>、<code>PIDPressure</code> 是否异常。节点压力导致的驱逐，Event 里会有 <code>Evicted</code>，Pod 状态里能看到 reason。节点条件可以用 <code>kube_node_status_condition</code> 监控。</p>
<pre><code class="language-promql"># 节点内存压力
kube_node_status_condition{condition=&quot;MemoryPressure&quot;,status=&quot;true&quot;} == 1

# 节点磁盘压力
kube_node_status_condition{condition=&quot;DiskPressure&quot;,status=&quot;true&quot;} == 1
</code></pre>
<p>调度失败排障，先看 <code>FailedScheduling</code> 事件 message。资源不足就看 namespace 的 ResourceQuota、LimitRange、Pod requests 和节点 allocatable。亲和性不匹配就看 Pod 的 <code>nodeSelector</code>、<code>affinity</code>、节点 labels。污点问题看 <code>kubectl describe node</code> 的 Taints 和 Pod tolerations。PVC 问题看 PVC 状态、StorageClass、volumeBindingMode、节点拓扑。拓扑分布约束问题看 <code>topologySpreadConstraints</code> 和节点 zone。优先级问题看 PriorityClass 和抢占事件。kube-scheduler 日志和指标能补调度器视角，但大多数问题在 Pod 事件和节点描述里已经有答案。</p>
<pre><code class="language-bash">kubectl describe pod -n prod &lt;pod&gt; | sed -n '/Events/,$p'
kubectl describe node &lt;node&gt; | sed -n '/Taints/,/Unschedulable/p'
kubectl get pvc -n prod
kubectl get resourcequota -n prod
kubectl get priorityclass
</code></pre>
<p>调度器日志不要全量开 debug。生产环境 kube-scheduler 日志量大，默认级别够用。需要定位调度器内部决策时，临时提高 verbosity，抓完再降回去。Kubernetes 的指标参考里列出了组件指标，kube-scheduler 的调度尝试、队列、缓存相关指标可以用来判断调度器是否健康。<a href="https://kubernetes.io/docs/reference/instrumentation/metrics/">Kubernetes 文档：Metrics Reference</a></p>
<h2>事件监控的噪音控制</h2>
<p>Events 最大的问题是吵。Deployment 滚动更新时，大量 Pod 创建、调度、拉镜像、探针成功，Normal 事件一堆。Warning 事件里也有重复，比如同一个 Pod 连续 <code>BackOff</code>，Event 的 <code>count</code> 一直涨。采集层按 reason 过滤，存储层按 namespace 和 workload 聚合，告警层加 <code>for</code> 和分组。三件事做完，噪音会少很多。</p>
<p>不要对单条 Event 做即时告警。Event 是“发生过”，不是“持续异常”。<code>FailedScheduling</code> 出现一次，可能是调度器重试前的正常失败；持续 10 分钟才是问题。<code>CrashLoopBackOff</code> 出现一次，可能是容器第一次启动失败；持续 10 分钟才值得叫醒人。把 Event 当成指标的一个维度，用时间窗口聚合，比直接对 Event 流做告警稳。</p>
<p>事件存储保留时间要按排障需求定。7 天适合大多数业务排障，30 天适合复盘和审计。保留太久成本高，事件量大的集群一天能产生几百万条。存储前裁剪字段，保留 <code>namespace</code>、<code>pod</code>、<code>node</code>、<code>reason</code>、<code>message</code>、<code>count</code>、<code>firstTimestamp</code>、<code>lastTimestamp</code>、<code>involvedObject</code>，丢掉大段无关字段。日志平台按 reason 建索引，查询 <code>FailedScheduling</code> 和 <code>CrashLoopBackOff</code> 会快很多。</p>
<h2>落地清单：从“能看到”到“能处理”</h2>
<p>第一版监控不用追求大而全。先把 kube-state-metrics 部署好，确认 Prometheus 能抓到 <code>kube_pod_container_status_restarts_total</code>、<code>kube_pod_container_status_waiting_reason</code>、<code>kube_pod_status_scheduled</code>、<code>kube_pod_status_phase</code>。再写两条告警：容器 15 分钟重启超过阈值，Pod 调度失败持续 10 分钟。告警里带 runbook，值班同学知道先看什么。</p>
<p>第二版补事件采集。部署 event-exporter 或自建 watcher，把 Warning 事件送到日志平台。抓 <code>FailedScheduling</code>、<code>CrashLoopBackOff</code>、<code>OOMKilled</code>、<code>Evicted</code>、<code>Unhealthy</code>、<code>BackOff</code>。事件和指标做关联，告警里带 Pod 名和 namespace，点开能跳到事件查询。事件查询按 <code>involvedObject.name</code> 和 <code>reason</code> 过滤，不要只按 message 搜。</p>
<p>第三版做降噪和路由。重启告警按 workload 聚合，调度失败告警按 namespace 和 reason 聚合。节点级故障抑制 Pod 级告警。核心业务和非核心业务用不同阈值。告警通知分给业务 owner 和平台 owner，避免所有告警都发给同一个人。每周看一次告警统计，关掉长期不处理的规则，调整误报阈值。</p>
<p>第四版做容量和调度健康度。调度失败不只是“Pod 坏了”，也可能是集群容量不够。监控节点 allocatable、requests 总量、Pending Pod 数、调度器队列长度、抢占次数。资源水位到 80% 时提前扩容，比 Pod 调度失败后再处理更主动。节点条件、DaemonSet 状态、CNI 状态也要纳入。K8s 的监控指标很多，先抓和 Pod 重启、调度失败直接相关的，再逐步扩展。</p>
<h2>最后一句</h2>
<p>Pod 重启和调度失败，一个是运行期问题，一个是调度期问题。事件负责告诉你原因，指标负责告诉你趋势，日志负责告诉你现场。三样都有，告警才不会变成“Pod 异常，请查”。三样缺一样，值班同学就得靠 <code>kubectl describe</code> 碰运气。监控的目标不是把所有事件都发出来，而是让真正需要处理的那几条，在正确的时间，带着正确的上下文，落到正确的人手里。</p>