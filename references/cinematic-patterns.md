# Cinematic Patterns · Workflow Demo Best Practices

> 5 key patterns for upgrading from "PowerPoint animation" to "product launch cinematic."
> Distilled from April 2026 "Talking about Skills" deck's two cinematic demos (Nuwa workflow + Darwin workflow), tested reproducible.

---

## 0 · What Problem Does This Document Solve

When you need to create a "demo animation demonstrating a workflow" (typical scenarios: skill workflows, product onboarding, API call flows, agent task execution), there are two common approaches:

| Paradigm | What It Looks Like | Consequence |
|---|---|---|
| **PowerPoint Animation** (poor) | step 1 fade in → step 2 fade in → step 3 fade in, 4 boxes displayed on screen simultaneously | Viewers feel "it's just a PPT with fade effects," no wow moment |
| **Cinematic** (good) | Scene-based, focus on one thing at a time, scenes connected by dissolve / focus pull / morph | Viewers feel "this is a product launch video segment," want to screenshot and share |

The root difference is **not animation technique**, but **narrative paradigm**. This document explains how to upgrade from the former to the latter.

---

## 1 · Five Core Patterns

### Pattern A · Dashboard + Cinematic Overlay Dual-Layer Structure

**Problem**: Pure cinematic defaults to black screen + a ▶ button, if user flips to this page and doesn't click, sees nothing.

**Solution**:
```
DEFAULT state (always visible): Complete static workflow dashboard
  └── Viewer understands at a glance how this skill / workflow runs

CLICK ▶ triggered (overlay floats up): 22-second cinematic
  └── Automatically fades back to DEFAULT after completion

```

**Implementation points**:
- `.dash` default visible, `.cinema` default `opacity: 0; pointer-events: none`
- `.play-cta` is small gold button in bottom-right (not central large overlay)
- Click → `cinema.classList.add('show')` + `dash.classList.add('hide')`
- Use `requestAnimationFrame` for one playthrough (not loop), `endCinematic()` reverses state after completion

**Anti-pattern**: Default = central large ▶ overlay covering everything, page is blank before clicking.

---

### Pattern B · Scene-based, NOT Step-based

**Problem**: Breaking animation into "step 1 displays → step 2 displays → ..." is PowerPoint thinking.

**Solution**: Break into 5 scenes, each scene is an **independent shot**, full screen focuses on one thing:

| Scene Type | Purpose | Duration |
|---|---|---|
| 1 · Invoke | User input trigger (terminal typewriter) | 3-4s |
| 2 · Process | Core workflow visualization (unique visual language) | 5-6s |
| 3 · Result/Insight | Extracted key output (visualization) | 4-5s |
| 4 · Output | Actual deliverable display (file / diff / numbers) | 3-4s |
| 5 · Hero Reveal | Closing hero moment (large type + value proposition) | 4-5s |

**Total duration ≈ 22 seconds**—this is a tested golden length:
- Shorter than 18s: PM hasn't gotten into it yet before it ends
- Longer than 25s: Loses patience
- 22s is just enough to "hook → unfold → close → leave impression"

**Implementation points**:
- `T = { DURATION: 22.0, s1_in: [0, 0.7], s2_in: [3.8, 4.6], ... }` global timeline
- Single `requestAnimationFrame(render)` handles all scene opacity / transform calculations
- Don't use setTimeout chains (easy to break, hard to debug)
- Easing must use `expoOut` / `easeOut` / cubic-bezier, **forbid linear**

---

### Pattern C · Each Demo Must Have Independent Visual Language

**Problem**: After finishing first cinematic, get lazy and reuse same template for second one (same orbit + pentagon + typewriter + hero type), only changed copy.

**Consequence**: Viewers discover two skills "look identical," equivalent to saying "these two skills have no difference."

**Solution**: Each workflow has different core metaphor, visual language must differ.

**Comparison cases**:

