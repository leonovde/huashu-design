# Scene Template Library：Organized by Output Type

> and design-styles.md 的「提示词DNA」组合使use。
> 公式：`[style提示词DNA] + [scenario模板] + [具体内容描述]`

---

## 1. WeChat Cover / Article Header Image

**Specifications**：
- 封面图：2.35:1（900×383px or 1200×510px）
- 正文插图：16:9（1200×675px）or 4:3（1200×900px）

**Key Design Elements**：
- 视觉impact力优先（use户在信息流中fast扫过）
- 文字极少or无文字（公众号标题会covering在上面）
- 色彩饱和度适中（微信阅读环境偏白）
- 避免过度细节（缩略图也要可辨识）

**Recommended Styles**：01 Pentagram / 11 Build / 12 Sagmeister / 18 Kenya Hara / 07 Field.io

**Scene Prompt Template**：
```
[风格DNA插入此处]
- Article cover image for WeChat subscription
- Landscape format, 2.35:1 aspect ratio
- Bold visual impact, minimal or no text
- Moderate color saturation for white reading environment
- Must remain recognizable as thumbnail
- Clean composition with clear focal point
```

---

## 2. Article Illustration / Concept Illustration

**Specifications**：
- 16:9（1200×675px）最通use
- 1:1（800×800px）suitable for强调
- 4:3（1200×900px）suitable for信息密集

**Key Design Elements**：
- 服务于文章论点，不是装饰
- and上下文形成视觉节奏
- 简洁表达一count核心概念
- AIgenerated优先，HTML截图仅在精确数据表格时use

**Recommended Styles**：根据文章调性选择，常use 01/04/10/17/18

**Scene Prompt Template**：
```
[风格DNA插入此处]
- Article illustration, concept visualization
- [16:9 / 1:1 / 4:3] aspect ratio
- Single clear concept: [描述核心概念]
- Serve the argument, not decoration
- [Light/Dark] background to match article tone
```

---

## 3. Infographic / Data Visualization

**Specifications**：
- 竖版长图：1080×1920px（手机阅读）
- 横版：1920×1080px（文章内嵌）
- 方形：1080×1080px（社交媒体）

**Key Design Elements**：
- 信息层级清晰（标题 → 核心数据 → 细节）
- 数据准确，不编造
- 视觉引导线（use户阅读路径）
- 适当使use图标/图表辅助理解

**Recommended Styles**：04 Fathom / 10 Müller-Brockmann / 02 Stamen / 17 Takram

**Scene Prompt Template**：
```
[风格DNA插入此处]
- Infographic / data visualization
- [Vertical 1080x1920 / Horizontal 1920x1080 / Square 1080x1080]
- Clear information hierarchy: title → key data → details
- Visual flow guiding reader's eye path
- Icons and charts for comprehension
- Data-accurate, no decorative distortion
```

---

## 4. PPT / Keynote Presentation

**Specifications**：
- standard：16:9（1920×1080px）
- 宽屏：16:10（1920×1200px）

**Key Design Elements**：
- 每页一count核心信息（不堆砌）
- 字号层级明确（标题40pt+ / 正文24pt+ / 注释16pt+）
- 大量留白，投影时更清晰
- 图文比例至少 60:40
- 一致的视觉系统（颜色、字体、间距）

**Recommended Styles**：01 Pentagram / 10 Müller-Brockmann / 11 Build / 18 Kenya Hara / 04 Fathom

**Scene Prompt Template**：
```
[风格DNA插入此处]
- Presentation slide design, 16:9
- One core message per slide
- Clear type hierarchy (title 40pt+, body 24pt+)
- Generous whitespace for projection clarity
- Consistent visual system throughout
- [Light/Dark] theme
```

---

## 5. PDF Whitepaper / Technical Report

**Specifications**：
- A4 纵向（210×297mm / 595×842pt）
- Letter 纵向（216×279mm / 612×792pt）

