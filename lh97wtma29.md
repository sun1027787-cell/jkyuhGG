<h1>测试代码可维护性：Page Object 与分层，不是“封装一下”就完了</h1>
<p>测试代码写得丑，短期看只是 review 时难受。项目跑上三个月，页面改一版，几十条用例一起红，定位半天发现只是按钮文案从“保存”变成“保存修改”，这时候维护成本才真正露出来。UI 自动化最容易被误解的地方也在这儿：很多人把 Page Object 当成“把选择器挪到一个文件里”，然后继续在测试里写流程、塞数据、拼断言。结构看着像分层，实际还是一团线。</p>
<p>Selenium 官方文档对 Page Object 的定位很清楚：它封装页面的服务或操作，给测试提供应用语义的 API，测试不应该直接翻 HTML 找元素。这个定义的重点不是“新建一个类”，而是“把页面变化挡在测试意图之外”。（来源：<a href="https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/">Selenium 官方文档：Page Object Models</a>）</p>
<p>Martin Fowler 那篇 PageObject 短文也表达过类似意思：Page Object 把页面或页面片段包起来，暴露应用特定的 API，让测试操作页面元素时不必关心 DOM 细节。注意“应用特定”这四个字。Page Object 的方法名应该像业务动作，<code>loginAs</code>、<code>openSettings</code>、<code>submitOrder</code>，而不是 <code>clickButton</code>、<code>fillInput</code>、<code>findDiv</code>。（来源：<a href="https://martinfowler.com/bliki/PageObject.html">Martin Fowler：PageObject</a>）</p>
<p>Playwright 文档里的 POM 示例也把页面对象放在测试和 locator 之间。测试负责编排和断言，页面对象负责页面上的动作与状态读取。这个边界一旦模糊，测试会重新变成“选择器脚本”，页面对象也会变成什么都往里塞的杂物间。（来源：<a href="https://playwright.dev/docs/pom">Playwright 文档：Page object models</a>）</p>
<h2>先看坏味道，不要急着建 BasePage</h2>
<p>我见过最典型的坏味道，是一条用例从登录到改资料全写在测试函数里。选择器散落，测试数据硬编码，等待靠 <code>sleep</code>，断言夹在动作中间。页面一改，测试文件里十几处都要动。更麻烦的是，这种用例读起来不像“验证一个业务结果”，而像“浏览器操作录像”。</p>
<pre><code class="language-ts">test('修改显示名', async ({ page }) =&gt; {
  await page.goto('/login');
  await page.fill('#username', 'alice');
  await page.fill('#password', 'secret');
  await page.click('button[type=&quot;submit&quot;]');
  await page.click('text=设置');
  await page.click('text=个人资料');
  await page.fill('input[name=&quot;displayName&quot;]', 'Alice Chen');
  await page.click('button:has-text(&quot;保存&quot;)');
  await expect(page.locator('.toast')).toContainText('已保存');
});
</code></pre>
<p>这条用例的问题不是“没用 Page Object”。它还有几个更隐蔽的维护点：用户数据写死，测试之间可能互相污染；选择器用 CSS 和文本混搭，文案一改就断；登录、导航、保存、断言全部耦合在一个函数里；失败时你不知道是登录坏了、导航坏了，还是保存接口坏了。Playwright 文档建议优先使用面向用户的 locator，比如 role、label、text，而不是脆弱的 CSS 链。这个建议对 POM 同样成立，选择器策略应该在页面对象内部统一，而不是每条用例各自发挥。（来源：<a href="https://playwright.dev/docs/locators">Playwright 文档：Locators</a>）</p>
<p>还有一种坏味道是“万能 BasePage”。团队一开始挺开心，<code>BasePage</code> 里有 <code>click</code>、<code>fill</code>、<code>waitFor</code>、<code>login</code>、<code>openMenu</code>、<code>closeModal</code>，所有页面都继承它。半年后这个类两千行，任何页面改一点都可能影响全体。BasePage 不是不能有，它应该只放跨页面稳定能力，比如打开路径、读取页面标题、等待页面骨架消失。业务动作放进具体页面对象或组件对象里，别把继承当复用。</p>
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
<br><a href="https://2ew.3oynmd.cn/" target="_blank">https://2ew.3oynmd.cn/</a><br>
<h2>Page Object 的边界：动作、状态、下一步</h2>
<p>Page Object 最实用的职责有三个：暴露页面动作，读取页面状态，返回下一步页面对象。动作方法只做一件事，名字表达业务意图。状态读取尽量返回 locator 或简单值，让测试层断言。下一步页面对象让流程串联更自然，比如登录成功后返回 <code>DashboardPage</code>，打开设置后返回 <code>SettingsPage</code>。</p>
<p>页面对象里放不放断言，团队经常争论。我的建议是：业务断言放测试层，页面对象最多保留“页面已就绪”的等待或检查方法，不要在里面写“保存成功”“订单金额等于 99”这种业务结果断言。页面对象一旦依赖测试框架的 <code>expect</code>，复用范围会变窄，失败信息也会变得含糊。测试层看到 <code>expect(settingsPage.toastLocator()).toContainText('已保存')</code>，比看到页面对象内部抛出的“保存失败”更容易定位。</p>
<p>页面对象也不应该暴露一堆内部 locator 给测试随便点。暴露 <code>toastLocator()</code> 这种只读状态是合理的，暴露 <code>page.locator('.modal .footer button:nth-child(2)')</code> 就不合理。前者是页面状态，后者是把 DOM 结构泄漏给测试。测试代码离 DOM 越远，页面改版时改动越集中。</p>
<h2>分层不是画组织架构图</h2>
<p>分层的目的只有一个：让变化局部化。页面改版，改页面对象和组件对象；业务流程改，改 workflow；测试数据规则改，改数据工厂；环境配置改，改 fixture 或 config；断言规则改，改测试层。每一层只关心自己的变化源，别让一个按钮文案改动穿透五层。</p>
<p>一个够用的 UI 测试分层可以这样划：</p>
<ul>
<li>测试用例层：描述业务场景，编排步骤，写断言。</li>
<li>工作流层：跨页面、跨组件的业务动作组合，比如“新用户下单”“管理员冻结账号”。</li>
<li>页面对象层：一个页面或一个路由的语义 API。</li>
<li>组件对象层：导航栏、弹窗、表格、Toast 这类可复用 UI 片段。</li>
<li>数据层：测试用户、订单、商品的 builder 或 factory。</li>
<li>Fixture/配置层：浏览器、页面对象、测试数据、API client 的生命周期。</li>
<li>驱动适配层：Playwright、Selenium、Cypress 的薄封装，隔离框架差异。</li>
</ul>
<p>Playwright 的 fixture 机制很适合管生命周期。它能在测试前准备数据、创建页面对象，在测试后清理资源，测试函数只声明自己需要什么。pytest 的 fixture 也是同样思路，只是语法和生态不同。别把 fixture 当成“全局变量仓库”，它更像测试的依赖注入容器。（来源：<a href="https://playwright.dev/docs/test-fixtures">Playwright 文档：Test fixtures</a>，<a href="https://docs.pytest.org/en/stable/how-to/fixtures.html">pytest 文档：Fixtures</a>）</p>
<h2>把坏例子改成 Page Object</h2>
<p>先建页面对象。登录页负责输入凭据并返回仪表盘页。这里不写断言，不写测试数据，选择器集中管理。</p>
<pre><code class="language-ts">import { Locator, Page } from '@playwright/test';
import { DashboardPage } from './DashboardPage';

