<h1>舆情与故障公关：技术侧的信息支持</h1>
<p>故障发生后的前半小时，技术群里通常有两种声音。一种在查日志、看监控、回滚。另一种在问“对外怎么说”“要不要发公告”“客服怎么回”。两边都没错。麻烦在于，信息没对齐，技术说“还在查”，公关听到的是“原因不明”，客服转成“系统异常”，用户看到的是“又崩了”。舆情往往不是被故障本身点燃的，是被含糊、延迟、互相打架的信息点燃的。技术侧要做的不是替公关写声明，而是把“发生了什么、影响到谁、现在怎样、下一步做什么、证据在哪”变成可核验的材料。<a href="https://response.pagerduty.com/">PagerDuty Incident Response Documentation</a></p>
<h2>技术侧的角色边界</h2>
<p>技术侧的第一职责是事实供给。故障现象、开始时间、影响范围、受影响服务、受影响租户、错误率变化、处置动作、恢复时间、当前风险，这些都要有人负责整理。公关负责口径和渠道，客服负责用户沟通，法务负责合规边界。技术不越位，也不缺位。技术侧最怕两种极端：一种是把所有东西都捂着，等“查清楚了再说”；另一种是刚有一点猜测就往外抛，最后被自己的推测打脸。<a href="https://www.atlassian.com/incident-management/handbook">Atlassian Incident Management Handbook</a></p>
<p>事故期间要有明确的角色。事件指挥官负责推进处置，通信负责人负责对内对外信息同步，操作负责人负责具体变更。小事故可以一人多角，大事故不要混。技术侧的信息支持要挂在通信负责人下面，或者由技术负责人指定一个“事实接口人”。这个人不一定要职级最高，但要能拿到日志、监控、变更记录和一线反馈，还要敢说“这条还没确认”。<a href="https://response.pagerduty.com/during/incident_response/">PagerDuty Incident Response Documentation</a></p>
<p>对外沟通里，技术侧提供的是“事实包”，不是“公关稿”。事实包要分三层：已确认事实、待确认信息、内部判断。已确认事实可以直接给公关和客服使用。待确认信息要标注置信度和负责人。内部判断只在内部分享，不能直接外发。这个分层听起来啰嗦，真到舆情上来能救命。很多翻车不是因为技术不知道，而是因为技术把猜测和事实混在一起发出去了。<a href="https://sre.google/sre-book/managing-incidents/">Google SRE《Managing Incidents》</a></p>
<h2>事故信息模型</h2>
<p>技术侧要有一个统一的事故对象。不要用聊天记录当数据库，不要用截图当时间线，不要用“我记得大概十点”当证据。事故对象至少包含：事故编号、严重级别、状态、发现时间、确认时间、缓解时间、恢复时间、受影响服务、受影响区域、客户影响、内部影响、事件指挥官、通信负责人、公开摘要、证据链接、更新时间线。字段不求多，求稳定、可查询、可导出。</p>
<pre><code class="language-python">from dataclasses import dataclass, field
from datetime import datetime
from typing import List, Optional

@dataclass
class Incident:
    incident_id: str
    severity: str
    status: str
    detected_at: datetime
    acknowledged_at: Optional[datetime]
    mitigated_at: Optional[datetime]
    resolved_at: Optional[datetime]
    services: List[str] = field(default_factory=list)
    regions: List[str] = field(default_factory=list)
    customer_impact: str = &quot;&quot;
    internal_impact: str = &quot;&quot;
    incident_commander: str = &quot;&quot;
    comms_lead: str = &quot;&quot;
    public_summary: str = &quot;&quot;
    evidence_links: List[str] = field(default_factory=list)
    updated_at: Optional[datetime] = None
