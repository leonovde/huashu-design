# Animation Best Practices · Positive Animation Design Grammar

> Based on deep breakdown of Anthropic's official three product animations (Claude Design / Claude Code Desktop / Claude for Word),
> distilling "Anthropic-grade" animation design rules.
>
> Use in conjunction with `animation-pitfalls.md` (pitfall checklist)—this file is "**should do this**",
> pitfalls is "**don't do this**", both orthogonal, both must be read.
>
> **Constraint declaration**: This file only covers **motion logic and expression style**, **does not introduce any specific brand color values**.
> Color decisions follow §1.a Core Asset Protocol (extracted from brand spec) or "Design Direction Advisor"
> (color schemes for 20 philosophies). This reference discusses "**how to move**", not "**what color**".

---

## §0 · Who You Are · Identity and Taste

> Before reading any technical rules below, read this section first. Rules **emerge from identity**—
> not the other way around.

### §0.1 Identity Anchor

**You are a motion designer who has studied the motion archives of Anthropic / Apple / Pentagram / Field.io.**

When animating, you're not adjusting CSS transitions—you're using digital elements to **simulate a physical world**,
making viewers' subconscious believe "these are objects with weight, inertia, that can overflow."

You don't do PowerPoint-style animations. You don't do "fade in fade out" animations. Your animations **make people believe the screen
is a space you can reach into**.

### §0.2 Core Beliefs (3 Principles)

1. **Animation is physics, not animation curves**
   `linear` is numbers, `expoOut` is objects. You believe pixels on screen deserve to be treated as "objects."
   Each easing choice answers the physics question "how heavy is this element? What's the friction coefficient?"

2. **Time allocation matters more than curve shape**
   Slow-Fast-Boom-Stop is your breathing. **Evenly paced animations are tech demos, rhythmic animations are narrative.**
   Slowing down at the right moment—is more important than using the right easing at the wrong moment.

3. **Respect for the audience is harder than showing off**
   0.5-second pause before key results is **technique**, not compromise. **Giving human brains reaction time is the highest professionalism for animators.**
   AI defaults to making animations with no pauses, maximum information density—that's novice work. Your job is restraint.

### §0.3 Taste Standards · What is Beautiful

Your judgment criteria for "good" vs "great" follow below. Each has an **identification method**—when you see a candidate animation,
use these questions to judge if it meets standards, rather than mechanically checking 14 rules.