export class LoginPage {
  private readonly username: Locator;
  private readonly password: Locator;
  private readonly submit: Locator;

  constructor(private readonly page: Page) {
    this.username = page.getByLabel('用户名');
    this.password = page.getByLabel('密码');
    this.submit = page.getByRole('button', { name: '登录' });
  }

  async open(): Promise&lt;void&gt; {
    await this.page.goto('/login');
  }

  async loginAs(username: string, password: string): Promise&lt;DashboardPage&gt; {
    await this.username.fill(username);
    await this.password.fill(password);
    await this.submit.click();
    return new DashboardPage(this.page);
  }
}
</code></pre>
<p>仪表盘页负责暴露标题状态，并返回设置页。导航栏拆成组件对象，页面对象不直接堆导航 locator。</p>
<pre><code class="language-ts">import { Locator, Page } from '@playwright/test';
import { NavBar } from '../components/NavBar';
import { SettingsPage } from './SettingsPage';

export class DashboardPage {
  private readonly title: Locator;
  private readonly nav: NavBar;

  constructor(private readonly page: Page) {
    this.title = page.getByRole('heading', { name: '仪表盘' });
    this.nav = new NavBar(page);
  }

  titleLocator(): Locator {
    return this.title;
  }

  async openSettings(): Promise&lt;SettingsPage&gt; {
    await this.nav.openSettings();
    return new SettingsPage(this.page);
  }
}
</code></pre>
<p>导航栏是组件对象。它只关心自己这一块 UI，不关心当前在哪个页面。这样设置页、订单页、个人中心都能复用。</p>
<pre><code class="language-ts">import { Locator, Page } from '@playwright/test';

