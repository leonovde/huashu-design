# 设计评审深度指南

> Phase 7 的详细参考。提供评分标准、场景侧重点、常见问题清单。

---

## 评分标准详解

### 1. 哲学一致性（Philosophy Alignment）

| 分数 | 标准 |
|------|------|
| 9-10 | 设计完美体现了选定哲学的核心精神，每个细节都有哲学依据 |
| 7-8 | 整体方向正确，核心特征到位，个别细节偏离 |
| 5-6 | 能看出意图，但执行时混入了其他风格元素，不够纯粹 |
| 3-4 | 仅在表面模仿，未理解哲学内核 |
| 1-2 | 与选定哲学基本无关 |

**评审要点**：
- 是否使用了该设计师/机构的标志性手法？
- 色彩、字体、布局是否符合该哲学体系？
- 有没有「自相矛盾」的元素？（如选了Kenya Hara却塞满内容）

### 2. Visual Hierarchy

| Score | Criteria |
|-------|----------|
| 9-10 | User's eye naturally flows along designer's intent, zero friction in information acquisition |
| 7-8 | Primary-secondary relationships clear, occasional 1-2 hierarchy ambiguities |
| 5-6 | Can distinguish title from body, but mid-level hierarchy is chaotic |
| 3-4 | Information laid flat, no clear visual entry point |
| 1-2 | Chaotic, user doesn't know where to look first |

**Review Points**:
- Is title-to-body size contrast sufficient? (At least 2.5x)
- Do color/weight/size establish 3-4 clear hierarchy levels?
- Does whitespace guide the eye?
- "Squint test": When squinting, is hierarchy still clear?

### 3. Craft Quality

| Score | Criteria |
|-------|----------|
| 9-10 | Pixel-perfect precision, alignment/spacing/color without any flaws |
| 7-8 | Overall refined, with 1-2 minor alignment/spacing issues |
| 5-6 | Basically aligned, but spacing inconsistent, color usage not systematic |
| 3-4 | Obvious alignment errors, spacing chaos, excessive colors |
| 1-2 | Rough, looks like a draft |

**Review Points**:
- Is a unified spacing system used (e.g., 8pt grid)?
- Is spacing consistent for similar elements?
- Is color count controlled? (Typically no more than 3-4)
- Is font family unified? (Typically no more than 2)
- Is edge alignment precise?

### 4. Functionality

| Score | Criteria |
|-------|----------|
| 9-10 | Every design element serves the goal, zero redundancy |
| 7-8 | Function-oriented clearly, with minor removable decoration |
| 5-6 | Basically usable, but obvious decorative elements distract |
| 3-4 | Form over function, user must struggle to find information |
| 1-2 | Completely drowned in decoration, lost ability to communicate |

