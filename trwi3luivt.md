<h1>小程序测试要点：宿主环境与分包加载</h1>
<p>小程序上线后最容易翻车的两个地方，一个是它跑在别人的 App 里，另一个是它的代码要拆开下载。前者叫宿主环境，后者叫分包加载。这两块在开发阶段几乎看不出来，开发者工具里一切正常，真机、低版本、弱网、跨平台一上就露馅。下面把这两块拆开聊，讲测试时具体该看什么，配上能直接抄的代码。</p>
<h2>一、宿主环境：小程序不是跑在浏览器里</h2>
<p>很多人测小程序习惯用开发者工具，工具里点一遍没报错就认为没事。开发者工具模拟的是工具自己的运行环境，跟真机上的宿主 App 差别不小。微信小程序的逻辑层跑在 JSCore 或 V8 里，视图层是 WebView 或者 Skyline 渲染引擎，原生组件由客户端直接绘制。这三个部分任何一个出差异，表现就是白屏、卡顿、样式错乱、组件点不动。测试要做的第一件事，是把&quot;工具正常&quot;这个假设扔掉。</p>
<p>宿主 App 本身有版本。微信 iOS、Android、Windows、Mac 各自发版节奏不同，基础库版本也随之不同。基础库是宿主提供给小程序的 API 和能力集合，版本差异直接决定某个 API 存不存在。官方文档里每个 API 都标了最低基础库版本，测试排期时要按产品实际用户的基础库分布来定最低支持版本，不是拍脑袋写个 2.0.0 就完事。<a href="https://developers.weixin.qq.com/miniprogram/dev/framework/client-lib/">微信开放文档：基础库</a></p>
<p>基础库版本测试要做成矩阵。至少分三档：最低支持版本、次新版本、当前最新。最低版本上跑一遍主流程，看有没有 API 报 undefined、有没有样式失效、有没有组件不渲染。次新版本验证兼容逻辑是否生效。最新版本验证有没有被新行为打破。三档都要跑主流程和支付、登录、表单提交这类高价值路径。用户的基础库分布可以从后台的版本分布里拿到，别凭感觉选档位。</p>
<p>版本判断不要只靠字符串比较。社区里常见的写法是拿 <code>wx.getSystemInfoSync().SDKVersion</code> 做 <code>parseInt</code> 比较，遇到 &quot;2.10.0&quot; 和 &quot;2.9.0&quot; 就出错，parseInt 会把 2.10 变成 2.1。正确做法是按点切分逐段比，或者直接用 <code>wx.canIUse</code> 探测具体 API。</p>
<pre><code class="language-js">// 版本比较，别用 parseInt
function compareVersion(v1, v2) {
  const a = v1.split('.').map(Number)
  const b = v2.split('.').map(Number)
  const len = Math.max(a.length, b.length)
  for (let i = 0; i &lt; len; i++) {
    const x = a[i] || 0
    const y = b[i] || 0
    if (x &gt; y) return 1
    if (x &lt; y) return -1
  }
  return 0
}

const sdk = wx.getSystemInfoSync().SDKVersion
if (compareVersion(sdk, '2.10.0') &gt;= 0) {
  // 使用新 API
} else {
  // 降级
}
</code></pre>
<p><code>wx.canIUse</code> 是官方提供的探测接口，能查 API、组件、属性、回调。返回值是布尔，适合做特性开关。测试要点在这里：降级分支必须被真正执行过。很多团队写了 <code>if (wx.canIUse('xxx'))</code> 的 else 分支，但测试环境永远走不到。可以临时改基础库版本、用云真机指定低版本、或者在代码里加开关强制走降级路径，跑一遍确认 else 里没有写错的变量名和路径。<a href="https://developers.weixin.qq.com/miniprogram/dev/api/base/wx.canIUse.html">微信开放文档：wx.canIUse</a></p>
<pre><code class="language-js">// 特性探测，比版本号判断更精确
if (wx.canIUse('getSystemInfoSync.return.safeArea')) {
  const { safeArea } = wx.getSystemInfoSync()
  // 使用安全区
} else {
  // 老版本兜底
}