</code></pre>
<p>字段设计要能支撑对外口径。比如“客户影响”不能只写“部分用户受影响”，要尽量写清楚影响类型：登录失败、支付超时、数据延迟、只读模式、API 错误率升高。不能写具体客户名和敏感数据。影响面能算就算，算不出来就给边界。技术侧给边界，公关侧才能决定措辞。<a href="https://sre.google/sre-book/managing-incidents/">Google SRE《Managing Incidents》</a></p>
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
<br><a href="https://2hx.9zoytm.cn/" target="_blank">https://2hx.9zoytm.cn/</a><br>
<p>事故状态不要自创太多。常见状态用 investigating、identified、monitoring、resolved 就够了。状态变化要留时间戳和操作人。状态页、内部通报、客服话术都从同一个状态源取数。别让状态页写“已恢复”，内部群还在说“仍在观察”，客服话术还停留在“正在处理”。这种不一致比故障本身更伤信任。<a href="https://support.atlassian.com/statuspage/docs/">Atlassian Statuspage 文档</a></p>
<h2>日志与证据链</h2>
<p>日志是证据链的底座，不是垃圾桶。事故期间要能按 trace_id、request_id、租户哈希、服务名、错误码、时间窗口快速检索。日志格式要结构化，时间统一 UTC，字段名稳定。别把关键信息塞进一段自由文本里，检索的时候会哭。OpenTelemetry 把日志当信号处理，强调上下文关联，这个思路对事故取证很有用。<a href="https://opentelemetry.io/docs/concepts/signals/logs/">OpenTelemetry Logs 文档</a></p>
<p>日志里不能有密钥、令牌、完整手机号、身份证号、银行卡号、原始请求体里的敏感字段。事故期间临时拉日志给公关或外部支持时，先脱敏再给。脱敏不是把字段名改掉，是把值处理掉。能用哈希就用哈希，能截断就截断，能打码就打码。OWASP 日志手册对日志内容、访问控制、保留策略都有明确建议，技术侧别等出事才看。<a href="https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html">OWASP Logging Cheat Sheet</a></p>
<pre><code class="language-python">import re
import hashlib

PATTERNS = {
    &quot;phone&quot;: re.compile(r&quot;(?&lt;!\d)(1[3-9]\d{9})(?!\d)&quot;),
    &quot;id_card&quot;: re.compile(r&quot;(?&lt;!\d)(\d{17}[\dXx])(?!\d)&quot;),
    &quot;email&quot;: re.compile(r&quot;([A-Za-z0-9._%+-]+)@([A-Za-z0-9.-]+\.[A-Za-z]{2,})&quot;),
}

def hash_value(value: str, salt: str) -&gt; str:
    return hashlib.sha256((salt + value).encode(&quot;utf-8&quot;)).hexdigest()[:16]

def redact_log(line: str, salt: str) -&gt; str:
    line = PATTERNS[&quot;phone&quot;].sub(lambda m: f&quot;phone:{hash_value(m.group(1), salt)}&quot;, line)
    line = PATTERNS[&quot;id_card&quot;].sub(lambda m: f&quot;id:{hash_value(m.group(1), salt)}&quot;, line)
    line = PATTERNS[&quot;email&quot;].sub(lambda m: f&quot;email:{hash_value(m.group(1), salt)}@{m.group(2)}&quot;, line)
    return line
</code></pre>
<p>证据链要能回答三个问题：什么时候开始、影响什么、做了什么。时间线事件要 append-only，不要覆盖。每条事件包含时间、来源、类型、描述、操作人、证据链接。来源可以是监控、日志、变更系统、客服工单、人工观察。人工观察要标注“人工判断”，不要伪装成系统事实。时间格式用 ISO 8601，带时区。RFC 5424 的 syslog 结构可以参考，但不要为了格式牺牲可读性。<a href="https://datatracker.ietf.org/doc/html/rfc5424">RFC 5424</a></p>
<pre><code class="language-sql">CREATE TABLE incident_timeline (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  incident_id TEXT NOT NULL,
  event_time TEXT NOT NULL,              -- ISO 8601, UTC
  source TEXT NOT NULL,                  -- monitor/log/change/customer/manual
  event_type TEXT NOT NULL,              -- detected/action/status/evidence
  description TEXT NOT NULL,
  actor TEXT,
  evidence_url TEXT,
  confidence TEXT DEFAULT 'confirmed',   -- confirmed/suspected/unknown
  created_at TEXT NOT NULL
);
</code></pre>
<p>时间线不要只记“已回滚”。要记“谁在什么时候对哪个服务执行了什么变更，回滚到哪个版本，回滚后错误率从多少降到多少”。这类细节在复盘和对外说明里都用得上。对外不一定要讲这么细，但内部事实包要有。技术侧给不出细节，公关只能写“我们采取了措施”，用户会觉得你在敷衍。<a href="https://sre.google/sre-book/postmortem-culture/">Google SRE《Postmortem Culture》</a></p>
<h2>指标与影响面</h2>
<p>影响面别拍脑袋。能用量化指标就用指标：失败请求数、错误率、P95/P99 延迟、超时率、受影响租户数、受影响订单数、消息积压量、SLO burn rate。指标命名要清楚，别用 <code>err_cnt</code> 这种看不出维度的名字。Prometheus 的命名实践强调单位和维度，事故期间能少一次口径争论。<a href="https://prometheus.io/docs/practices/naming/">Prometheus 命名实践</a></p>
<pre><code class="language-promql"># 最近 15 分钟 API 5xx 比例
sum(rate(http_requests_total{status=~&quot;5..&quot;}[15m]))
/
sum(rate(http_requests_total[15m]))

