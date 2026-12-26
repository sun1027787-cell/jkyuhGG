<h1>兼容性测试矩阵：浏览器、设备与版本</h1>
<p>兼容性测试矩阵常被写成一张大表：左边浏览器，右边设备，中间塞满版本号。表看起来完整，执行起来很快失控。笛卡尔积会把预算烧在几乎没人用的组合上，真正容易出问题的组合反而漏掉。矩阵更像一份风险清单，也是一份预算表：哪些组合必须每天跑，哪些每周跑，哪些等发布前补，哪些明确不测。每个“不测”都要有原因，每个“必须测”都要能追到用户路径或历史缺陷。矩阵不是证明“我们都测了”，它要回答“最可能坏的地方，我们有没有盯住”。</p>
<p>浏览器兼容性问题很少只由浏览器品牌决定。Chromium 内核的 Chrome、Edge、Opera、三星浏览器，差异可能来自版本、操作系统、字体、权限、扩展、企业策略。Safari 在 macOS 和 iOS 上也不一样：同一个 WebKit，iOS 的后台限制、存储清理、软键盘、安全区域、摄像头权限，和桌面端完全两回事。只看 User-Agent 字符串更危险，UA 可以伪装，浏览器能力却不会跟着伪装。矩阵的第一层应该是引擎和平台，第二层才是品牌和版本。MDN 的浏览器兼容性数据把“特性—浏览器—版本”拆成结构化记录，适合做这种能力查询，不适合拿来当设备清单。<a href="https://github.com/mdn/browser-compat-data">MDN 浏览器兼容性数据</a></p>
<p>版本号也不是能力边界。Chrome 120 和 Chrome 121 的差异，可能小于 Chrome 121 在 Windows 10 和 Android 14 上的差异。CSS 容器查询、<code>:has()</code>、WebGPU、WebCodecs、File System Access、Payment Request、Storage Access API，这些特性的支持情况要按特性查，不能按“最新版都支持”拍脑袋。Can I Use 适合快速看特性支持面和已知问题，MDN 兼容表适合查具体 API 和版本区间。矩阵里最好同时保留“浏览器版本”和“特性开关”两列，否则测试报告只会写“Safari 挂了”，排查的人还得重新猜是哪项能力。<a href="https://caniuse.com/">Can I Use</a></p>
<p>设备维度同样不能偷懒。模拟器能改视口、UA、DPR、触摸事件，能快速验证布局和断点。真机要处理软键盘、滚动回弹、字体渲染、摄像头、麦克风、推送、剪贴板、生物识别、省电模式、后台挂起、系统分享、文件选择器。支付页面在模拟器里能拉起收银台，真机上可能因为 WebView 权限或应用切换失败。上传头像在桌面浏览器正常，iOS 上可能因为 HEIC 格式和相册权限卡住。矩阵里把“模拟器覆盖”和“真机覆盖”分开写，别用一条“移动端已测”糊弄过去。<a href="https://www.browserstack.com/real-device-cloud">BrowserStack 真机云</a></p>
<h2>版本策略：最新版、前一版、ESR 和长尾</h2>
<p>版本策略先定支持窗口。Chrome 和 Firefox 的发布节奏接近四周，Safari 的 major 版本按年走，WebKit 的变更分散在系统更新里，Edge 跟 Chromium 节奏但企业策略会拖后。矩阵里写“latest”很危险，因为今天的最新版下周就变了。更实用的写法是“latest 冻结到具体版本号，CI 每周刷新一次”，报告里保留实际版本。发布日历也要进矩阵维护流程，Chrome 的 schedule、Firefox 的 release calendar、WebKit 的 release notes 都能提前暴露大版本窗口。<a href="https://chromiumdash.appspot.com/schedule">Chrome 发布日程</a> <a href="https://wiki.mozilla.org/Release_Management/Calendar">Firefox 发布日历</a> <a href="https://webkit.org/release-notes/">WebKit 发布说明</a></p>
<p>支持窗口通常分三层。P0 跑最新版和前一版，覆盖大多数活跃用户；P1 跑 ESR、LTS、企业锁定版本，覆盖更新慢的组织；P2 跑长尾版本，按流量和客诉决定。Firefox ESR 是典型的长周期版本，企业环境常见；Safari 要看两个 major 版本的用户占比；Android WebView 要看系统版本和厂商 ROM。这里不要用“我们公司电脑都是最新版”做依据，用户不是公司电脑。用分析数据看真实版本分布，StatCounter 的浏览器和移动 OS 份额能提供宏观参考，站点自己的 analytics 更贴近业务。<a href="https://gs.statcounter.com/browser-market-share">StatCounter 浏览器份额</a> <a href="https://gs.statcounter.com/os-market-share/mobile/worldwide">StatCounter 移动 OS 份额</a></p>
<p>版本矩阵要写“版本漂移规则”。Chrome latest 每周刷新，Safari latest 跟随 macOS/iOS 小版本，Firefox ESR 跟随官方 ESR 更新，Android 版本按设备池季度调整。每次刷新生成一条变更记录：新增哪些组合，删除哪些组合，为什么。删除组合不要静默，静默删除会让历史缺陷失去上下文。新增组合也不要只加版本号，要加负责人和到期时间。矩阵是代码，变更走 PR，评审人看风险，不看格式。</p>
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
<br><a href="https://2bi.9zoytm.cn/" target="_blank">https://2bi.9zoytm.cn/</a><br>
<p>长尾版本不要凭感觉砍。机场、医院、工厂、政务大厅的终端可能停在旧版 Chromium，微信内置浏览器和 Android WebView 的版本又跟宿主应用走。长尾组合的测试频率可以低，但进入矩阵时要绑定业务理由：哪些客户、哪些页面、哪些接口。没有理由的长尾组合，三个月后删掉。有理由的组合，哪怕只占 0.3%，也要在发布前跑一遍关键路径。</p>
<h2>设备策略：真机不是越多越好</h2>
<p>设备池先按用户路径分层。P0 设备覆盖主流程：登录、搜索、下单、支付、上传、播放、消息、设置。P1 设备覆盖增长和内容消费：分享、邀请、推送、深层链接、广告落地页、SEO 页面。P2 设备覆盖特定硬件和长尾：折叠屏、平板、电视浏览器、车机、旧款低端机、企业定制 ROM。每个设备写清楚“为什么在这个池子里”，不要只写型号。iPhone 15 和 iPhone 13 的差异不只是屏幕，还有系统版本、内存、摄像头格式、键盘行为。</p>
<p>Android 碎片化要用数据说话。Android 官方 dashboards 提供版本分布，厂商 ROM 和 WebView 版本还要看站点数据。低端机重点看内存、CPU、网络、存储和后台限制。一个 2GB 内存的 Android 设备，打开带地图和视频的页面，可能因为内存回收把页面杀掉；桌面浏览器永远复现不了。矩阵里给低端机单独一行，别把它混在“Android 中端机”里。测试内容也要降级：图片懒加载、视频预加载、长列表、动画、第三方脚本，这些在低端机上最容易露馅。<a href="https://developer.android.com/about/dashboards">Android 版本分布</a></p>
<p>iOS 要看系统版本和 Safari/WebView 两种容器。iOS 上的所有浏览器都要用 WebKit，但 App 内 WebView 的 cookie、存储、跳转、支付回调、键盘、安全区域和 Safari 不完全一致。微信、企业微信、钉钉、飞书这类内嵌浏览器，矩阵里最好有单独条目。测试项包括：登录态保持、OAuth 回调、文件上传、下载预览、复制链接、返回按钮、软键盘遮挡、底部安全区。很多“Safari 正常、微信里白屏”的问题，都是容器差异。</p>
<p>桌面端不要只测 Windows。macOS 的字体渲染、触控板滚动、Safari 的 ITP、钥匙串、通知权限，和 Windows 差别很大。Linux 桌面用户少，但开发者工具、CI 环境、企业内部系统常跑 Linux，Chromium 的字体和输入法问题会在这里暴露。桌面矩阵可以按“OS × 浏览器 × 输入方式”拆：鼠标、触控板、触摸屏、键盘快捷键、输入法、缩放比例。浏览器缩放 125%、150% 是常见 bug 源，矩阵里加一条“系统缩放 150%”比多买一台设备便宜。</p>
<p>折叠屏和平板别急着全测。先看业务有没有分栏、拖拽、悬停、手写笔、多窗口。没有这些交互，折叠屏就是大屏 Android；有这些交互，才需要真机验证铰链状态、窗口尺寸变化、相机孔位、键盘吸附。平板重点看 iPadOS 的 Safari 桌面模式、分屏、外接键盘、触控和鼠标混用。矩阵里写“形态”比写“型号”更稳定：小屏手机、大屏手机、平板、折叠展开、桌面宽屏。</p>
<h2>风险驱动：先定失败路径，再定组合</h2>
<p>矩阵设计从失败路径开始。支付失败、登录循环、上传中断、视频黑屏、白屏、按钮点不动、表单丢焦点、返回键退出、Cookie 丢失、跨域失败、第三方脚本阻塞、字体加载失败、长列表卡死。每条路径列出“可能受哪些维度影响”：浏览器引擎、版本、OS、设备、网络、语言、权限、输入法。然后选组合。这个过程比先画大表更慢，但能砍掉大量无效组合。</p>
<p>特性支持矩阵用数据源生成初稿。MDN 的兼容性表和 Can I Use 能回答“这个 API 在 Safari 16.4 有没有”，browserslist 能把“我们支持哪些浏览器”变成构建配置。browserslist 的查询要跟矩阵一致，不然会出现“矩阵说支持 iOS 16，构建产物却按 iOS 15 降级”的割裂。构建配置、CSS 前缀、polyfill、测试项目三处最好同源，至少要有一次人工对齐。<a href="https://browsersl.ist/">browserslist</a></p>
<p>正交表和 pairwise 适合控制组合数量。浏览器、OS、设备、输入方式、网络、语言这些维度全组合会爆炸，pairwise 能保证任意两维的取值都至少出现一次。它不能替代风险判断。支付链路要加“弱网 + 后台切换 + 支付回调”，登录要加“第三方 Cookie 被拦 + 多标签页 + 刷新”，上传要加“相册权限拒绝 + HEIC + 大文件”。这些是业务路径，不是统计组合。矩阵里给高风险路径打标签，自动化按标签挑项目。</p>
<p>优先级要能执行。P0 组合每次 PR 跑，P1 每天或每晚跑，P2 发布前跑，P3 按季度抽样。P0 的退出标准写清楚：主流程通过、无阻断缺陷、关键视觉差异在阈值内、无障碍扫描无严重问题。P1 可以有已知问题，但要记录影响面和规避方案。P2 不阻塞发布，但要进风险清单。不要把所有组合都标 P0，那等于没有优先级。</p>
<p>矩阵条目要有元数据：组合 ID、浏览器、版本、OS、设备、测试范围、优先级、负责人、原因、到期时间、关联缺陷。没有到期时间的条目会永久膨胀。没有负责人的条目没人删。没有关联缺陷的条目无法证明价值。每季度评审一次，删掉低价值组合，补上客诉和逃逸缺陷对应的组合。矩阵不是资产越多越好，维护成本也是成本。</p>
<h2>代码示例：把矩阵写成配置</h2>
<p>先写一份可读的矩阵配置。YAML 适合人看，也方便 CI 读取。版本不要写死“latest”，用策略名加冻结字段。排除项写原因和到期时间，防止“这个组合不测”变成永久黑洞。</p>
<pre><code class="language-yaml"># compatibility-matrix.yml
version: 2
refresh: weekly
freeze:
  chrome: &quot;129&quot;
  safari: &quot;18.0&quot;
  firefox_esr: &quot;128&quot;
