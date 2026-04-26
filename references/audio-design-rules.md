# Audio Design Rules · huashu-design

> Audio application recipes for all animation demos. Use in conjunction with `sfx-library.md` (asset inventory).
> Battle-tested through: huashu-design launch hero v1-v9 iterations · Anthropic's three official videos deep Gemini breakdown · 8000+ A/B comparisons

---

## Core Principle · Dual-Track Audio (Iron Law)

Animation audio **must be designed in two independent layers**, cannot do just one:

| Layer | Purpose | Time Scale | Relationship with Visuals | Frequency Range |
|---|---|---|---|---|
| **SFX (Beat Layer)** | Mark each visual beat | 0.2-2 sec bursts | **Strong sync** (frame-level alignment) | **High freq 800Hz+** |
| **BGM (Ambient Base)** | Emotional foundation, soundscape | Continuous 20-60 sec | Weak sync (section-level) | **Mid-low freq <4kHz** |

**Animations with only BGM are crippled**—viewers subconsciously perceive "visuals moving but no sound responding," which is the root of cheapness.

---

## Gold Standard · Golden Ratios

These numerical values are **engineering hard parameters** derived from testing Anthropic's three official videos + our own v9 final comparison—use directly:

### Volume
- **BGM volume**: `0.40-0.50` (relative to full scale 1.0)
- **SFX volume**: `1.00`
- **Loudness difference**: BGM is **-6 to -8 dB** lower than SFX peak (prominence comes from loudness difference, not SFX absolute volume)
- **amix parameters**: `normalize=0` (never use normalize=1, it flattens dynamic range)

### Frequency Separation (P1 Hard Optimization)
Anthropic's secret isn't "loud SFX," it's **frequency layering**:

```bash
[bgm_raw]lowpass=f=4000[bgm]      # BGM limited to <4kHz mid-low freq
[sfx_raw]highpass=f=800[sfx]      # SFX pushed to 800Hz+ mid-high freq
[bgm][sfx]amix=inputs=2:duration=first:normalize=0[a]
```

Why: Human ears are most sensitive to 2-5kHz range (the "presence band"), if SFX are all in this range and BGM covers full spectrum, **SFX will be masked by BGM's high-frequency content**. Using highpass to push SFX higher + lowpass to suppress BGM, they occupy different spectrum regions, immediately elevating SFX clarity.

### Fade
- BGM in: `afade=in:st=0:d=0.3` (0.3s, avoid hard cut)
- BGM out: `afade=out:st=N-1.5:d=1.5` (1.5s tail, closure feel)
- SFX have built-in envelope, no additional fade needed

---

## SFX Cue Design Rules

### Density (SFX per 10 seconds)
Testing Anthropic's three videos reveals three density tiers:

| Video | SFX per 10s | Product Character | Scenario |
|---|---|---|---|
| Artifacts (ref-1) | **~9/10s** | Feature-dense, information-rich | Complex tool demonstration |
| Code Desktop (ref-2) | **0** | Pure ambient, meditative | Developer tool focus state |
| Word (ref-3) | **~4/10s** | Balanced, office rhythm | Productivity tool |

**Heuristics**:
- Product character calm/focused → Low SFX density (0-3/10s), BGM-driven
- Product character lively/info-dense → High SFX density (6-9/10s), SFX-driven rhythm
- **Don't fill every visual beat**—negative space is more premium than density. **Removing 30-50% of cues makes the remaining ones more dramatic**.

### Cue Selection Priority
Not every visual beat needs SFX. Select by this priority:

**P0 Must-have** (omitting creates dissonance):
- Typing (terminal/input)
- Click/select (user decision moments)
- Focus switches (visual protagonist transitions)
- Logo reveal (brand closure)

**P1 Recommended**:
- Element entry/exit (modal / card)
- Completion/success feedback
- AI generation start/end
- Major transitions (scene switches)

**P2 Optional** (too many creates chaos):
- hover / focus-in
- Progress ticks
- Decorative ambient