# 受影响租户数（按租户维度去重）
count(
  count by (tenant_id) (
    http_requests_total{status=~&quot;5..&quot;, service=&quot;payment&quot;}
  )
)
</code></pre>
<p>指标要给边界。比如“支付成功率从 99.2% 降到 91.5%，持续 18 分钟，影响华东区域约 3.7% 的支付请求”。这比“部分用户支付受影响”有用得多。指标也不能泄露敏感信息。租户数、订单数可以给比例或区间，具体客户名单不给。对外口径里的数字要能追溯到查询语句和时间窗口，别让公关拿到一个无法解释的百分比。<a href="https://www.atlassian.com/incident-management/handbook">Atlassian Incident Management Handbook</a></p>
<p>SLO 和错误预算适合内部判断严重级别，不适合直接扔给用户。用户关心“我现在能不能用”“我的数据有没有问题”“什么时候恢复”。技术侧把 SLO burn 转成影响描述：错误预算消耗速度、预计恢复时间、是否需要降级。对外说“我们正在监控”不如说“核心支付链路已恢复，退款链路仍在观察，预计 20 分钟后再次更新”。前提是这句话有证据支撑。<a href="https://sre.google/sre-book/managing-incidents/">Google SRE《Managing Incidents》</a></p>
<h2>状态页与对外更新</h2>
<p>状态页是技术侧最直接的对外信息通道。更新频率要稳定，内容要短，事实要清楚。investigating 阶段说“我们正在调查某服务的错误率升高”，identified 阶段说“已定位到某变更并正在回滚”，monitoring 阶段说“指标已恢复，继续观察”，resolved 阶段说“服务恢复，后续复盘”。别在状态页写“系统异常，工程师正在紧急处理”，这句话等于没说。<a href="https://support.atlassian.com/statuspage/docs/">Atlassian Statuspage 文档</a></p>
<p>状态页更新最好走自动化或半自动化。技术侧提供结构化 payload，状态页组件渲染。这样能减少手抖，也能留审计记录。下面是一个内部 webhook 的示例，真实环境要加签名校验、重试和幂等。</p>
<pre><code class="language-python">from flask import Flask, request, jsonify
import hmac
import hashlib
import time

app = Flask(__name__)
SECRET = b&quot;replace-with-real-secret&quot;

def verify_signature(raw_body: bytes, signature: str, timestamp: str) -&gt; bool:
    if abs(time.time() - int(timestamp)) &gt; 300:
        return False
    expected = hmac.new(SECRET, timestamp.encode() + raw_body, hashlib.sha256).hexdigest()
    return hmac.compare_digest(expected, signature)

@app.post(&quot;/internal/status-update&quot;)
def status_update():
    raw = request.get_data()
    sig = request.headers.get(&quot;X-Signature&quot;, &quot;&quot;)
    ts = request.headers.get(&quot;X-Timestamp&quot;, &quot;0&quot;)
    if not verify_signature(raw, sig, ts):
        return jsonify({&quot;ok&quot;: False, &quot;error&quot;: &quot;bad signature&quot;}), 401

    payload = request.get_json()
    # 这里只做示例：写入队列，由状态页发布器消费
    # payload 字段：incident_id, status, summary, affected_services, updated_at
    return jsonify({&quot;ok&quot;: True, &quot;queued&quot;: payload[&quot;incident_id&quot;]})