| Dimension | Nuwa (Distillation) | Darwin (Optimization skill) |
|---|---|---|
| Core metaphor | Collect → Distill → Write | Loop → Evaluate → Ratchet |
| Visual motion | Floating / Radial / Pentagon | Cycle / Ascend / Compare |
| Scene 2 | 3D Orbit · 8 files floating in perspective ellipse | Spin Loop · tokens run 5 laps on 6-node ring |
| Scene 3 | Pentagon · 5 tokens radiate from center | v1 vs v5 · Side-by-side diff (red vs gold) |
| Scene 4 | SKILL.md typewriter | Hill-Climb · Full-screen curve drawing |
| Scene 5 hero | "21 minutes" serif italic large type | Rotating gear ⚙ + "KEPT +1.1" gold tag |

**Judgment standard**: Cover the copy, look only at visuals, can you tell which demo this is? If not, it's laziness.

---

### Pattern D · Use AI-Generated Real Assets, Not Emoji or Hand-Drawn SVG

**Problem**: 3D orbit / gallery needs asset fragments floating, emoji (📚🎤) are ugly and brandless, hand-drawn SVG book spines never look like real books.

**Solution**: Use `huashu-gpt-image` to run one 4×2 grid large image (8 theme-related items · white background · 60px breathing space · unified style), use `extract_grid.py --mode bbox` to extract as 8 independent transparent PNGs.

**Prompt key points** (detailed prompt patterns see `huashu-gpt-image` skill):
- IP anchor ("1960s Caltech archive aesthetic" / "Hearthstone-style consistent treatment")
- White background (easier to extract, gray background has better atmosphere but difficult for transparent extraction)
- 4×2 not 5×5 (avoid last row compression bug)
- Persona finishing ("You are a Wired magazine curator preparing an exhibition photo")

**Anti-pattern**: Use emoji as icons, use CSS silhouettes instead of product images.

---

### Pattern E · BGM + SFX Dual-Track System

**Problem**: Only animation without sound, viewers subconsciously feel "this feels like a broke demo."

**Solution**: BGM long audio + 11 SFX cues.

**Universal SFX cue recipe** (applicable to workflow demos):