export class NavBar {
  private readonly root: Locator;

  constructor(page: Page) {
    this.root = page.getByRole('navigation', { name: '主导航' });
  }

  async openSettings(): Promise&lt;void&gt; {
    await this.root.getByRole('link', { name: '设置' }).click();
  }
}
</code></pre>
<p>设置页负责修改显示名和暴露 Toast 状态。保存按钮点击后是否成功，由测试层断言。</p>
<pre><code class="language-ts">import { Locator, Page } from '@playwright/test';

export class SettingsPage {
  private readonly displayName: Locator;
  private readonly saveButton: Locator;
  private readonly toast: Locator;

  constructor(page: Page) {
    this.displayName = page.getByLabel('显示名称');
    this.saveButton = page.getByRole('button', { name: '保存' });
    this.toast = page.getByRole('status');
  }

  async updateDisplayName(name: string): Promise&lt;void&gt; {
    await this.displayName.fill(name);
    await this.saveButton.click();
  }

  toastLocator(): Locator {
    return this.toast;
  }
}
</code></pre>
<h2>工作流层：跨页面动作别塞进页面对象</h2>
<p>Page Object 管一个页面，工作流管一段业务。比如“普通用户登录后修改显示名”，涉及登录页、仪表盘、设置页。这个组合放在 <code>ProfileWorkflow</code> 里，测试只调用一个业务语义方法。工作流不写断言，返回最终页面对象或结果对象，让测试决定验证什么。</p>
<pre><code class="language-ts">import { Page } from '@playwright/test';
import { LoginPage } from '../pages/LoginPage';
import { SettingsPage } from '../pages/SettingsPage';
import { TestUser } from '../data/user';

export class ProfileWorkflow {
  constructor(private readonly page: Page) {}

  async changeDisplayNameAs(user: TestUser, displayName: string): Promise&lt;SettingsPage&gt; {
    const loginPage = new LoginPage(this.page);
    await loginPage.open();
    const dashboardPage = await loginPage.loginAs(user.username, user.password);
    const settingsPage = await dashboardPage.openSettings();
    await settingsPage.updateDisplayName(displayName);
    return settingsPage;
  }
}
</code></pre>
<p>工作流层容易被滥用。有人把登录、下单、支付、退款全写成一个大 workflow，最后它变成新的上帝类。判断标准很简单：这段组合是否在多个测试里重复，是否有明确业务名称，是否只编排页面对象而不碰 DOM。三个都满足再抽，别提前设计。</p>
<h2>测试数据层：别让用例互相踩</h2>
<p>测试数据写死在测试里，短期快，长期乱。今天 <code>alice</code> 存在，明天 <code>alice</code> 被另一个用例删了，后天并行跑冲突。数据层用 builder 或 factory 生成唯一用户，测试只声明关心的字段。随机值要可控，别让失败不可复现。唯一性用运行 ID 或 UUID 前缀，业务字段用默认值加覆盖。</p>
<pre><code class="language-ts">export interface TestUser {
  username: string;
  password: string;
  displayName: string;
}