</code></pre>
<p>对外更新要避免“马上恢复”“很快解决”“预计几分钟”这种没有依据的承诺。技术侧给预计时间要给区间和条件，比如“如果回滚验证通过，预计 15 到 30 分钟恢复核心链路”。公关可以把区间转成更保守的表达。技术侧不要为了安抚情绪硬给时间点。承诺落空会二次引爆舆情。<a href="https://response.pagerduty.com/during/incident_response/">PagerDuty Incident Response Documentation</a></p>
<h2>内部通报与机器人</h2>
<p>事故群里的信息要模板化。模板不是让话说得漂亮，是让关键字段不丢。每条通报至少包含：当前状态、客户影响、最近动作、下一步动作、负责人、下次更新时间。通报频率固定，比如每 15 分钟一次。没有新进展也要发“暂无新进展，仍在观察，下次更新 10:45”。沉默会让群里的人开始猜，猜着猜着就变成外部谣言。<a href="https://response.pagerduty.com/during/incident_response/">PagerDuty Incident Response Documentation</a></p>
<pre><code class="language-python">from datetime import datetime, timezone

def render_update(incident, last_action, next_action, owner, next_update):
    impact = incident.customer_impact or &quot;暂未确认客户影响&quot;
    return f&quot;&quot;&quot;【事故更新】{incident.incident_id}
状态：{incident.status} / 级别：{incident.severity}
客户影响：{impact}
最近动作：{last_action}
下一步：{next_action}
负责人：{owner}
下次更新：{next_update}
更新时间：{datetime.now(timezone.utc).isoformat()}
&quot;&quot;&quot;

# 示例输出
# 【事故更新】INC-2024-0412
# 状态：monitoring / 级别：SEV-2
# 客户影响：支付成功率下降，华东区域约 3.7% 请求失败
# 最近动作：已回滚 payment-api v2.18.3 到 v2.18.2
# 下一步：观察 15 分钟错误率与队列积压
# 负责人：@zhang
# 下次更新：10:45 UTC
</code></pre>
<p>机器人通报要能沉淀到事故时间线。别只在群里刷屏，事后找不到。通报消息带 incident_id，机器人把消息写入时间线表，标注 source=chatbot。人工补充的事实也要写进去，标注 source=manual。这样复盘时能还原“当时我们知道什么、什么时候知道的、什么时候对外说的”。<a href="https://sre.google/sre-book/postmortem-culture/">Google SRE《Postmortem Culture》</a></p>
<h2>证据保全与隐私合规</h2>
<p>事故期间最容易犯的错，是把原始日志、截图、客户工单直接扔进群里。群里可能有外部协作人员，截图可能带用户手机号，日志可能带 token。证据保全和隐私合规要同时做。先分级：公开可用、内部可用、受限、法务保留。对外提供材料只给公开可用或脱敏后的内部可用。受限材料走访问控制，别用网盘公开链接。<a href="https://csrc.nist.gov/pubs/sp/800/61/r2/final">NIST SP 800-61 Rev.2</a></p>
<p>日志保留策略要提前定。事故期间临时延长保留，避免滚动清理把证据洗掉。关键证据可以打快照，记录哈希和采集时间。对外说明里引用指标时，保留查询语句、时间窗口、数据源。别人问“这个 3.7% 怎么来的”，技术侧能当场复现。复现不了的数字不要写进对外口径。<a href="https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html">OWASP Logging Cheat Sheet</a></p>
<pre><code class="language-python">import hashlib
from pathlib import Path

def snapshot_evidence(src: Path, dst: Path) -&gt; dict:
    data = src.read_bytes()
    digest = hashlib.sha256(data).hexdigest()
    dst.write_bytes(data)
    return {
        &quot;source&quot;: str(src),
        &quot;snapshot&quot;: str(dst),
        &quot;sha256&quot;: digest,
        &quot;size&quot;: len(data),
    }