| Timepoint | SFX | Trigger Scenario |
|---|---|---|
| 0.10s | whoosh | Terminal rises from bottom |
| 3.0s | enter | Typewriter complete, press enter |
| 4.0s | slide-in | Scene 2 elements enter |
| 5-9s × 5 times | sparkle | Key process nodes (each generation / each token / each data point) |
| 14s | click | Switch to output scene |
| 17.8s | logo-reveal | Hero reveal moment |
| typewriter | type | Trigger every 2 characters (don't make density too high) |

**Frequency separation**: BGM volume 0.32 (low-freq ambient), SFX volume 0.55 (mid-high freq punch), sparkle 0.7 (should be noticeable), logo-reveal 0.85 (strongest hero moment).

**User control**:
- Must have ▶ start overlay (browser autoplay restriction)
- Small mute button in top-right (user can mute anytime)
- Don't make it "auto-sound when scrolling to page"

---

## 2 · Static Dashboard Design Points

Dashboard is Layer 1 of dual-layer structure, PM can understand this skill without clicking ▶.

**Layout**: 3-column grid (or 1 large + 2 small), each panel solves one question:

| Panel Type | What Question It Solves | Examples |
|---|---|---|
| **Pipeline / Flow Diagram** | "What is this skill's workflow?" | Nuwa 4-stage pipeline · Darwin autoresearch loop |
| **Snapshot / State** | "What does real output data look like?" | Darwin 8-dimension rubric snapshot |
| **Trajectory / Evolution** | "How does it change after multiple runs?" | Darwin 5-generation hill-climb curve |
| **Examples / Gallery** | "What has already been produced?" | Nuwa 21 personas gallery |
| **Strip · Example I/O** | "Input what → Output what" | Nuwa example strip: `› nuwa distill Feynman → feynman.skill (21 min)` |

**Key constraints**:
- Information density must be sufficient (each panel carries differentiated information)
- But don't stuff data slop (every number must have meaning)
- Color scheme consistent with cinematic (same color family, smooth transition)

---

## 3 · Debugging and Development Tools

Any long animation must have three dev tools, otherwise debugging will explode.

### Tool 1 · `?seek=N` Freeze to Nth Second

```js
const seek = parseFloat(params.get('seek'));
if (!isNaN(seek)) {
  started = true; muted = true;
  frozenT = seek;  // render() uses this t instead of elapsed
  cinema.classList.add('show'); dash.classList.add('hide');
}

// In render():
let t = frozenT !== null ? frozenT : (elapsed % T.DURATION);
```

Usage: `http://.../slide.html?seek=12` directly see frame at 12s, don't wait for playback.

### Tool 2 · `?autoplay=1` Skip ▶ Overlay

Convenient for playwright automatic screenshot testing, also for forcing start when embedded in iframe.

### Tool 3 · Manual REPLAY Button

Small button in top-right, user/debugging can replay any number of times. CSS:

```css
.replay{position:absolute;top:18px;right:18px;background:rgba(212,165,116,0.1);
  border:1px solid rgba(212,165,116,0.3);color:#D4A574;
  font-family:monospace;font-size:10px;letter-spacing:.28em;text-transform:uppercase;
  padding:6px 12px;border-radius:1px;cursor:pointer;backdrop-filter:blur(6px);z-index:6}
```

---

## 4 · iframe Embedding Pitfalls (If Cinematic Is Embedded in Deck)

### Pitfall 1 · Parent Window's Click Zone Intercepts iframe Internal Buttons

If deck index.html added "left/right 22vw transparent click zones for page flipping," they will **cover iframe's internal ▶ play button**—user clicks button, gets swallowed as "next page."

**Fix**: Add `top: 12vh; bottom: 25vh` to click zone, leave top and bottom 25% unintercepted, allowing iframe's central ▶ and bottom-right ▶ to be clickable.

### Pitfall 2 · iframe Steals Focus, Keyboard Events Lost

After user clicks iframe, focus is inside iframe, parent window's ←/→ keyboard events not received.

**Fix**:
```js
iframe.addEventListener('load', () => {
  // Inject keyboard forwarder
  const doc = iframe.contentDocument;
  doc.addEventListener('keydown', (e) => {
    window.dispatchEvent(new KeyboardEvent('keydown', { key: e.key, ... }));
  });
  // After click, pull focus back to parent window
  doc.addEventListener('click', () => setTimeout(() => window.focus(), 0));
});
```

### Pitfall 3 · file:// vs https:// Behavior Difference

Cinematic tested locally on file:// may crash after deployment, because:
- Under file://, iframe contentDocument is same-origin
- Under https:// also same-origin (if same host), but audio autoplay restrictions stricter

**Fix**:
- Before deployment, test once using `python3 -m http.server` local HTTP
- BGM must wait for user to click ▶ before `bgm.play()`, don't auto-play on page-load

---

## 5 · Anti-Pattern Quick Reference

| ❌ Anti-pattern | ✅ Proper Pattern |
|---|---|
| Default = black screen ▶ overlay | Default = static dashboard, ▶ is auxiliary |
| 4 steps horizontally displayed, fade in simultaneously | 5 scenes full-screen switching, each scene focuses on one thing |
| Reuse template, change copy for different demos | Each demo has independent visual language (can distinguish when copy is covered) |
| emoji / hand-drawn SVG as assets | gpt-image-2 large image + extract_grid extraction |
| No BGM, no SFX | BGM + 11 SFX cues dual-track |
| Use setTimeout chain scheduling | requestAnimationFrame + global timeline T object |
| Linear animations | Expo / cubic-bezier easing |
| No dev tools | `?seek=N` + `?autoplay=1` + REPLAY button |
| iframe buttons swallowed by parent click zone | Add top/bottom margin to click zone to make room for buttons |

---

## 6 · Time Budget

Following this pattern set, one complete cinematic demo (with dashboard):

| Task | Time |
|---|---|
| Design 5-scene narrative + visual language | 30 minutes (be deliberate, determines independence) |
| Dashboard static layout + content | 1 hour |
| Cinematic 5 scenes implementation | 1.5 hours |
| Audio cues timing + replay button | 30 minutes |
| Playwright screenshot verify 5 key moments | 15 minutes |
| **Single demo total** | **3-4 hours** |

Second demo reuses framework but **visual language must be independent**, time approximately 2-3 hours.