// 组件与属性探测
const canUseSkyline = wx.canIUse('button.open-type.share')
</code></pre>
<p>JS 引擎差异是另一个坑。Android 微信早期用 JSCore，后来部分场景切到 V8，iOS 用 JSCore，部分版本用 V8 或自研引擎。不同引擎对 ES 语法支持不一样，可选链、空值合并、BigInt、正则后行断言这些在低版本引擎上可能直接抛语法错误。Babel 转译要覆盖老引擎，测试要在最低基础库的真机上验证构建产物能不能跑起来，别只看编译日志。语法错误在小程序里表现很隐蔽，它可能不报红，而是页面白屏、控制台一行 SyntaxError。安卓低端机上尤其常见。打包后用反编译或者 sourcemap 检查一下有没有残留高版本语法，真机上开 vConsole 看第一屏有没有报错，成本很低。</p>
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
<br><a href="https://4d6.3oynmd.cn/" target="_blank">https://4d6.3oynmd.cn/</a><br>
<p>视图层和逻辑层通信靠 <code>setData</code>。数据要序列化跨线程传，数据量越大越慢。测试要点：一次 setData 的数据体积、调用频率、是否传了不必要的字段。官方建议单次 setData 不超过 1MB，实际业务里更严格，长列表要用分页或者局部更新。测试时用开发者工具的 Performance 面板或者真机帧率看板，看长列表滚动时有没有掉帧。数据里带了函数、undefined、循环引用会直接报错，序列化失败在工具里有时被吞掉，真机上就是空白。<a href="https://developers.weixin.qq.com/miniprogram/dev/framework/performance/tips.html">微信开放文档：运行时性能</a></p>
<p>Skyline 渲染引擎是微信较新的渲染方案，跟 WebView 渲染在样式支持、组件行为上有差异。用了 Skyline 的项目，测试要覆盖 Skyline 和 WebView 两种渲染模式，重点看 flex 布局、层级、动画、滚动容器。官方文档里有 Skyline 的兼容说明，哪些 CSS 不支持、哪些组件行为变了，测之前先过一遍。切换渲染模式的方式是改 app.json 的 <code>renderer</code> 字段，测试环境可以配两份配置分别验证。</p>
<p>原生组件是最容易出层级问题的东西。map、video、canvas、textarea 这些由客户端原生绘制，层级天然高于 WebView 里的普通元素。以前的做法是用 cover-view 盖上去，现在同层渲染解决了一部分。测试要覆盖弹窗、下拉框、自定义导航栏压住原生组件的场景，看看会不会穿模。同层渲染不是所有宿主、所有版本都支持，要确认目标基础库版本上该组件是否已支持同层，不支持时降级方案是否生效。map 组件的同层渲染在某些安卓机型上仍然有偏差，video 的全屏、画中画交互也要测。<a href="https://developers.weixin.qq.com/miniprogram/dev/component/native-component.html">微信开放文档：原生组件说明</a></p>
<p>系统能力权限是宿主差异的重灾区。相机、相册、麦克风、定位、蓝牙、剪贴板、通讯录，每个都要授权。不同系统弹窗文案、授权流程、拒绝后再次请求的行为都不一样。iOS 拒绝后要引导去设置页手动开，Android 有&quot;不再询问&quot;选项，部分厂商 ROM 还会二次弹窗。测试要覆盖首次授权、拒绝、拒绝后再次请求、去设置页开启后返回、权限被系统回收这几种路径。权限被回收很常见，用户长时间不用的 App，系统会回收运行时权限；小程序在前台时权限也可能被其他 App 或系统设置改掉。测试方法：授权后切到系统设置关掉权限，再切回小程序，看有没有做运行时检测和重新引导。只依赖首次授权的代码，这里会直接失败。</p>
<pre><code class="language-js">// 运行时权限检测
wx.getSetting({
  success(res) {
    const scope = 'scope.userLocation'
    if (res.authSetting[scope] === false) {
      // 用户之前拒绝过，引导去设置页
      wx.showModal({
        title: '需要定位权限',
        content: '请在设置中开启定位权限',
        success(r) {
          if (r.confirm) wx.openSetting()
        }
      })
    } else if (res.authSetting[scope] === undefined) {
      // 从未授权，正常请求
      wx.authorize({ scope })
    }
  }
})
</code></pre>
<p>屏幕适配要覆盖的维度：屏幕尺寸、刘海和挖孔、安全区、字体大小、深色模式、横屏。安全区用 <code>env(safe-area-inset-bottom)</code> 做底部适配，自定义 tabBar 和底部按钮必须测。字体大小是很多人忽略的，用户在系统里调大字体，小程序的 rem 或者 px 布局可能被撑破，按钮文字被截断、单行变两行、固定高度容器溢出。深色模式要测跟随系统、强制浅色、强制深色三种状态下的颜色对比度，图片反色、文字看不清、弹窗背景错位都是常见问题。<a href="https://developers.weixin.qq.com/miniprogram/dev/framework/ability/resizable.html">微信开放文档：安全区域</a> <a href="https://developers.weixin.qq.com/miniprogram/dev/framework/ability/darkmode.html">微信开放文档：深色模式</a></p>
<pre><code class="language-css">/* 安全区适配 */
.footer-bar {
  padding-bottom: env(safe-area-inset-bottom);
  padding-bottom: constant(safe-area-inset-bottom); /* iOS &lt; 11.2 */
}
</code></pre>
<pre><code class="language-js">// 深色模式监听
wx.getSystemInfo({
  success(res) {
    // res.theme: 'light' | 'dark'
    this.setData({ theme: res.theme })
  }
})
wx.onThemeChange((res) =&gt; {
  this.setData({ theme: res.theme })
})
</code></pre>
<p>前后台切换和生命周期。<code>onShow</code>、<code>onHide</code>、<code>onUnload</code> 的触发顺序在不同宿主上不完全一致，页面栈超过 10 层时的行为、<code>navigateTo</code> 失败、<code>redirectTo</code> 后的返回、tabBar 切换后的页面状态保持，这些都要测。还有一类场景是 App 被系统杀掉后冷启动恢复，小程序会重新走一遍启动流程，之前缓存的状态不一定还在。宿主 App 被杀或者小程序被切到后台很久，回来时可能触发重新加载。测试要模拟：切后台 5 分钟、切后台 30 分钟、锁屏后解锁、接电话后返回。重点看表单数据有没有丢、页面栈有没有恢复、登录态有没有失效、支付流程有没有中断在半路。</p>
<p>弱网和超时。宿主环境对网络请求有超时控制，微信默认请求超时时间可以在 app.json 的 <code>networkTimeout</code> 里配。测试要用弱网工具模拟 2G、3G、丢包、高延迟，看接口超时后的提示、重试逻辑、loading 有没有卡死。分包加载本身也受网络影响，这个后面会讲。弱网测试别只在 WiFi 下开飞行模式再关掉，那种场景太理想，真实的是带宽被压到几十 KB、丢包率 10% 以上、DNS 慢解析。</p>
<pre><code class="language-json">{
  &quot;networkTimeout&quot;: {
    &quot;request&quot;: 10000,
    &quot;downloadFile&quot;: 10000,
    &quot;uploadFile&quot;: 10000
  }
}
</code></pre>
<p>跨端一致性。同一套代码发到微信、支付宝、抖音、百度，宿主 API 名字和行为都不一样。测试不能只看微信。至少要列出目标平台，每个平台跑主流程。代码里的条件编译要测到每个分支，别让某个平台的专属逻辑从来没执行过。Taro、Uni-app 这类跨端框架的编译产物也要在目标平台真机上验证，框架的 polyfill 不是万能的。</p>
<p>云真机是解决宿主矩阵的实用手段。微信官方有真机调试，第三方有云真机平台可以按机型、系统版本、基础库版本组合跑。测试排期紧张时，优先覆盖低端安卓机、最新 iOS、最低基础库版本这三个角。低端机看性能和内存，最新 iOS 看系统能力，最低库看兼容。</p>
<p>宿主环境的测试清单可以整理成几条：最低基础库版本下主流程是否可用；所有 <code>wx.canIUse</code> 分支是否都执行过；原生组件在弹窗和自定义导航下的层级是否正确；所有权限的拒绝和回收路径是否处理；安全区、字体缩放、深色模式是否适配；切后台、锁屏、来电返回后状态是否完整；弱网下请求超时和 loading 是否正确；多个宿主平台的 API 差异是否封装统一。</p>
<h2>二、分包加载：代码拆开下载之后</h2>
<p>小程序有包体积限制，主包默认 2MB，超过了要拆分包。分包机制本身不复杂，麻烦的是拆完之后代码的依赖关系变了，加载时机变了，出错的方式也变了。测试分包，核心是验证三件事：该加载的加载到了，不该依赖的没依赖，加载失败有兜底。</p>
<p>先说清概念。主包在启动时下载，包含 app.js、app.json、公共资源。分包在跳转到对应页面时才下载。独立分包可以不依赖主包单独运行。分包预下载是在进入某个页面时提前下载另一个分包。分包异步化是把分包里的代码当异步模块引用。四种形态对应不同的测试重点，混在一起测容易漏。<a href="https://developers.weixin.qq.com/miniprogram/dev/framework/subpackages/basic.html">微信开放文档：分包加载</a></p>
<p>体积限制是硬约束。微信主包 2MB，整个小程序所有分包加主包不超过 20MB，单个分包 2MB，具体数值以官方最新文档为准，平台历史上调整过多次。支付宝、抖音、百度的限制不一样，跨端项目要按最严的那个算。测试要做的第一件事是把构建产物拿出来，统计主包大小、每个分包大小、总大小，看有没有超。构建工具的包分析功能能看清楚每个文件占多少，微信开发者工具的&quot;代码依赖分析&quot;还能看重复打包。</p>
<p>主包体积容易被悄悄撑大。图片放主包、公共组件放主包、第三方库放主包，每加一次没人注意，某天构建就报超限。测试要在 CI 里加体积检查，超过阈值直接失败。还要看有没有把只在一个分包用的资源放进主包，那就失去拆分的意义了。反过来，公共资源放进分包，多个分包都要用，就会出现重复打包，总包体积反而变大。</p>
<pre><code class="language-bash"># 构建产物体积检查，接到 CI 里
du -sh dist/main
for d in dist/subpackages/*; do du -sh &quot;$d&quot;; done
du -sh dist
</code></pre>
<p>分包配置测试。app.json 里 <code>subpackages</code> 的 <code>root</code>、<code>pages</code> 写错，分包就加载不到。常见错误：root 结尾多写斜杠、pages 路径没写相对 root、页面文件没放进对应目录、tabBar 页面配到了分包里。测试要逐个打开每个分包页面，确认能正常跳转和渲染。用自动化脚本遍历 pages 列表访问一遍，是最省事的检查。</p>
<pre><code class="language-json">{
  &quot;pages&quot;: [
    &quot;pages/index/index&quot;,
    &quot;pages/login/login&quot;
  ],
  &quot;subpackages&quot;: [
    {
      &quot;root&quot;: &quot;packageA&quot;,
      &quot;pages&quot;: [
        &quot;pages/cat/cat&quot;,
        &quot;pages/dog/dog&quot;
      ]
    },
    {
      &quot;root&quot;: &quot;packageB&quot;,
      &quot;pages&quot;: [
        &quot;pages/apple/apple&quot;,
        &quot;pages/banana/banana&quot;
      ]
    }
  ],
  &quot;preloadRule&quot;: {
    &quot;pages/index/index&quot;: {
      &quot;network&quot;: &quot;all&quot;,
      &quot;packages&quot;: [&quot;packageA&quot;]
    }
  }
}
</code></pre>
<p>分包之间的引用限制必须验证。普通分包不能互相引用，分包不能引用主包的私有 JS，主包不能引用分包。这些在编译期可能不报错，运行时才炸。测试要看代码评审和构建产物，确认没有跨分包 require。分包异步化可以打破部分限制，但用法有讲究，不是所有引用方式都支持。<a href="https://developers.weixin.qq.com/miniprogram/dev/framework/subpackages/async.html">微信开放文档：分包异步化</a></p>
<p>主包引用分包代码是明确禁止的。有些人为了省事，把工具函数放分包，主包页面去 require，本地开发没问题，真机上分包没下载就报错。测试要检查主包页面和主包 JS 里有没有引用分包路径的 require。构建工具一般有分析，没配的话手动 grep 一下。</p>
<pre><code class="language-bash"># 粗略检查主包是否引用分包
grep -rn &quot;require(.*packageA&quot; dist/main/ || echo &quot;clean&quot;
</code></pre>
<p>独立分包的规则更严格。独立分包不能依赖主包，不能使用主包的组件、插件、JS 文件，app.js 也不会执行。测试独立分包时要把主包当成不存在，看它能不能独立跑起来。常见问题：独立分包页面用了主包里的登录态、用了主包的自定义组件、用了 app 上的 globalData，全都会失败。独立分包的入口必须是页面，不能是 tabBar 页，tabBar 必须在主包。独立分包的页面如果被分享、扫码、小程序码直达，要测冷启动直接进独立分包的场景。这时主包没加载，独立分包的 App 实例是单独创建的，<code>getApp()</code> 拿到的对象和主包里的不是同一个，全局状态要重新初始化。<a href="https://developers.weixin.qq.com/miniprogram/dev/framework/subpackages/independent.html">微信开放文档：独立分包</a></p>
<pre><code class="language-js">// 独立分包里 getApp() 拿到的是独立实例
// 不要假设 app.globalData 已经有主包初始化的值
const app = getApp()
const token = app.globalData?.token || wx.getStorageSync('token')
if (!token) {
  // 独立分包要能自己走登录流程
}
</code></pre>
<p>分包预下载。<code>preloadRule</code> 里配置进入某个页面时预下载哪些分包，可以配 <code>network</code> 为 <code>wifi</code> 或 <code>all</code>，也可以配 <code>packages</code> 列表。测试要点：预下载触发时机准不准、只在指定网络下触发、预下载失败会不会影响主流程、预下载的分包大小有没有超过限制、同一个分包被多个规则配置时的行为。预下载是优化，失败了不该让用户看到错误。预下载的时机跟页面生命周期有关，进入配置的页面后异步下载，不会阻塞当前页面渲染。测试要验证弱网下预下载会不会拖慢当前页面、会不会占满带宽导致当前页面接口变慢。还有预下载的分包如果正好在下载中被跳转使用，会不会重复下载或者等待。<a href="https://developers.weixin.qq.com/miniprogram/dev/framework/subpackages/preload.html">微信开放文档：分包预下载</a></p>
<pre><code class="language-js">// 预下载不能依赖成功，跳转时仍要处理失败
wx.navigateTo({
  url: '/packageA/pages/cat/cat',
  fail(err) {
    console.error('分包跳转失败', err)
    wx.showToast({ title: '页面加载失败，请重试', icon: 'none' })
    // 兜底回首页或重试
  }
})
</code></pre>
<p>分包异步化。这是解决分包间引用问题的机制。用 <code>require.async</code> 跨分包异步引用 JS，用 <code>componentPlaceholder</code> 占位组件异步加载分包里的自定义组件。测试要点：占位组件在加载中的表现、加载失败的表现、异步模块 resolve 前调用会不会报错、同一个异步模块被多次引用时的缓存行为。占位组件不能是空壳，加载中要有骨架或者 loading，否则用户看到一块空白。异步模块的 reject 要处理，网络断掉时模块永远不 resolve 的情况也要考虑。</p>
<pre><code class="language-js">// 跨分包异步引用 JS
require.async('../packageB/utils/format.js')
  .then((format) =&gt; {
    this.setData({ price: format.money(1234) })
  })
  .catch((err) =&gt; {
    console.error('异步模块加载失败', err)
    this.setData({ price: '--' })
  })
</code></pre>
<pre><code class="language-json">{
  &quot;componentPlaceholder&quot;: {
    &quot;custom-chart&quot;: &quot;view&quot;
  }
}
</code></pre>
<p>分包页面的冷启动直达是高频出问题的地方。用户从分享卡片、扫码、小程序码、聊天记录里点开一个分包页面，这时主包还没加载完，整个启动流程跟平时不一样。测试要覆盖：分包页面作为启动页、分享进入分包页、扫码进入分包页、从另一个小程序跳转进入分包页。看有没有白屏、有没有登录态丢失、有没有返回不了首页。冷启动直达分包页时，主包的业务初始化逻辑可能还没执行，页面里的接口请求、埋点、登录检查要能自己兜住。</p>
<p>分包页面的返回路径。从分包页 <code>navigateBack</code> 回到上一个页面，如果上一个页面在主包，路径要通。如果分包页是启动页，没有上一页，返回按钮会退出小程序，交互上要有兜底，比如回到首页。<code>redirectTo</code>、<code>reLaunch</code>、<code>switchTab</code> 到分包页的行为也要分别测。<code>switchTab</code> 只能跳 tabBar 页，tabBar 页必须在主包，所以 <code>switchTab</code> 到分包页本身就是配置错误。</p>
<p>tabBar 页面必须在主包。这是硬规则，配置了就会报错。还有一种情况是自定义 tabBar 用了分包里的组件，这就要看异步化处理了。测试 tabBar 切换时的状态保持、tabBar 图标加载、tabBar 页面里再跳分包页再返回，都要走一遍。自定义 tabBar 的图标如果放在分包，主包启动时加载不到，会显示空白格。</p>
<p>分包加载失败的处理。网络差、CDN 异常、分包文件被篡改、版本更新导致分包路径变化，都会让分包下载失败。测试要模拟这些情况。表现可能是页面白屏、跳转失败、控制台报 subpackage load fail。代码里要有失败回调、重试按钮、降级到主包页面的逻辑。真机上可以在开发者工具的&quot;调试&quot;里切到断网，或者用抓包工具把分包请求拦掉，验证失败路径。</p>
<pre><code class="language-js">// 跳转失败重试
function navigateToSubpage(url, retry = 1) {
  wx.navigateTo({
    url,
    fail(err) {
      if (retry &gt; 0) {
        setTimeout(() =&gt; navigateToSubpage(url, retry - 1), 1000)
      } else {
        wx.showModal({
          title: '加载失败',
          content: '网络异常，请稍后重试',
          showCancel: false,
          success: () =&gt; wx.reLaunch({ url: '/pages/index/index' })
        })
      }
    }
  })
}
</code></pre>
<p>版本更新和分包缓存。小程序有新版本时，客户端会异步下载新版本包，下次冷启动生效。如果用户正在用旧版本，分包路径可能跟新版本不一致。测试要覆盖：发版后旧的缓存包还在用、分包更新后页面能不能正常打开、强更和静默更新的行为。这块跟宿主版本、缓存策略都有关。发版后立刻用旧版本打开的测试很关键，常见问题是新旧分包混用导致资源 404。</p>
<p>分包和资源路径。图片、音频、字体放在分包目录里，引用路径要用相对路径或者绝对路径，用错会 404。分包里的 wxss 引用图片、组件引用分包资源，都要在真机上验证。开发者工具有时候能容错，真机不行。字体文件的跨域、base64 体积、字体在安卓上的渲染差异也要看。</p>
<p>分包和插件、云开发、分包间共享代码。插件本身也占体积，插件和分包的关系要理清。多个分包共享的代码应该放主包，放主包又会撑大主包，这是常见的权衡点。测试要关注共享代码放的位置对不对、有没有重复打包。云开发的云函数不占包体积，但云开发 SDK 占，SDK 放主包还是分包要考虑首屏。</p>
<p>分包的监控。线上要有分包加载失败率、加载耗时、预下载成功率这些指标。埋点放在分包下载的开始和结束、跳转失败的回调里。测试要验证埋点上报正常，别让监控本身成了问题。分包加载耗时的基线要建立，发版后对比，突然变慢说明有问题。</p>
<p>分包测试清单可以整理成几条：主包、分包、总包体积是否超标；每个分包页面能否从主包正确跳转；有没有跨分包引用和主包引用分包；独立分包的冷启动直达和全局状态初始化；预下载的触发时机、网络条件、失败处理；冷启动直达分包页的登录态和初始化；分包加载失败的重试和降级；发版后旧版本打开新分包的兼容；分包内资源路径在真机上是否正确；分包加载的埋点和监控是否上报。</p>
<h2>三、把两块结合起来看的测试策略</h2>
<p>宿主环境和分包加载会互相放大问题。低版本宿主可能不支持分包异步化，分包预下载在弱网下失败，独立分包在低版本上行为不同。测试要交叉覆盖：最低基础库版本 + 分包场景，弱网 + 分包预下载，独立分包 + 冷启动直达。单点测试都过，组合起来炸，这是分包项目最常见的线上问题形态。</p>
<p>自动化能覆盖一部分。<code>miniprogram-automator</code> 可以控制小程序，遍历页面、点击、断言。适合做页面可达性检查、分包页面遍历、基础流程冒烟。性能、权限、原生组件这些还是要人工真机。自动化脚本要能按基础库版本切换，不然只能在工具环境跑，价值打折。</p>
<pre><code class="language-js">const automator = require('miniprogram-automator')

;(async () =&gt; {
  const miniProgram = await automator.launch({
    projectPath: '/path/to/project',
    cliPath: '/Applications/wechatwebdevtools.app/Contents/MacOS/cli'
  })
  const page = await miniProgram.reLaunch('/pages/index/index')
  // 遍历分包页面
  for (const p of ['/packageA/pages/cat/cat', '/packageB/pages/apple/apple']) {
    try {
      await miniProgram.navigateTo(p)
      const cur = await miniProgram.currentPage()
      console.log('OK', cur.path)
    } catch (e) {
      console.error('FAIL', p, e.message)
    }
  }
  await miniProgram.close()
})()
</code></pre>
<p>发布前的检查清单，两条主线各留一份，再留一份交叉项。宿主这块看版本矩阵、权限路径、原生组件层级、安全区和深色模式、弱网、跨端。分包这块看体积、引用关系、独立分包、预下载、冷启动直达、失败兜底、监控。交叉项看低版本加分包、弱网加预下载、独立分包加直达。清单不是写给领导看的，是给发版前的那个人逐条打勾的，每条后面最好挂一个负责人和验证环境。</p>
<p>小程序测试的难点不在功能本身，在环境。宿主环境是别人给的，分包是自家拆的，两边都会在真实用户手上出意外。把版本矩阵、权限路径、弱网、失败兜底这些场景提前跑一遍，比上线后看监控报警再补要划算得多。</p>