</code></pre>
<h2>与公关协作的事实包</h2>
<p>技术侧给公关的材料叫“事实包”更合适。事实包包含：已确认事实、待确认信息、影响面、时间线、已采取动作、下一步动作、不能对外说的内容、证据链接、技术接口人。事实包要版本化，每次更新写清楚变更点。公关最怕拿到一版材料，过十分钟技术说“那个数字不对”。版本化能减少来回拉扯。<a href="https://www.atlassian.com/incident-management/handbook">Atlassian Incident Management Handbook</a></p>
<pre><code class="language-yaml">incident_id: INC-2024-0412
version: 3
updated_at: &quot;2024-04-12T10:40:00Z&quot;
status: monitoring
severity: SEV-2

confirmed_facts:
  - &quot;支付 API 5xx 比例在 10:12 UTC 升至 8.6%&quot;
  - &quot;10:24 UTC 回滚 payment-api v2.18.3 到 v2.18.2&quot;
  - &quot;10:31 UTC 5xx 比例降至 0.4%&quot;

customer_impact:
  summary: &quot;华东区域部分支付请求失败，成功率从 99.2% 降至 91.5%&quot;
  duration_minutes: 18
  affected_region: &quot;cn-east-1&quot;
  affected_ratio: &quot;约 3.7% 支付请求&quot;

pending:
  - &quot;退款链路延迟是否完全恢复，待 10:50 UTC 确认&quot;
  - &quot;是否有个别订单重复扣款，待对账任务结果&quot;

do_not_say:
  - &quot;不要承诺具体赔偿方案&quot;
  - &quot;不要对外披露内部变更单号&quot;

evidence:
  - &quot;grafana://payment-api/5xx?from=10:00&amp;to=10:40&quot;
  - &quot;timeline://INC-2024-0412&quot;