tiers:
  p0:
    goal: &quot;登录、支付、上传、播放主流程&quot;
    browsers:
      - chrome: latest
      - chrome: latest-1
      - safari: latest
      - safari: latest-1
      - firefox: esr
      - edge: latest
    platforms:
      - windows-11
      - macos-14
      - ios-17
      - android-14
    devices:
      - desktop
      - iphone-13
      - pixel-7
  p1:
    goal: &quot;增长、分享、内容消费&quot;
    browsers:
      - chrome: latest-2
      - safari: latest-2
      - firefox: latest
      - samsung: latest
    platforms:
      - windows-10
      - android-13
      - ipados-17
  p2:
    goal: &quot;长尾、内嵌浏览器、特定硬件&quot;
    browsers:
      - android-webview
      - ios-webview
      - opera
      - uc
    platforms:
      - android-11
      - ios-16
      - foldable
exclusions:
  - id: EX-014
    combo: &quot;safari-latest + windows-11&quot;
    reason: &quot;Safari 不再发布 Windows 版&quot;
    owner: &quot;qa-platform&quot;
    expires: &quot;2025-12-31&quot;
  - id: EX-021
    combo: &quot;chrome-latest-2 + ios-17&quot;
    reason: &quot;iOS 上 Chrome 使用 WebKit，由 safari-latest-2 覆盖&quot;
    owner: &quot;web-platform&quot;
    expires: &quot;2025-09-30&quot;