**Key Design Elements**：
- 长文阅读优化（行宽66字符、行高1.5-1.8）
- 清晰的章节导航系统
- 页眉/页脚/页码的统一设计
- 图表and正文的elegant共存
- 引use/注释系统
- 封面页设计精致

**Recommended Styles**：10 Müller-Brockmann / 04 Fathom / 03 Information Architects / 17 Takram / 19 Irma Boom

**Scene Prompt Template**：
```
[风格DNA插入此处]
- PDF document / white paper design
- A4 portrait format (210×297mm)
- Long-form reading optimized (66 char line width, 1.5 line height)
- Clear chapter navigation system
- Elegant header/footer/page number design
- Charts integrated with body text
- Professional cover page
```

---

## 6. Landing Page / Product Website

**Specifications**：
- Desktop: 1440px 宽度设计（响应至320px）
- 首屏高度：100vh

**Key Design Elements**：
- 首屏5秒内传达核心价值
- 清晰的CTA（行动按钮）
- 滚动叙事结构（问题→方案→证明→行动）
- mobile适配
- 加载速度

**Recommended Styles**：05 Locomotive / 01 Pentagram / 11 Build / 08 Resn / 06 Active Theory

**Scene Prompt Template**：
```
[风格DNA插入此处]
- Landing page / product website
- Desktop 1440px width, responsive
- Hero section 100vh, core value in 5 seconds
- Clear CTA button design
- Scroll narrative: problem → solution → proof → action
- Modern web aesthetic
```

---

## 7. App UI / Prototype Interface

**Specifications**：
- iOS: 390×844pt（iPhone 15）
- Android: 360×800dp
- 平板: 1024×1366pt（iPad Pro）

**Key Design Elements**：
- 触摸友good（最小click区44×44pt）
- 系统设计语言一致性
- state栏/导航栏/Tab栏的standardprocessing
- 信息密度适中（mobile不宜过密）

**Recommended Styles**：17 Takram / 11 Build / 03 Information Architects / 01 Pentagram

**Scene Prompt Template**：
```
[风格DNA插入此处]
- Mobile app UI design
- iOS [390×844pt] / Android [360×800dp]
- Touch-friendly (44pt minimum tap targets)
- Consistent design system
- Standard status bar / navigation / tab bar
- Moderate information density
```

---

## 8. 小红书Image

**Specifications**：
- 竖版：3:4（1080×1440px）最佳
- 方形：1:1（1080×1080px）
- 首图决定click率

**Key Design Elements**：
- 视觉吸引力第一（在瀑布流中竞争）
- 可以has少量文字（但不超过画面20%）
- 色彩鲜明但不俗
- 生活感/texture/氛围感

**Recommended Styles**：12 Sagmeister / 11 Build / 20 Neo Shen / 09 Experimental Jetset

**Scene Prompt Template**：
```
[风格DNA插入此处]
- Social media image for Xiaohongshu (RED)
- Vertical 3:4 (1080×1440px)
- Eye-catching in waterfall feed
- Minimal text overlay (under 20% of area)
- Vivid but tasteful colors
- Lifestyle/texture/atmosphere feel
```

---

## Combination Example

**scenario**：WeChat Cover，介绍一款AI编程工具，想要专业但has温度

**Step 1**：选style → 17 Takram（专业+温度）
**Step 2**：取Takram提示词DNA + WeChat Cover模板

```
Takram Japanese speculative design:
- Elegant concept prototypes and diagrams
- Soft tech aesthetic (rounded corners, gentle shadows)
- Charts and diagrams as art pieces
- Modest sophistication
- Neutral natural colors (beige, soft gray, muted green)
- Design as philosophical inquiry

Article cover image for WeChat subscription
- Landscape format, 2.35:1 aspect ratio (1200×510px)
- Bold visual impact, minimal text
- Moderate color saturation for white reading environment
- Must remain recognizable as thumbnail
- Clean composition with clear focal point

Content: An AI coding assistant tool, showing the concept of human-AI collaboration
in software development, warm and professional atmosphere
```

---

**Version**：v1.0
**Updated**：2026-02-13
