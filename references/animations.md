# Animations: Timeline Animation Engine

Read this when creating animation/motion design HTML. Principles, usage, and common patterns.

## Core Pattern: Stage + Sprite

Our animation system (`assets/animations.jsx`) provides a timeline-driven engine:

- **`<Stage>`**: Container for the entire animation, automatically provides auto-scale (fit viewport) + scrubber + play/pause/loop controls
- **`<Sprite start end>`**: Time segment. A Sprite is only visible during the time period from `start` to `end`. Internally, it can read its local progress `t` (0→1) via the `useSprite()` hook
- **`useTime()`**: Read the current global time (in seconds)
- **`Easing.easeInOut` / `Easing.easeOut` / ...**: Easing functions
- **`interpolate(t, from, to, easing?)`**: Interpolate based on t

This pattern is inspired by Remotion/After Effects, but lightweight and zero-dependency.

## Getting Started

```html
<script type="text/babel" src="animations.jsx"></script>
<script type="text/babel">
  const { Stage, Sprite, useTime, useSprite, Easing, interpolate } = window.Animations;

  function Title() {
    const { t } = useSprite();  // Local progress 0→1
    const opacity = interpolate(t, [0, 1], [0, 1], Easing.easeOut);
    const y = interpolate(t, [0, 1], [40, 0], Easing.easeOut);
    return (
      <h1 style={{ 
        opacity, 
        transform: `translateY(${y}px)`,
        fontSize: 120,
        fontWeight: 900,
      }}>
        Hello.
      </h1>
    );
  }

  function Scene() {
    return (
      <Stage duration={10}>  {/* 10-second animation */}
        <Sprite start={0} end={3}>
          <Title />
        </Sprite>
        <Sprite start={2} end={5}>
          <SubTitle />
        </Sprite>
        {/* ... */}
      </Stage>
    );
  }

  const root = ReactDOM.createRoot(document.getElementById('root'));
  root.render(<Scene />);
</script>
```

## Common Animation Patterns

### 1. Fade In / Fade Out

```jsx
function FadeIn({ children }) {
  const { t } = useSprite();
  const opacity = interpolate(t, [0, 0.3], [0, 1], Easing.easeOut);
  return <div style={{ opacity }}>{children}</div>;
}
```

**Note on range**: `[0, 0.3]` means the fade-in completes during the first 30% of the sprite's time, then maintains opacity=1.

### 2. Slide In

```jsx
function SlideIn({ children, from = 'left' }) {
  const { t } = useSprite();
  const progress = interpolate(t, [0, 0.4], [0, 1], Easing.easeOut);
  const offset = (1 - progress) * 100;
  const directions = {
    left: `translateX(-${offset}px)`,
    right: `translateX(${offset}px)`,
    top: `translateY(-${offset}px)`,
    bottom: `translateY(${offset}px)`,
  };
  return (
    <div style={{
      transform: directions[from],
      opacity: progress,
    }}>
      {children}
    </div>
  );
}
```

### 3. Character-by-Character Typewriter

```jsx
function Typewriter({ text }) {
  const { t } = useSprite();
  const charCount = Math.floor(text.length * Math.min(t * 2, 1));
  return <span>{text.slice(0, charCount)}</span>;
}
```

### 4. Number Counter

```jsx
function CountUp({ from = 0, to = 100, duration = 0.6 }) {
  const { t } = useSprite();
  const progress = interpolate(t, [0, duration], [0, 1], Easing.easeOut);
  const value = Math.floor(from + (to - from) * progress);
  return <span>{value.toLocaleString()}</span>;
}
```

### 5. Segmented Explanation (Typical Educational Animation)

```jsx
function Scene() {
  return (
    <Stage duration={20}>
      {/* Phase 1: Show the problem */}
      <Sprite start={0} end={4}>
        <Problem />
      </Sprite>

      {/* Phase 2: Show the approach */}
      <Sprite start={4} end={10}>
        <Approach />
      </Sprite>

      {/* Phase 3: Show the result */}
      <Sprite start={10} end={16}>
        <Result />
      </Sprite>

      {/* Caption visible throughout */}
      <Sprite start={0} end={20}>
        <Caption />
      </Sprite>
    </Stage>
  );
}
```