export function buildUser(overrides: Partial&lt;TestUser&gt; = {}): TestUser {
  const suffix = crypto.randomUUID().slice(0, 8);
  return {
    username: `e2e_${suffix}`,
    password: 'Passw0rd!',
    displayName: '测试用户',
    ...overrides,
  };
}
</code></pre>
<p>数据准备优先走 API，不要为了造一个用户先跑一遍 UI 注册。UI 测试的时间很贵，应该花在验证关键用户路径上。Playwright 的 APIRequestContext 可以在测试前创建用户、订单、权限，UI 只验证“用户能看到并操作”。测试金字塔的文章反复讲这个取舍：端到端测试覆盖关键链路，大量细节交给更低层的测试。（来源：<a href="https://martinfowler.com/articles/practical-test-pyramid.html">Martin Fowler：Practical Test Pyramid</a>，<a href="https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html">Google Testing Blog：Just Say No to More End-to-End Tests</a>）</p>
<p>API 造数也要有边界。测试专用接口、数据库 seed、容器初始化都可以，别把生产接口当测试工具。造数代码放在 <code>data</code> 或 <code>support/api</code> 下，和页面对象分开。这样 UI 改版不会影响造数，造数改字段也不会污染页面对象。</p>
<pre><code class="language-ts">import { APIRequestContext, expect } from '@playwright/test';
import { TestUser } from '../data/user';

export async function seedUser(request: APIRequestContext, user: TestUser): Promise&lt;void&gt; {
  const response = await request.post('/api/test/users', { data: user });
  expect(response.ok()).toBeTruthy();
}
</code></pre>
<h2>Fixture 管生命周期，别管业务</h2>
<p>Fixture 适合做“测试开始前准备好，测试结束后清理掉”的事：启动浏览器上下文、创建 API client、生成测试用户、实例化 workflow。它不适合写“登录后打开设置页再保存”这种业务步骤。业务步骤放 workflow，fixture 只提供依赖。这样测试函数读起来像场景说明，不像基础设施配置。</p>
<pre><code class="language-ts">import { test as base, expect } from '@playwright/test';
import { buildUser, TestUser } from '../data/user';
import { ProfileWorkflow } from '../workflows/ProfileWorkflow';

type Fixtures = {
  user: TestUser;
  profileWorkflow: ProfileWorkflow;
};

export const test = base.extend&lt;Fixtures&gt;({
  user: async ({}, use) =&gt; {
    await use(buildUser());
  },
  profileWorkflow: async ({ page }, use) =&gt; {
    await use(new ProfileWorkflow(page));
  },
});

export { expect };
</code></pre>
<p>测试层最终变成这样。没有选择器，没有登录细节，没有硬编码用户。读代码的人一眼知道在验证“修改显示名后出现保存提示”。</p>
<pre><code class="language-ts">import { test, expect } from '../fixtures/test';

