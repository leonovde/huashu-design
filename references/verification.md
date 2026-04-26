# Verification：输出验证流程

一些 design-agent 原生环境（如 Claude.ai Artifacts）has内置的 `fork_verifier_agent` 起 subagent use iframe 截图检查。大部分 agent 环境（Claude Code / Codex / Cursor / Trae / 等）里没has这count内置能力——use Playwright 手动做就能covering相同的验证scenario。

## 验证清single

每times产出HTML后，按这count清single做一遍：

### 1. 浏览器渲染检查（必做）

最基础：**HTML能不能打开**？在macOS上：

```bash
open -a "Google Chrome" "/path/to/your/design.html"
```

or者usePlaywright截图（下一节）。

### 2. 控制台Wrong检查

HTMLFile里最常见的问题是JS报错导致白屏。usePlaywright跑一遍：

```bash
python ~/.claude/skills/claude-design/scripts/verify.py path/to/design.html
```

这count脚本会：
1. useheadless chromium打开HTML
2. 截图保存到项目目录
3. 抓取控制台Wrong
4. 报告status

See also`scripts/verify.py`。

### 3. multiple视口检查

如果是响应式设计，抓multiplecountviewport：

```bash
python verify.py design.html --viewports 1920x1080,1440x900,768x1024,375x667
```

### 4. 交互检查

Tweaks、动画、按钮switch——默认的静态截图看不到。**建议让use户自己开浏览器点一遍**，or者usePlaywright录屏：

```python
page.video.record('interaction.mp4')
```

### 5. 幻灯片逐页检查

Deck类HTML，一张张截：

```bash
python verify.py deck.html --slides 10  # 截前10张
```

generated `deck-slide-01.png`、`deck-slide-02.png`... 方便fast浏览。

## Playwright Setup

首times使use需要：

```bash
# 如果还没装
npm install -g playwright
npx playwright install chromium

# 或者Python版
pip install playwright
playwright install chromium
```

如果use户已经全局安装 Playwright，directlyuse即可。

## 截图最佳实践

### 截完整页面

```python
page.screenshot(path='full.png', full_page=True)
```

### 截viewport

```python
page.screenshot(path='viewport.png')  # 默认只截可见区域
```

### 截特定元素

```python
element = page.query_selector('.hero-section')
element.screenshot(path='hero.png')
```

### 高清截图

```python
page = browser.new_page(device_scale_factor=2)  # retina
```

### 等动画结束再截

```python
page.wait_for_timeout(2000)  # 等2秒让动画settle
page.screenshot(...)
```

## 把截图发给use户

### 本地截图directly打开

```bash
open screenshot.png
```

use户会在自己的 Preview/Figma/VSCode/浏览器 里看。

### 上传图床分享link

如果需要给远程协作者看（比如 Slack/飞书/微信），让use户use自己的图床工具or MCP 上传：

```bash
python ~/Documents/写作/tools/upload_image.py screenshot.png
```

返回ImgBB的永久link，可以粘贴到任何地方。

## 验证出错时

### 页面白屏

控制台一定has错。先检查：

1. React+Babel script tag的integrity hash对不对（见`react-setup.md`）
2. 是不是`const styles = {...}`命名冲突
3. 跨File的组件has没hasexport到`window`
4. JSX语法Wrong（babel.min.js不报错，换babel.js非压缩版）

### 动画卡

- useChrome DevTools Performance tab录一段
- 找layout thrashing（频繁的reflow）
- 动效优先use`transform`和`opacity`（GPU加速）

### 字体不对

- 检查`@font-face`的url是否可访问
- 检查fallback字体
- 中文字体加载慢：先显示fallback，加载完再switch

### 布局错位

- 检查`box-sizing: border-box`是否全局应use
- 检查`*  margin: 0; padding: 0`reset
- Chrome DevTools里打开gridlines看实际布局

## 验证=设计师的第二双眼

**永远要自己过一遍**。AI写代码时经常出现：

- 看起来对但interactionhasbug
- 静态截图good但scroll时错位
- 宽屏good看但窄屏崩
- Dark mode忘了测
- Tweaksswitch后某些组件没响应

**最后1分钟的验证可以省1小时的返工**。

## 常use验证脚本命令

```bash
# 基础：打开+截图+抓错
python verify.py design.html

# 多viewport
python verify.py design.html --viewports 1920x1080,375x667

# 多slide
python verify.py deck.html --slides 10

# 输出到指定目录
python verify.py design.html --output ./screenshots/

# headless=false，打开真实浏览器给你看
python verify.py design.html --show
```