### Timestamp Alignment Precision
- **Same-frame alignment** (0ms error): clicks/focus switches/Logo landing
- **Lead 1-2 frames** (-33ms): Fast whoosh (gives viewer mental preparation)
- **Lag 1-2 frames** (+33ms): Object landing/impact (matches real physics)

---

## BGM Selection Decision Tree

huashu-design skill comes with 6 BGM tracks (`assets/bgm-*.mp3`):

```
What's the animation character?
├─ Product launch / Technical demo → bgm-tech.mp3 (minimal synth + piano)
├─ Tutorial / Tool usage → bgm-tutorial.mp3 (warm, instructional)
├─ Educational / Principle explanation → bgm-educational.mp3 (curious, thoughtful)
├─ Marketing ad / Brand promotion → bgm-ad.mp3 (upbeat, promotional)
└─ Need variant of same style → bgm-*-alt.mp3 (respective alternatives)
```

### No-BGM Scenarios (Worth Considering)
Reference Anthropic Code Desktop (ref-2): **0 SFX + pure Lo-fi BGM** can also be premium.

**When to choose no BGM**:
- Animation duration <10s (BGM can't establish)
- Product character is "focused/meditative"
- Scene already has ambient sound/voiceover narration
- Very high SFX density (avoid auditory overload)

---

## Scenario Recipes (Ready to Use)

### Recipe A · Product Launch Hero (huashu-design v9 edition)
```
Duration: 25 seconds
BGM: bgm-tech.mp3 · 45% · frequency band <4kHz
SFX density: ~6/10s

cues:
  Terminal typing → type × 4 (interval 0.6s)
  Enter          → enter
  Card convergence → card × 4 (stagger 0.2s)
  Selection      → click
  Ripple         → whoosh
  4 focuses      → focus × 4
  Logo           → thud (1.5s)

Volume: BGM 0.45 / SFX 1.0 · amix normalize=0
```

### Recipe B · Tool Feature Demo (Reference Anthropic Code Desktop)
```
Duration: 30-45 seconds
BGM: bgm-tutorial.mp3 · 50%
SFX density: 0-2/10s (extremely sparse)

Strategy: Let BGM + voiceover narration drive, SFX only at **decisive moments** (file save/command execution complete)
```

### Recipe C · AI Generation Demo
```
Duration: 15-20 seconds
BGM: bgm-tech.mp3 or no BGM
SFX density: ~8/10s (high density)

cues:
  User input → type + enter
  AI starts processing → magic/ai-process (1.2s loop)
  Generation complete → feedback/complete-done
  Result presentation → magic/sparkle
  
Highlight: ai-process can loop 2-3 times throughout entire generation process
```

### Recipe D · Pure Ambient Long Take (Reference Artifacts)
```
Duration: 10-15 seconds
BGM: None
SFX: Use 3-5 carefully designed cues only

Strategy: Each SFX is the protagonist, no BGM "mushing together" problem.
Suitable for: Single product slow motion, close-up showcase
```

---

## ffmpeg Composition Templates

### Template 1 · Single SFX Overlay to Video
```bash
ffmpeg -y -i video.mp4 -itsoffset 2.5 -i sfx.mp3 \
  -filter_complex "[0:a][1:a]amix=inputs=2:normalize=0[a]" \
  -map 0:v -map "[a]" output.mp4
```

### Template 2 · Multi-SFX Timeline Composition (Aligned by cue time)
```bash
ffmpeg -y \
  -i sfx-type.mp3 -i sfx-enter.mp3 -i sfx-click.mp3 -i sfx-thud.mp3 \
  -filter_complex "\
[0:a]adelay=1100|1100[a0];\
[1:a]adelay=3200|3200[a1];\
[2:a]adelay=7000|7000[a2];\
[3:a]adelay=21800|21800[a3];\
[a0][a1][a2][a3]amix=inputs=4:duration=longest:normalize=0[mixed]" \
  -map "[mixed]" -t 25 sfx-track.mp3
```
**Key parameters**:
- `adelay=N|N`: Front is left channel delay (ms), back is right channel, write twice to ensure stereo alignment
- `normalize=0`: Preserve dynamic range, critical!
- `-t 25`: Trim to specified duration

### Template 3 · Video + SFX track + BGM (With frequency separation)
```bash
ffmpeg -y -i video.mp4 -i sfx-track.mp3 -i bgm.mp3 \
  -filter_complex "\
[2:a]atrim=0:25,afade=in:st=0:d=0.3,afade=out:st=23.5:d=1.5,\
     lowpass=f=4000,volume=0.45[bgm];\
[1:a]highpass=f=800,volume=1.0[sfx];\
[bgm][sfx]amix=inputs=2:duration=first:normalize=0[a]" \
  -map 0:v -map "[a]" -c:v copy -c:a aac -b:a 192k final.mp4
```

---

## Failure Mode Quick Reference

| Symptom | Root Cause | Fix |
|---|---|---|
| SFX inaudible | BGM high-frequency content masks | Add `lowpass=f=4000` to BGM + `highpass=f=800` to SFX |
| Sound effects too harsh/loud | SFX absolute volume too high | Lower SFX volume to 0.7, simultaneously lower BGM to 0.3, maintain difference |
| BGM and SFX rhythm conflict | Wrong BGM (used music with strong beat) | Switch to ambient / minimal synth BGM |
| Animation ends, BGM cuts suddenly | No fade out | `afade=out:st=N-1.5:d=1.5` |
| SFX overlap into mush | Cues too dense + each SFX duration too long | Keep SFX duration under 0.5s, cue interval ≥ 0.2s |
| WeChat official account mp4 has no sound | Official accounts sometimes mute auto-play | Don't worry, users clicking will have sound; GIFs don't have sound anyway |

---

## Coordination with Visuals (Advanced)

### SFX Timbre Should Match Visual Style
- Warm beige/paper-feel visuals → SFX use **wooden/soft** timbres (Morse, paper snap, soft click)
- Cold tech visuals → SFX use **metallic/digital** timbres (beep, pulse, glitch)
- Hand-drawn/playful visuals → SFX use **cartoon/exaggerated** timbres (boing, pop, zap)

For our current `apple-gallery-showcase.md` warm beige base → pair with `keyboard/type.mp3` (mechanical) + `container/card-snap.mp3` (soft) + `impact/logo-reveal-v2.mp3` (cinematic bass)

### SFX Can Guide Visual Rhythm
Advanced technique: **Design SFX timeline first, then adjust visual animation to align with SFX** (not the other way around).
Because each SFX cue is a "clock tick," visual animation adapting to SFX rhythm will be very stable—conversely SFX chasing visuals, often ±1 frame misalignment creates dissonance.

---

## Quality Check Checklist (Self-check before release)

- [ ] Loudness difference: SFX peak - BGM peak = -6 to -8 dB?
- [ ] Frequency: BGM lowpass 4kHz + SFX highpass 800Hz?
- [ ] amix normalize=0 (preserve dynamic range)?
- [ ] BGM fade-in 0.3s + fade-out 1.5s?
- [ ] SFX count appropriate (select density based on scenario character)?
- [ ] Each SFX aligned with visual beat (within ±1 frame)?
- [ ] Logo reveal audio duration sufficient (recommend 1.5s)?
- [ ] Listen once with BGM off: Are SFX alone rhythmically sufficient?
- [ ] Listen once with SFX off: Does BGM alone have emotional arc?

Both layers should be coherent when heard independently. If only the mix sounds good, it's not done right.

---

## References

- SFX asset inventory: `sfx-library.md`
- Visual style reference: `apple-gallery-showcase.md`
- Anthropic three-video deep audio analysis: `/Users/alchain/Documents/写作/01-公众号写作/项目/2026.04-huashu-design发布/参考动画/AUDIO-BEST-PRACTICES.md`
- huashu-design v9 production case: `/Users/alchain/Documents/写作/01-公众号写作/项目/2026.04-huashu-design发布/配图/hero-animation-v9-final.mp4`