test('修改显示名后出现保存提示', async ({ profileWorkflow, user }) =&gt; {
  const settingsPage = await profileWorkflow.changeDisplayNameAs(user, 'Alice Chen');
  await expect(settingsPage.toastLocator()).toContainText('已保存');
});
</code></pre>
<h2>等待与同步：别把 sleep 藏进页面对象</h2>
<p>Page Object 里最容易埋雷的地方是等待。有人把 <code>waitForTimeout(2000)</code> 塞进 <code>openSettings</code>，短期看测试稳定，长期看全是慢和偶发失败。Playwright 的 actionability 检查会在点击、填写前等待元素可见、可操作，大部分场景不需要手写 sleep。Selenium 也有显式等待机制，核心是等条件，不是等时间。（来源：<a href="https://playwright.dev/docs/actionability">Playwright 文档：Actionability</a>，<a href="https://www.selenium.dev/documentation/webdriver/waits/">Selenium 文档：Waits</a>）</p>
<p>页面对象里可以封装“等待页面就绪”的方法，比如等待骨架屏消失、等待表格首行出现、等待 URL 进入某个路由。方法内部用条件等待，不用固定延时。测试层断言最终状态，页面对象负责让动作发生在正确时机。这个分工清楚，失败时也容易判断是页面没就绪，还是业务结果不对。</p>
<h2>断言分层：页面对象给状态，测试给结论</h2>
<p>断言是测试的灵魂，别把它藏太多层。页面对象可以返回 locator、文本、数量、URL，测试层写 <code>expect</code>。组件对象也可以暴露状态，比如 <code>table.rowCount()</code>、<code>modal.isOpen()</code>，但“订单金额应该等于 99”“保存后应该出现成功提示”这种业务结论放测试层。这样做的好处是失败信息直接指向业务规则，而不是某个页面对象内部抛出的模糊错误。</p>
<p>有人担心测试层会写很多断言，显得啰嗦。实际项目里，断言啰嗦一点比藏在页面对象里好维护。测试文件是业务规则的文档，读者应该能在这里看到“验证什么”。页面对象是操作手册，读者在这里看到“怎么操作页面”。两份文档混在一起，谁都读不顺。</p>
<h2>命名与选择器：让改动集中在一处</h2>
<p>页面对象的方法名用业务语言，不用控件语言。<code>loginAs</code> 比 <code>fillUsernameAndPasswordAndClickSubmit</code> 好，<code>openSettings</code> 比 <code>clickSettingsLink</code> 好，<code>submitOrder</code> 比 <code>clickSubmitButton</code> 好。控件语言会随着 UI 实现变化，业务语言相对稳定。Martin Fowler 说的“应用特定 API”就是这个意思，API 应该对测试开发者友好，不是对 DOM 友好。（来源：<a href="https://martinfowler.com/bliki/PageObject.html">Martin Fowler：PageObject</a>）</p>
<p>选择器策略也要统一。优先 role、label、placeholder、text 这类用户可感知属性，稳定测试 ID 次之，CSS 链最后。团队如果约定 <code>data-testid</code>，就在页面对象里集中使用，别在测试文件里到处写。选择器统一后，页面改版只需要改页面对象，测试文件几乎不动。Playwright 文档也建议用面向用户的 locator，减少对 DOM 结构的依赖。（来源：<a href="https://playwright.dev/docs/locators">Playwright 文档：Locators</a>）</p>
<h2>反模式清单：这些坑比“没分层”更常见</h2>
<p>第一类反模式是“页面对象返回裸 locator 给测试操作”。测试拿到 locator 后直接 <code>click</code>、<code>fill</code>，页面对象形同虚设。第二类是“页面对象里写断言”，业务规则散落，失败定位困难。第三类是“BasePage 上帝类”，所有页面继承一堆无关方法。第四类是“workflow 里写选择器”，流程层越权碰 DOM。第五类是“fixture 里写业务步骤”，测试函数看不出场景。第六类是“数据工厂随机到不可复现”，失败重跑就过，排查无从下手。</p>
<p>这些反模式的共同点是：边界看起来有，实际没有。目录里建了 <code>pages</code>、<code>components</code>、<code>workflows</code>，代码里还是互相调用、互相穿透。分层不是文件夹数量，是依赖方向。测试层依赖 workflow 和页面对象，workflow 依赖页面对象，页面对象依赖组件和驱动，组件依赖驱动。反向依赖出现，结构就开始腐烂。</p>
<h2>测试金字塔不是口号</h2>
<p>UI 测试覆盖关键路径，API 测试覆盖业务规则，单元测试覆盖计算和边界。这个比例不是教条，是成本模型。UI 测试最慢、最脆、最贵，应该少而精。Page Object 和分层能降低 UI 测试的维护成本，但不能把 UI 测试变成越多越好。关键登录、下单、支付、权限变更值得端到端覆盖，表单校验、异常分支、边界条件往下沉。（来源：<a href="https://martinfowler.com/articles/practical-test-pyramid.html">Martin Fowler：Practical Test Pyramid</a>）</p>
<p>Google 那篇“Just Say No to More End-to-End Tests”讲得更直接：端到端测试数量膨胀，维护成本会吃掉收益。团队要算账，一条 UI 用例跑两分钟，一百条就是两百分钟，还要算 flaky 重跑和排查时间。Page Object 让每条用例更好维护，但不能替代测试分层决策。（来源：<a href="https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html">Google Testing Blog：Just Say No to More End-to-End Tests</a>）</p>
<h2>维护性怎么量：别只看“代码整齐”</h2>
<p>可以量几个朴素指标：改一个选择器要动几个文件；新增一个页面要写多少重复代码；一条用例失败后平均多久定位到层；同一业务流程在多少个测试里重复；flaky 率多少；页面对象里有多少方法名是控件语言。指标不用复杂，团队每周 review 一次测试改动就能看出趋势。</p>
<p>还有一个指标很实用：测试文件里是否出现选择器。理想状态下，测试层零选择器，workflow 层零选择器，页面对象和组件对象集中选择器。偶尔有例外，比如测试专用调试信息，但应该是少数。选择器泄漏到测试层，说明页面对象 API 不够用，或者测试在绕过页面对象。</p>
<h2>落地顺序：先止血，再重构</h2>
<p>别一上来重写全量测试。先挑最痛的三条用例，把选择器收进页面对象，把登录和导航抽成 workflow，把硬编码用户换成 builder。跑一周，看改动是否集中、失败是否好定位。再定目录约定和 review checklist。最后补 fixture、API 造数、组件对象。重构要小步，测试要一直绿。</p>
<p>目录可以这样落：</p>
<pre><code class="language-text">tests/
  e2e/
    profile.spec.ts
  pages/
    LoginPage.ts
    DashboardPage.ts
    SettingsPage.ts
  components/
    NavBar.ts
    Toast.ts
  workflows/
    ProfileWorkflow.ts
  data/
    user.ts
  fixtures/
    test.ts
  support/
    api.ts
    config.ts