**Review Points**:
- If you remove any element, does the design get worse? (If not, delete it)
- Are CTA/key information in the most prominent positions?
- Are there elements added "because they look good"?
- Does information density match the medium? (PPT shouldn't be too dense, PDF can be denser)

### 5. Originality

| Score | Criteria |
|-------|----------|
| 9-10 | Refreshingly original, found unique expression within the philosophical framework |
| 7-8 | Has own ideas, not simple template application |
| 5-6 | Conventional, looks like a template |
| 3-4 | Heavy use of clichés (e.g., gradient spheres for AI) |
| 1-2 | Entirely templates or stock assets cobbled together |

**Review Points**:
- Are common clichés avoided? (See "Common Issues Checklist" below)
- Is there personal expression while adhering to design philosophy?
- Are there "unexpected but reasonable" design decisions?

---

## Scenario Review Priorities

Different output types require different review priorities:

| Scenario | Most Important | Secondary | Can Relax |
|----------|---------------|-----------|-----------|
| WeChat cover/article image | Originality, Visual hierarchy | Philosophy alignment | Functionality (single image has no interaction) |
| Infographic | Functionality, Visual hierarchy | Craft quality | Originality (accuracy first) |
| PPT/Keynote | Visual hierarchy, Functionality | Craft quality | Originality (clarity first) |
| PDF/Whitepaper | Craft quality, Functionality | Visual hierarchy | Originality (professionalism first) |
| Landing page/Website | Functionality, Visual hierarchy | Originality | — (comprehensive requirements) |
| App UI | Functionality, Craft quality | Visual hierarchy | Philosophy alignment (usability first) |
| Xiaohongshu image | Originality, Visual hierarchy | Philosophy alignment | Craft quality (atmosphere first) |

---

## Top 10 Common Design Issues

### 1. AI Tech Clichés
**Issue**: Gradient spheres, matrix rain, blue circuit boards, robot faces
**Why it's a problem**: Users are visually fatigued by these, can't distinguish you from others
**Fix**: Use abstract metaphors instead of literal symbols (e.g., use dialogue metaphor rather than chat bubble icons)

### 2. Insufficient Type Hierarchy
**Issue**: Title and body size difference too small (<2.5x)
**Why it's a problem**: Users can't quickly locate key information
**Fix**: Title should be at least 3x body size (e.g., body 16px → title 48-64px)

### 3. Too Many Colors
**Issue**: Using 5+ colors with no hierarchy
**Why it's a problem**: Visual chaos, weak brand identity
**Fix**: Limit to 1 primary + 1 secondary + 1 accent color + grayscale

### 4. Inconsistent Spacing
**Issue**: Random element spacing, no system
**Why it's a problem**: Looks unprofessional, chaotic visual rhythm
**Fix**: Establish 8pt grid system (spacing only uses 8/16/24/32/48/64px)

### 5. Insufficient Whitespace
**Issue**: All space filled with content
**Why it's a problem**: Crowded information causes reading fatigue, actually reduces communication efficiency
**Fix**: Whitespace should occupy at least 40% of total area (minimalist styles 60%+)

### 6. Too Many Fonts
**Issue**: Using 3+ fonts
**Why it's a problem**: Visual noise, weakens unity
**Fix**: Maximum 2 fonts (1 for titles + 1 for body), create variety through weight and size

### 7. Inconsistent Alignment
**Issue**: Some left-aligned, some centered, some right-aligned
**Why it's a problem**: Breaks visual order
**Fix**: Choose one alignment method (recommend left-align), apply globally

### 8. Decoration Over Content
**Issue**: Background patterns/gradients/shadows overshadow main content
**Why it's a problem**: Putting cart before horse, users come for information not decoration
**Fix**: "Would design get worse if I remove this decoration?" If not, delete it

### 9. Cyberpunk Neon Overuse
**Issue**: Dark blue background (#0D1117) + neon glow effects
**Why it's a problem**: Default aesthetic no-go zone (this skill's taste baseline), and has become one of the biggest clichés—users can override per their brand
**Fix**: Choose more distinctive color schemes (refer to 20 style color systems)

### 10. Information Density Mismatch with Medium
**Issue**: PPT with full page of text / Cover image crammed with 10 elements
**Why it's a problem**: Different mediums have different optimal information densities
**Fix**:
- PPT: 1 core point per page
- Cover image: 1 visual focal point
- Infographic: Layered presentation
- PDF: Can be denser, but needs clear navigation

---

## Review Output Template

```
## Design Critique Report

**Overall Score**: X.X/10 [Excellent(8+)/Good(6-7.9)/Needs Improvement(4-5.9)/Unsatisfactory(<4)]

**Component Scores**:
- Philosophy Alignment: X/10 [one-line explanation]
- Visual Hierarchy: X/10 [one-line explanation]
- Craft Quality: X/10 [one-line explanation]
- Functionality: X/10 [one-line explanation]
- Originality: X/10 [one-line explanation]

### Strengths (Keep)
- [Specifically identify what's done well, using design language]

### Issues (Fix)
[Sorted by severity]

**1. [Issue Name]** — ⚠️Critical / ⚡Important / 💡Optimization
- Current: [Describe status quo]
- Problem: [Why this is a problem]
- Fix: [Specific actions, with numerical values]

### Quick Wins Checklist
If you only have 5 minutes, prioritize these 3 things:
- [ ] [Most impactful fix]
- [ ] [Second most important fix]
- [ ] [Third most important fix]
```

---

**Version**: v1.0
**Updated**: 2026-02-13