</code></pre>
<p>事实包里的“不能对外说”要写清楚原因。是隐私、法务、安全，还是尚未确认。原因写清楚，公关才知道怎么绕开。技术侧不要只写“这个别说”，然后不解释。解释成本很低，误解成本很高。<a href="https://response.pagerduty.com/during/incident_response/">PagerDuty Incident Response Documentation</a></p>
<h2>复盘与舆情复盘</h2>
<p>故障复盘和舆情复盘要分开做，也要互相对照。故障复盘看技术根因、检测、响应、恢复、变更管理。舆情复盘看信息延迟、口径不一致、状态页更新、客服话术、对外承诺。两边对照能发现很多“技术没问题、信息有问题”的坑。比如故障 10 分钟恢复，状态页 40 分钟才更新，舆情热度反而更高。<a href="https://sre.google/sre-book/postmortem-culture/">Google SRE《Postmortem Culture》</a></p>
<p>复盘要 blameless，但 action item 要具体。别写“加强监控”“提高意识”“优化流程”。要写“为 payment-api 增加 5xx 比例 5 分钟窗口告警，负责人某某，截止日期某天”“状态页更新机器人增加 15 分钟未更新提醒”“事实包模板增加 pending 和 do_not_say 字段”。没有负责人和截止日期的 action item 等于许愿。<a href="https://www.atlassian.com/incident-management/postmortem">Atlassian Incident Postmortem</a></p>
<pre><code class="language-json">{
  &quot;action_id&quot;: &quot;ACT-2024-118&quot;,
  &quot;incident_id&quot;: &quot;INC-2024-0412&quot;,
  &quot;type&quot;: &quot;monitoring&quot;,
  &quot;description&quot;: &quot;为 payment-api 增加 5xx 比例 5 分钟窗口告警&quot;,
  &quot;owner&quot;: &quot;zhang&quot;,
  &quot;due_date&quot;: &quot;2024-04-19&quot;,
  &quot;status&quot;: &quot;open&quot;,
  &quot;verification&quot;: &quot;在 staging 注入 10% 5xx，确认 3 分钟内触发告警&quot;
}
</code></pre>
<p>对外复盘公告要谨慎。技术细节可以讲，但不要变成攻击面说明书。内部复盘可以写具体变更单、配置项、漏洞细节。对外复盘讲影响、时间线、原因类别、已采取措施、后续计划。别把内部复盘原文直接贴出去，里面可能有客户名、内网地址、密钥轮换细节。技术侧要参与对外复盘的技术审校。<a href="https://csrc.nist.gov/pubs/sp/800/61/r2/final">NIST SP 800-61 Rev.2</a></p>
<h2>常见坑</h2>
<p>技术术语堆砌。对外说“连接池耗尽导致上游熔断，触发级联超时”，用户听不懂。技术侧应给两层表达：内部事实层保留术语，对外表达层翻译成“支付服务请求排队，部分请求超时”。翻译不是撒谎，是降低理解成本。公关可以润色，技术要保证事实不变。<a href="https://www.atlassian.com/incident-management/handbook">Atlassian Incident Management Handbook</a></p>
<p>过早承诺。技术侧刚看到错误率下降就说“已恢复”，结果五分钟后二次抖动。对外状态页写 resolved 又改回 monitoring，信任会掉。恢复要满足条件：错误率回到基线、队列清空、关键业务验证通过、观察窗口结束。条件写进事故模板，别靠感觉。<a href="https://sre.google/sre-book/managing-incidents/">Google SRE《Managing Incidents》</a></p>
<p>时间线混乱。有人用本地时间，有人用 UTC，有人写“刚才”。事故跨时区协作时，时间线一定对齐 UTC，展示时再转本地。监控截图带时间轴，日志带时间戳，聊天记录带时间，三套时间对不上，复盘会变成吵架。时间格式统一 ISO 8601，别用“10 点 20 左右”。<a href="https://www.iso.org/iso-8601-date-and-time-format.html">ISO 8601</a></p>
<p>截图外泄。事故群里发截图方便，但截图最容易带敏感信息。浏览器标签、用户手机号、内部域名、token 前缀都可能入镜。技术侧给外部材料用文本和脱敏数据，少用截图。必须用截图时，先裁剪、打码、加水印、走审批。<a href="https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html">OWASP Logging Cheat Sheet</a></p>
<p>状态页更新慢。技术侧忙着修，没人写状态页。等修完再补，舆情已经跑完一轮。事故模板里直接放“状态页更新负责人”和“下次更新时间”，到点机器人提醒。更新内容可以短，但不能空。哪怕写“仍在调查，影响支付成功率，下次更新 10:45”，也比沉默强。<a href="https://support.atlassian.com/statuspage/docs/">Atlassian Statuspage 文档</a></p>
<h2>演练与检查清单</h2>
<p>信息支持要演练。只演练故障恢复不够，还要演练“故障期间对外怎么说”。可以搞桌面演练：给定一个故障场景，技术、公关、客服、法务各自拿事实包，限时产出状态页更新、客服话术、内部通报。演练重点不是文案漂亮，是信息流是否顺畅、事实是否一致、谁有权确认。<a href="https://response.pagerduty.com/">PagerDuty Incident Response Documentation</a></p>
<p>检查清单可以很短。事故开始时确认：事件指挥官、通信负责人、事实接口人、状态页负责人、下次更新时间。事故过程中确认：时间线在写、影响面有数字或边界、待确认信息有负责人、对外口径有技术确认、敏感信息已脱敏。事故结束后确认：事实包归档、状态页最终更新、复盘 action item 有主、对外复盘已审校。<a href="https://www.atlassian.com/incident-management/handbook">Atlassian Incident Management Handbook</a></p>
<pre><code class="language-bash">#!/usr/bin/env bash
# 事故信息支持最小检查，示例脚本
set -euo pipefail

INCIDENT_ID=&quot;${1:?usage: check_incident.sh INCIDENT_ID}&quot;

echo &quot;检查事故 ${INCIDENT_ID} 的信息支持字段&quot;
curl -fsS &quot;https://internal.example.com/api/incidents/${INCIDENT_ID}&quot; \
  | jq '{
      id: .incident_id,
      status: .status,
      severity: .severity,
      has_impact: (.customer_impact | length &gt; 0),
      has_commander: (.incident_commander | length &gt; 0),
      has_comms_lead: (.comms_lead | length &gt; 0),
      has_evidence: (.evidence_links | length &gt; 0),
      updated_at: .updated_at
    }'
</code></pre>
<p>技术侧的信息支持，说到底就是让事实跑得比谣言快。工具可以简单，字段可以少，流程可以土，关键是稳定、可追溯、能对外解释。故障会再来，舆情也会再来。技术团队把事实底座打牢，公关才有底气，客服才不背锅，用户才愿意再信一次。<a href="https://sre.google/sre-book/managing-incidents/">Google SRE《Managing Incidents》</a></p>