</code></pre>
<p>Playwright 的项目配置可以直接映射 P0。项目名带优先级，测试用例用 <code>@p0</code>、<code>@p1</code> 标签。CI 按项目跑，失败报告里能看到具体浏览器和设备。<code>grep</code> 用来筛标签，设备描述用官方 devices 预设，减少手写 viewport 和 UA 的误差。<a href="https://playwright.dev/docs/test-projects">Playwright 测试项目</a> <a href="https://playwright.dev/docs/browsers">Playwright 浏览器</a></p>
<pre><code class="language-ts">// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  retries: process.env.CI ? 1 : 0,
  reporter: [['html', { open: 'never' }], ['list']],
  projects: [
    {
      name: 'p0-chromium',
      grep: /@p0/,
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'p0-webkit',
      grep: /@p0/,
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'p0-firefox-esr',
      grep: /@p0/,
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'p0-iphone',
      grep: /@p0/,
      use: { ...devices['iPhone 13'] },
    },
    {
      name: 'p0-pixel',
      grep: /@p0/,
      use: { ...devices['Pixel 7'] },
    },
  ],
});
</code></pre>
<p>云真机用 capabilities 描述设备。这里不要把 <code>browserName</code> 和 <code>deviceName</code> 写冲突，iOS 上的 Chrome 仍然是 WebKit 容器，测试报告要能看出“设备 + 容器 + 系统版本”。构建名带日期和矩阵版本，方便回查。<a href="https://www.browserstack.com/docs/automate/capabilities">BrowserStack 能力配置</a></p>
<pre><code class="language-json">{
  &quot;browserName&quot;: &quot;safari&quot;,
  &quot;bstack:options&quot;: {
    &quot;os&quot;: &quot;iOS&quot;,
    &quot;osVersion&quot;: &quot;17&quot;,
    &quot;deviceName&quot;: &quot;iPhone 13&quot;,
    &quot;realMobile&quot;: true,
    &quot;projectName&quot;: &quot;web-compat-matrix&quot;,
    &quot;buildName&quot;: &quot;compat-p0-2025-06&quot;,
    &quot;debug&quot;: true,
    &quot;networkLogs&quot;: true
  }
}
</code></pre>
<p>browserslist 跟矩阵保持同源。构建目标写“last 2 versions + ESR + iOS &gt;= 16”，测试矩阵也按这些目标选组合。两边不一致时，优先修配置，不要用测试报告解释构建差异。</p>
<pre><code class="language-json">{
  &quot;browserslist&quot;: [
    &quot;last 2 Chrome versions&quot;,
    &quot;last 2 Safari versions&quot;,
    &quot;last 2 Firefox versions&quot;,
    &quot;Firefox ESR&quot;,
    &quot;last 2 Edge versions&quot;,
    &quot;iOS &gt;= 16&quot;,
    &quot;Android &gt;= 10&quot;
  ]
}
</code></pre>
<h2>自动化落地：快慢分层</h2>
<p>自动化分两层。PR 层跑 P0 的 Chromium 和 WebKit，加关键 API 契约和视觉快照，目标十分钟内给反馈。合并后跑 P0 全量，包括 Firefox ESR、真机云、无障碍扫描。发布前跑 P1 和 P2 抽样。慢测试不要塞进 PR，开发会绕过 CI，最后等于没测。快测试也不要只跑 Chromium，WebKit 的布局和存储问题经常在 PR 阶段就能发现。</p>
<p>视觉回归要按浏览器和 DPR 分基线。同一张页面在 macOS Safari 和 Windows Chrome 上字体抗锯齿不同，像素阈值不能一刀切。给每个项目单独基线，阈值按区域设置。动态内容遮罩：时间、广告、推荐流、验证码、用户头像。字体加载完成后再截图，否则会拍到 fallback 字体。视觉差异报告要能点开看 diff，不要只给一个失败数字。</p>
<p>无障碍扫描放在 P0/P1 的合并后流水线。axe-core 能自动发现 contrast、label、aria、landmark 等问题，不能替代人工键盘测试。键盘测试至少覆盖 Tab 顺序、焦点可见、Esc 关闭弹层、Enter 提交、方向键操作菜单。屏幕阅读器测试按业务重要性抽样，VoiceOver 和 TalkBack 各一条主流程。WCAG 2.2 的快速参考适合做检查表，不要把它当自动扫描规则全集。<a href="https://www.w3.org/WAI/WCAG22/quickref/">WCAG 2.2 快速参考</a></p>
<p>Flaky 测试要隔离，不要靠重试掩盖。重试只能处理网络抖动和云设备排队，不能处理选择器不稳定、时间依赖、动画未结束、第三方脚本阻塞。失败用例保留 trace、视频、网络日志、控制台日志。连续三次失败的用例进 quarantine，责任人修，修复后回主流水线。矩阵里的组合如果长期 flaky，先查测试本身，再查浏览器差异。</p>
<p>真机云任务要控制并发和成本。P0 真机每天跑一次，P1 每周跑，P2 发布前跑。同一设备池不要重复跑相同用例。云设备排队时，优先跑短用例和关键路径。报告里记录设备利用率：买了多少分钟，用了多少分钟，失败多少，跳过多少。利用率长期低于 30% 的设备池，要么降频，要么删。</p>
<h2>数据源和维护节奏</h2>
<p>矩阵的数据源分三类。特性支持看 MDN BCD 和 Can I Use；市场份额看 StatCounter 和站点 analytics；平台版本看 Android dashboards、Chrome schedule、Firefox calendar、WebKit release notes。三类数据更新频率不同，特性数据跟标准走，份额数据按月看，平台版本跟发布日历走。不要把份额数据当唯一依据，B2B 产品和消费产品的用户分布差很远。</p>
<p>维护节奏按事件触发。浏览器大版本发布前一周，检查矩阵是否需要新增组合。站点 analytics 出现新的版本峰值，补一条长尾。线上出现兼容性缺陷，回填矩阵：哪个组合漏了，为什么漏，补测还是补监控。季度评审做减法：删除低流量、无缺陷、无业务理由的组合。年度评审做结构：是否需要新增平台、是否调整 P0 定义、是否更换云设备供应商。</p>
<p>矩阵要能被非测试同学看懂。给产品经理看风险摘要：哪些组合不测，影响哪些用户，规避方案是什么。给开发看具体版本和特性差异。给运维看设备和网络要求。给管理层看成本和覆盖缺口。同一份矩阵，不同视图。不要用一张 200 行的表格发给所有人。</p>
<h2>常见坑</h2>
<p>只测 Chrome 最新版。这个坑最常见，也最贵。Safari 的存储清理、ITP、日期解析、表单行为，Firefox 的 CSS 兼容和扩展差异，Android WebView 的旧内核，都会在 Chrome 上消失。至少保留 WebKit 和 Firefox ESR 的 P0 组合。</p>
<p>用 UA 伪装代替真机。UA 只能骗服务端和前端分支，骗不了渲染引擎、字体、权限、软键盘、摄像头。响应式模式能测布局，不能测触摸滚动、安全区域、输入法、后台挂起。UA 伪装适合快速复现服务端分流，不适合当兼容性结论。</p>
<p>把模拟器当真机。模拟器适合布局和断点，真机适合权限和硬件。支付、上传、推送、扫码、指纹、蓝牙、NFC、剪贴板、文件选择，至少各有一条真机用例。没有真机预算，就把这些路径标为“未覆盖”，不要写成“通过”。</p>
<p>版本号当能力。Safari 16.4 支持某个 API，不代表 iOS 16.4 的 WebView 也支持；Chrome 120 在 Android 上可能因为系统 WebView 版本不同而表现不同。查特性用 MDN/Can I Use，查容器用真机，查构建目标用 browserslist。</p>
<p>忽略系统层差异。字体缺失导致布局溢出，输入法导致回车行为不同，系统缩放导致点击偏移，深色模式导致对比度问题，时区导致日期显示错误，语言导致复数规则和排序不同。矩阵里加“语言/时区/缩放/深色模式”四个低成本维度，比多买一台设备划算。</p>
<p>忽略内嵌浏览器。微信、企业微信、钉钉、飞书、Facebook、Instagram 的 WebView 有各自的 cookie、存储、跳转、下载、支付回调限制。矩阵里给内嵌浏览器单独条目，测试登录态、OAuth、文件上传、下载、返回、软键盘、安全区域。</p>
<p>矩阵过大不维护。组合越多，执行越慢，失败越难归因，最后没人看。P0 控制在十到二十个组合，P1 三十到五十，P2 按需。每个组合有负责人和到期时间。每季度删一次。矩阵的价值在“持续可信”，不在“一次性齐全”。</p>
<h2>度量：矩阵有没有用</h2>
<p>看四个指标。覆盖缺口：P0 业务路径 × P0 组合的通过率，未覆盖项列清单。逃逸缺陷：线上兼容性缺陷有多少是矩阵没覆盖的，补组合还是补监控。执行成本：每次流水线时长、云设备分钟数、flaky 比例。反馈速度：PR 到首个兼容性结果的时间。四个指标一起看，避免为了覆盖率把流水线拖到两小时。</p>
<p>逃逸缺陷要分类。渲染差异、API 缺失、权限拒绝、存储清理、网络策略、输入法、字体、第三方脚本、容器限制。分类后回填矩阵。比如“iOS 17 微信内上传 HEIC 失败”对应组合是 iOS 17 + 微信 WebView + 相册上传，不是“iOS 17 全测”。回填要具体到用例和组合，不要只写“加强移动端测试”。</p>
<p>设备利用率要算账。云真机按分钟计费，买了很多设备不用，比没买更浪费。P0 设备每天跑，P1 每周跑，P2 发布前跑。设备池按季度调整，旧设备降频或删除。真机云和本地实验室分工：本地实验室跑高频、短链路、需要物理操作的用例；云真机跑跨地域、跨版本、长尾设备。</p>
<h2>落地清单</h2>
<p>先做最小可用矩阵。选五条主流程，十条 P0 组合：Chrome 最新/前一版、Safari 最新/前一版、Firefox ESR、Edge 最新，桌面 Windows/macOS，移动 iOS/Android 各一台真机。跑两周，记录失败和耗时。再加 P1：长尾浏览器、平板、内嵌浏览器、低端 Android。最后加 P2：折叠屏、旧 iOS、企业 WebView、特定硬件。</p>
<p>每条组合写五件事：测什么路径，为什么选这个组合，谁负责，多久跑一次，什么时候删。写不出来就删掉。矩阵配置文件进版本库，CI 读取。测试用例打标签，报告按标签聚合。每季度评审一次，发布前评审一次，线上缺陷回填一次。</p>
<p>兼容性测试矩阵最终是一份决策记录。它告诉团队：我们选择覆盖哪些用户，接受哪些风险，花多少成本，什么时候重新评估。浏览器和设备会变，版本会漂移，用户分布会变。矩阵跟着变，才有用。矩阵写成一次性表格，三个月后就没人信了。把它当代码维护，当风险清单评审，当预算表算账，兼容性测试才会从“碰运气”变成“可解释”。</p>