## Easing Functions

Preset easing curves:

| Easing | Characteristics | Use For |
|--------|----------------|---------|
| `linear` | Constant speed | Scrolling text, continuous animations |
| `easeIn` | Slow→Fast | Exit/disappear |
| `easeOut` | Fast→Slow | Entry/appear |
| `easeInOut` | Slow→Fast→Slow | Position changes |
| **`expoOut`** ⭐ | **Exponential ease-out** | **Anthropic-grade primary easing** (physical weight)|
| **`overshoot`** ⭐ | **Elastic bounce** | **Toggle / Button popup / Emphasis** |
| `spring` | Spring physics | Interactive feedback, geometric element return |
| `anticipation` | Reverse then forward | Emphasize action |

**Default primary easing is `expoOut`** (not `easeOut`) — see `animation-best-practices.md` §2.
Entry uses `expoOut`, exit uses `easeIn`, toggle uses `overshoot` — fundamental rules for Anthropic-grade animations.

## Pacing and Duration Guidelines

### Micro-interactions (0.1-0.3 seconds)
- Button hover
- Card expand
- Tooltip appearance

### UI Transitions (0.3-0.8 seconds)
- Page transitions
- Modal appearance
- List item addition

### Narrative Animations (2-10 seconds per segment)
- Concept explanation phase
- Data chart reveal
- Scene transition

### Single Narrative Segment Max 10 Seconds
Human attention is limited. 10 seconds per topic, then move to the next.

## Thinking Order for Animation Design

### 1. Content/Story First, Then Animation

**Wrong**: Want to make fancy animation first, then stuff content into it
**Correct**: First clarify what message to convey, then use animation to serve that message

Animation is **signal**, not **decoration**. A fade-in emphasizes "this is important, look here" — if everything fades in, the signal becomes ineffective.

### 2. Write Timeline by Scene

```
0:00 - 0:03   Problem appears (fade in)
0:03 - 0:06   Problem zooms/expands (zoom+pan)
0:06 - 0:09   Solution appears (slide in from right)
0:09 - 0:12   Solution explanation (typewriter)
0:12 - 0:15   Result demonstration (counter up + chart reveal)
0:15 - 0:18   Summary statement (static, 3 seconds to read)
0:18 - 0:20   CTA or fade out
```

Write the timeline first, then write components.

### 3. Assets First

Prepare images/icons/fonts needed for the animation **first**. Don't search for assets mid-creation — it breaks the flow.

## Common Issues

**Animation stuttering**
→ Usually layout thrashing. Use `transform` and `opacity`, don't animate `top`/`left`/`width`/`height`/`margin`. Browser GPU-accelerates `transform`.

**Animation too fast, hard to see**
→ Humans need 100-150ms to read a Chinese character, 300-500ms for a word. If telling a story with text, allow at least 3 seconds per sentence.

**Animation too slow, audience bored**
→ Interesting visual changes should be dense. Static frames over 5 seconds feel dull.

**Multiple animations interfering**
→ Use CSS `will-change: transform` to notify the browser in advance that an element will animate, reducing reflow.

**Recording to video**
→ Use the skill's built-in toolchain (one command for three formats): see `video-export.md`
- `scripts/render-video.js` — HTML → 25fps MP4 (Playwright + ffmpeg)
- `scripts/convert-formats.sh` — 25fps MP4 → 60fps MP4 + optimized GIF
- Want more precise frame rendering? Make render(t) a pure function, see `animation-pitfalls.md` item 5

## Integration with Video Tools

This skill creates **HTML animations** (running in browsers). If the final output is for video material:

- **Short animations/concept demos**: Use these methods for HTML animation → screen recording
- **Long videos/narratives**: This skill focuses on HTML animation; for long videos use AI video generation skills or professional video software
- **Motion graphics**: Professional After Effects/Motion Canvas more suitable

## About Libraries like Popmotion

If you truly need physics animations (spring, decay, keyframes with precise timing) that our engine can't handle, you can fallback to Popmotion:

```html
<script src="https://unpkg.com/popmotion@11.0.5/dist/popmotion.min.js"></script>
```

But **try our engine first**. It's sufficient for 90% of cases.