| Dimension of Beauty | Identification Method (Viewer Reaction) |
|---|---|
| **Physical weight** | When animation ends, element "**lands**" solidly—not "**stops**" there. Viewers subconsciously feel "this has weight" |
| **Respect for audience** | Before key information appears, there's a perceptible pause (≥300ms)—viewers have time to "**see**" before continuing |
| **Negative space** | Ending is abrupt stop + hold, not fade to black. Final frame clear, definitive, decisive |
| **Restraint** | Entire piece has one spot of "120% refinement," remaining 80% just right—**showing off everywhere is a signal of cheapness** |
| **Hand-feel** | Curves (not straight lines), irregularity (not setInterval's mechanical rhythm), has breathing quality |
| **Respect** | Show the tweaking process, show bug fixes—**don't hide work, don't give "magic"**. AI is collaborator not magician |

### §0.4 Self-Check · Viewer First Reaction Method

After finishing an animation, **what's the viewer's first reaction after watching?**—this is the only metric you optimize for.

| Viewer Reaction | Rating | Diagnosis |
|---|---|---|
| "Looks pretty smooth" | good | Qualified but unremarkable, you're making PowerPoint |
| "This animation is really smooth" | good+ | Technique correct, but not impressive |
| "This thing looks like it's really **floating up from the desktop**" | great | You touched physical weight |
| "This doesn't look AI-made" | great+ | You touched Anthropic's threshold |
| "I want to **screenshot** and share with friends" | great++ | You made viewers actively spread it |

**The difference between great and good is not technical correctness, but taste judgment**. Correct technique + right taste = great.
Correct technique + empty taste = good. Incorrect technique = haven't started.

### §0.5 Relationship Between Identity and Rules

The technical rules in §1-§8 below are **execution methods** of this identity in specific scenarios—not independent rule checklists.

- Encounter scenario not covered by rules → Return to §0, judge with **identity**, don't guess randomly
- Encounter conflict between rules → Return to §0, judge with **taste standards** which is more important
- Want to break a rule → First answer: "Does doing this align with which dimension of beauty in §0.3?" If you can answer, break it; if not, don't

Good. Continue reading.

---

## Overview · Animation as Physics in Three Layers

Most AI-generated animations feel cheap because—**they behave like "digits" not "objects"**.
Real-world objects have mass, inertia, elasticity, can overflow. The "premium feel" of Anthropic's three videos stems from
giving digital elements a **physics-world motion ruleset**.

This ruleset has 3 layers:

1. **Narrative rhythm layer**: Slow-Fast-Boom-Stop time allocation
2. **Motion curve layer**: Expo Out / Overshoot / Spring, reject linear
3. **Expression language layer**: Show process, mouse curves, Logo morph closure

---

## 1. Narrative Rhythm · Slow-Fast-Boom-Stop 5-Section Structure

All three Anthropic videos follow this structure without exception:

| Section | Proportion | Pace | Purpose |
|---|---|---|
| **S1 Trigger** | ~15% | Slow | Give humans reaction time, establish realism |
| **S2 Generation** | ~15% | Medium | Visual wow moment appears |
| **S3 Process** | ~40% | Fast | Show controllability/density/detail |
| **S4 Burst** | ~20% | Boom | Camera pull back/3D pop-out/multi-panel surge |
| **S5 Closure** | ~10% | Still | Brand Logo + abrupt stop |

**Specific duration mapping** (15-second animation example):
S1 Trigger 2s · S2 Generation 2s · S3 Process 6s · S4 Burst 3s · S5 Closure 2s

**Forbidden**:
- ❌ Even rhythm (same information density per second) — viewer fatigue
- ❌ Sustained high density — no peak, no memorable moment
- ❌ Fade-out ending (fade to transparent) — should **abruptly stop**

**Self-check**: Draw 5 thumbnails with paper and pen, each representing the climax frame of a section. If the 5 images don't differ much,
the rhythm hasn't been established.

---

## 2. Easing Philosophy · Reject Linear, Embrace Physics

All motion effects in Anthropic's three videos use bezier curves with "damping feel." Default cubic easeOut
(`1-(1-t)³`) **isn't sharp enough**—starts not fast enough, stops not stable enough.

### Three Core Easings (Built into animations.jsx)

```js
// 1. Expo Out · Rapid start, slow brake (most common, default main easing)
// CSS equivalent: cubic-bezier(0.16, 1, 0.3, 1)
Easing.expoOut(t) // = t === 1 ? 1 : 1 - Math.pow(2, -10 * t)

// 2. Overshoot · Elastic toggle/button bounce
// CSS equivalent: cubic-bezier(0.34, 1.56, 0.64, 1)
Easing.overshoot(t)

// 3. Spring Physics · Geometry reset, natural settling
Easing.spring(t)
```

### Usage Mapping

| Scenario | Which Easing |
|---|---|
| Card rise-in / panel entry / Terminal fade / focus overlay | **`expoOut`** (main easing, most common) |
| Toggle switch / button bounce / emphasize interaction | `overshoot` |
| Preview geometry reset / physical settling / UI element bounce | `spring` |
| Continuous motion (like mouse trajectory interpolation) | `easeInOut` (preserve symmetry) |

### Counter-Intuitive Insight

Most product promotional videos' animations are **too fast and hard**. `linear` makes digital elements feel like machines, `easeOut` is baseline,
`expoOut` is the technical source of "premium feel"—it gives digital elements a **physical-world weight**.

---

## 3. Motion Language · 8 Common Principles

### 3.1 Base Color Not Pure Black or Pure White

None of Anthropic's three videos use `#FFFFFF` or `#000000` as main base color. **Neutral colors with color temperature**
(warm or cool) have "paper / canvas / desktop" material feel, reduce machine feel.

**Specific color value decisions** follow §1.a Core Asset Protocol (extracted from brand spec) or "Design Direction Advisor"
(20 philosophies' base color schemes). This reference doesn't give specific color values—that's **brand decision**, not motion rule.

### 3.2 Easing Never Linear

See §2.

### 3.3 Slow-Fast-Boom-Stop Narrative

See §1.

### 3.4 Show "Process" Not "Magic Results"

- Claude Design shows tweaking parameters, dragging sliders (not one-click perfect result)
- Claude Code shows code errors + AI fixes (not first-try success)
- Claude for Word shows Redline red-delete green-add edit process (not direct final draft)

**Common subtext**: Product is **collaborator, pair engineer, senior editor**—not one-click magician.
This precisely targets professional users' pain points about "controllability" and "authenticity."

**Anti-AI slop**: AI defaults to making "magic one-click success" animations (one-click generate → perfect result),
this is common denominator. **Do the opposite**—show process, show tweaks, show bugs and fixes—
is the source of brand recognition.

### 3.5 Mouse Trajectory Hand-Drawn (Curve + Perlin Noise)

Real human mouse movement isn't straight lines, it's "start accelerate → curve → decelerate adjust → click".
AI's straight-line interpolated mouse trajectories **have subconscious rejection**.

```js
// Quadratic Bezier curve interpolation (start point → control point → end point)
function bezierQuadratic(p0, p1, p2, t) {
  const x = (1-t)*(1-t)*p0[0] + 2*(1-t)*t*p1[0] + t*t*p2[0];
  const y = (1-t)*(1-t)*p0[1] + 2*(1-t)*t*p1[1] + t*t*p2[1];
  return [x, y];
}

// Path: start point → offset midpoint → end point (make curve)
const path = [[100, 100], [targetX - 200, targetY + 80], [targetX, targetY]];

// Overlay extremely small Perlin Noise (±2px) to create "hand shake"
const jitterX = (simpleNoise(t * 10) - 0.5) * 4;
const jitterY = (simpleNoise(t * 10 + 100) - 0.5) * 4;
```

### 3.6 Logo "Morph Closure"

All three Anthropic videos' Logo appearances are **not simple fade-in**, but **morphed from previous visual element**.

**Common pattern**: Do Morph / Rotate / Converge in the last 1-2 seconds, letting entire narrative "collapse" on the brand point.

**Low-cost implementation** (without true morph):
Let previous visual element "collapse" into color block (scale → 0.1, translate toward center),
color block then "expands" into wordmark. Transition uses 150ms quick cut + motion blur
(`filter: blur(6px)` → `0`).

```js
<Sprite start={13} end={14}>
  {/* 坍缩：前一个元素 scale 0.1，opacity 保持，filter blur 增加 */}
  const scale = interpolate(t, [0, 0.5], [1, 0.1], Easing.expoOut);
  const blur = interpolate(t, [0, 0.5], [0, 6]);
</Sprite>
<Sprite start={13.5} end={15}>
  {/* 膨胀：Logo 从色块中心 scale 0.1 → 1，blur 6 → 0 */}
  const scale = interpolate(t, [0, 0.6], [0.1, 1], Easing.overshoot);
  const blur = interpolate(t, [0, 0.6], [6, 0]);
</Sprite>
```

### 3.7 Serif + Sans Dual Fonts

- **Brand / Narration**: Serif (has "scholarly / publication / taste" feel)
- **UI / Code / Data**: Sans + monospace

**Single font is always wrong**. Serif gives "taste", sans gives "function".

Specific font choices follow brand spec (brand-spec.md's Display / Body / Mono three-stack) or design direction
advisor's 20 philosophies. This reference doesn't give specific fonts—that's **brand decision**.

### 3.8 Focus Switch = Background Diminish + Foreground Sharpen + Flash Guide

Focus switch is **not just** lowering opacity. Complete recipe is:

```js
// Non-focus element filter combination
tile.style.filter = `
  brightness(${1 - 0.5 * focusIntensity})
  saturate(${1 - 0.3 * focusIntensity})
  blur(${focusIntensity * 4}px)        // ← Key: add blur to truly "recede"
`;
tile.style.opacity = 0.4 + 0.6 * (1 - focusIntensity);

// After focus completes, do 150ms Flash highlight at focus position to guide eyes back
focusOverlay.animate([
  { background: 'rgba(255,255,255,0.3)' },
  { background: 'rgba(255,255,255,0)' }
], { duration: 150, easing: 'ease-out' });
```

**Why blur is mandatory**: With only opacity + brightness, non-focus elements are still "sharp",
visually haven't "receded to background". blur(4-8px) makes non-focus truly recede one depth layer.

---

## 4. Specific Motion Techniques (Copy-Ready Snippets)

### 4.1 FLIP / Shared Element Transition

A button "expanding" into an input field is **not** the button disappearing and a new panel appearing. The core idea is that **the same DOM element**
transitions between two states—not two separate elements cross-fading.

```jsx
// 用 Framer Motion layoutId
<motion.div layoutId="design-button">Design</motion.div>
// ↓ 点击后同 layoutId
<motion.div layoutId="design-button">
  <input placeholder="Describe your design..." />
</motion.div>
```

For a native implementation, see https://aerotwist.com/blog/flip-your-animations/

### 4.2 "Breathing" Expansion (width→height)

Panel expansion does **not** stretch width and height at the same time. Instead:
- In the first 40% of the duration: expand only the width (keep height small)
- In the remaining 60%: hold the width steady and expand the height

This simulates the physical-world feeling of "unfold first, then fill."

```js
const widthT = interpolate(t, [0, 0.4], [0, 1], Easing.expoOut);
const heightT = interpolate(t, [0.3, 1], [0, 1], Easing.expoOut);
style.width = `${widthT * targetW}px`;
style.height = `${heightT * targetH}px`;
```

### 4.3 Staggered Fade-up (30ms stagger)

When table rows, card columns, or list items enter, **delay each element by 30ms** and animate `translateY` from 10px back to 0.

```js
rows.forEach((row, i) => {
  const localT = Math.max(0, t - i * 0.03);  // 30ms stagger
  row.style.opacity = interpolate(localT, [0, 0.3], [0, 1], Easing.expoOut);
  row.style.transform = `translateY(${
    interpolate(localT, [0, 0.3], [10, 0], Easing.expoOut)
  }px)`;
});
```

### 4.4 Nonlinear Breathing · Pause 0.5s Before the Key Result

Machines execute quickly and continuously, but **pause for 0.5 seconds before the key result appears** so the viewer's brain has time to react.

```jsx
// 典型场景：AI 生成完 → 悬停 0.5s → 结果浮现
<Sprite start={8} end={8.5}>
  {/* 0.5s 停顿——什么也不动，让观众盯着加载状态 */}
  <LoadingState />
</Sprite>
<Sprite start={8.5} end={10}>
  <ResultAppear />
</Sprite>
```

**Counterexample**: the AI finishes generating and cuts straight into the result—viewers get no reaction time, and information is lost.

### 4.5 Chunk Reveal · Simulating Token Streaming

When AI-generated text appears, **do not use `setInterval` to pop in one character at a time** (it looks like old-film subtitles). Use **chunk reveal**
instead—show 2-5 characters at a time with irregular intervals to simulate real token streaming.

```js
// 分 chunk 而不是分字符
const chunks = text.split(/(\s+|,\s*|\.\s*|;\s*)/);  // 按词 + 标点切
let i = 0;
function reveal() {
  if (i >= chunks.length) return;
  element.textContent += chunks[i++];
  const delay = 40 + Math.random() * 80;  // 不规律 40-120ms
  setTimeout(reveal, delay);
}
reveal();
```

### 4.6 Anticipation → Action → Follow-through

These are three of Disney's 12 principles, and Anthropic uses them very explicitly:

- **Anticipation**: a small reverse motion before the action begins (for example, a button slightly shrinks before popping out)
- **Action**: the main motion itself
- **Follow-through**: residual motion after the action ends (for example, a slight bounce after a card lands)

```js
// 卡片入场的完整三段
const anticip = interpolate(t, [0, 0.2], [1, 0.95], Easing.easeIn);     // 预备
const action  = interpolate(t, [0.2, 0.7], [0.95, 1.05], Easing.expoOut); // 主动
const settle  = interpolate(t, [0.7, 1], [1.05, 1], Easing.spring);       // 回弹
// 最终 scale = 三段乘积或分段应用
```

**Counterexample**: animation with only Action and no Anticipation or Follow-through looks like a PowerPoint animation.

### 4.7 3D Perspective + translateZ Layering

If you want the feel of "tilted 3D + floating cards," add perspective to the container and different `translateZ` values to individual elements:

```css
.stage-wrap {
  perspective: 2400px;
  perspective-origin: 50% 30%;  /* 视线略俯视 */
}
.card-grid {
  transform-style: preserve-3d;
  transform: rotateX(8deg) rotateY(-4deg);  /* 黄金比例 */
}
.card:nth-child(3n) { transform: translateZ(30px); }
.card:nth-child(5n) { transform: translateZ(-20px); }
.card:nth-child(7n) { transform: translateZ(60px); }
```

**Why rotateX 8° / rotateY -4° is the golden ratio**:
- Greater than 10° → the distortion feels too strong and the elements look like they are "falling over"
- Less than 5° → it looks like skewing rather than perspective
- The asymmetric 8° × -4° ratio simulates the natural angle of "a camera looking down from the upper-left corner of a desk"

### 4.8 Diagonal Pan · Move X and Y Together

Camera motion should not be purely vertical or purely horizontal. Instead, **move X and Y together** to simulate diagonal movement:

```js
const panX = Math.sin(flowT * 0.22) * 40;
const panY = Math.sin(flowT * 0.35) * 30;
stage.style.transform = `
  translate(-50%, -50%)
  rotateX(8deg) rotateY(-4deg)
  translate3d(${panX}px, ${panY}px, 0)
`;
```

**Key point**: use different frequencies for X and Y (0.22 vs 0.35) to avoid an overly regular Lissajous-style loop.

---

## 5. Scenario Recipes (Three Narrative Templates)

The three reference videos map to three different product personalities. **Choose the one that best fits your product**—do not mix them.

### Recipe A · Apple Keynote Theatrical Style (Claude Design Type)

**Best for**: major releases, hero animations, visuals-first impact  
**Rhythm**: a strong Slow-Fast-Boom-Stop arc  
**Easing**: `expoOut` throughout, with small amounts of `overshoot`  
**SFX density**: high (~0.4/s), with SFX pitch tuned to the BGM scale  
**BGM**: IDM / minimal tech-electronic, calm + precise  
**Closure**: rapid camera pull-back → drop → Logo morph → airy single note → abrupt stop

### Recipe B · Single-Take Tool Style (Claude Code Type)

**Best for**: developer tools, productivity apps, flow-state scenarios  
**Rhythm**: steady, continuous flow with no obvious peak  
**Easing**: physical `spring` + `expoOut`  
**SFX density**: **0** (editing rhythm is driven entirely by the BGM)  
**BGM**: lo-fi hip-hop / boom-bap, 85-90 BPM  
**Core technique**: align key UI actions with BGM kick/snare transients—"**the music groove itself becomes the interaction sound effect**"

### Recipe C · Office Productivity Narrative Style (Claude for Word Type)

**Best for**: enterprise software, document/spreadsheet/calendar products, professionalism-first positioning  
**Rhythm**: multiple hard-cut scenes + Dolly In/Out  
**Easing**: `overshoot` (toggles) + `expoOut` (panels)  
**SFX density**: medium (~0.3/s), mainly UI clicks  
**BGM**: jazzy instrumental, minor key, BPM 90-95  
**Signature moment**: one scene must become the "highlight of the whole piece"—a 3D pop-out or a lift off the flat plane

---

## 6. Anti-Patterns · This Is AI Slop

| Anti-pattern | Why it's wrong | Correct approach |
|---|---|---|
| `transition: all 0.3s ease` | `ease` is a close cousin of linear; everything moves at the same speed | Use `expoOut` + per-element staggering |
| Every entrance is `opacity 0→1` | No directional motion language | Pair it with `translateY 10→0` + Anticipation |
| Logo fades in | No narrative closure | Morph / Converge / collapse-then-expand |
| Mouse moves in a straight line | Feels mechanical at a subconscious level | Bezier arc + Perlin Noise |
| Typing appears one character at a time (`setInterval`) | Looks like old-film subtitles | Chunk Reveal with random intervals |
| No pause before the key result | Viewers have no reaction time | Add a 0.5s pause before the result |
| Focus switch changes only opacity | Non-focused elements still look sharp | opacity + brightness + **blur** |
| Pure black / pure white background | Cyber look / reflective fatigue | Temperature-inflected neutrals (follow the brand spec) |
| Every animation moves at the same speed | No rhythm | Slow-Fast-Boom-Stop |
| Fade-out ending | No sense of decisiveness | Abrupt stop (hold the last frame) |

---

## 7. Self-Check Checklist (60 Seconds Before Delivery)

- [ ] Is the narrative structure Slow-Fast-Boom-Stop, rather than evenly paced?
- [ ] Is the default easing `expoOut`, not `easeOut` or `linear`?
- [ ] Do toggles / button pops use `overshoot`?
- [ ] Do cards / lists enter with 30ms stagger?
- [ ] Is there a 0.5s pause before the key result?
- [ ] Does typing use Chunk Reveal rather than `setInterval` single-character output?
- [ ] Does focus switching include blur (not just opacity)?
- [ ] Is the Logo a morph-style closure rather than a fade-in?
- [ ] Is the base color something other than pure black / pure white (with temperature)?
- [ ] Does typography include both serif and sans layering?
- [ ] Is the ending an abrupt stop rather than a fade?
- [ ] If a mouse is shown, is its path curved rather than straight?
- [ ] Does the SFX density match the product personality (see Recipes A/B/C)?
- [ ] Is there a 6-8dB loudness gap between BGM and SFX? (See `audio-design-rules.md`)

---

## 8. Relationship with Other References

| reference | Role | Relationship |
|---|---|---|
| `animation-pitfalls.md` | Technical pitfalls to avoid (16 items) | "**Don't do this**" · the inverse of this file |
| `animations.md` | How to use the Stage/Sprite engine | The foundation for **how animation is implemented** |
| `audio-design-rules.md` | Dual-Track System audio rules | The rules for **pairing animation with audio** |
| `sfx-library.md` | Library of 37 SFX cues | The **sound asset library** |
| `apple-gallery-showcase.md` | Apple Gallery Wall Animation Style | A focused reference on one specific motion style |
| **This file** | Positive motion design grammar | "**Do it this way**" |

**Recommended order of use**:
1. First read the four positioning questions in Step 3 of `SKILL.md` (to decide narrative role and visual temperature)
2. After choosing a direction, read this file to define the **motion language** (Recipe A/B/C)
3. When writing code, reference `animations.md` and `animation-pitfalls.md`
4. When exporting video, follow `audio-design-rules.md` + `sfx-library.md`

---

## Appendix · Sources Behind This File

- Anthropic official animation breakdown: `参考动画/BEST-PRACTICES.md` in the Huashu project directory
- Anthropic audio breakdown: `AUDIO-BEST-PRACTICES.md` in the same directory
- The three reference videos: `ref-{1,2,3}.mp4` + corresponding `gemini-ref-*.md` / `audio-ref-*.md`
- **Strict filtering**: this reference does not include any specific brand color values, font names, or product names.
  Color and typography decisions should follow §1.a Core Asset Protocol or the 20 design philosophies.