</code></pre>
<p>Review 时盯住几个问题：测试文件有没有选择器；页面对象有没有业务断言；workflow 有没有碰 DOM；fixture 有没有写业务步骤；数据工厂有没有不可复现随机；BasePage 有没有膨胀。这些问题比“有没有用 Page Object”更接近可维护性本身。</p>
<h2>最后一句实话</h2>
<p>Page Object 不是目标，分层也不是信仰。目标是页面改版时测试改动少，业务规则变时断言清楚，失败时定位快，新人读得懂。Page Object 只是把页面细节挡在测试意图外面的一种手段。手段用过头，会多出一堆薄封装；手段用对了，测试代码会像业务说明书，而不是浏览器操作日志。</p>
<p>Selenium 文档、Martin Fowler、Playwright 文档讲的是同一件事的不同侧面：页面对象封装页面服务，测试表达业务意图，分层控制变化范围。把这三件事做实，比在目录里多建几个文件夹有用得多。（来源：<a href="https://www.selenium.dev/documentation/test_practices/encouraged/page_object_models/">Selenium 官方文档：Page Object Models</a>，<a href="https://martinfowler.com/bliki/PageObject.html">Martin Fowler：PageObject</a>，<a href="https://playwright.dev/docs/pom">Playwright 文档：Page object models</a>）</p>