# Animation Pitfalls: HTML Animation Bugs and Rules

Bugs most commonly encountered when doing animations and how to avoid them. Every rule comes from real failure cases.

Read this before writing animations, can save one iteration round.

## 1. Layered Layout — `position: relative` is Default Duty

**Bug encountered**: A sentence-wrap element contained 3 bracket-layers (`position: absolute`). Didn't give sentence-wrap `position: relative`, result is absolute's bracket uses `.canvas` as coordinate system, floats to 200px below screen bottom.

**Rule**:
- Any container containing `position: absolute` child elements **must** explicitly set `position: relative`
- Even if visually no "offset" needed, write `position: relative` as coordinate system anchor
- If you're writing `.parent { ... }`, and its children have `.child { position: absolute }`, subconsciously add relative to parent

**Quick check**: Every `position: absolute`, count up ancestors, ensure nearest positioned ancestor is *what you want* as coordinate system.

## 2. Character Trap — Don't Depend on Rare Unicode

**Bug encountered**: Wanted to use `␣` (U+2423 OPEN BOX) to visualize "space token". Noto Serif SC / Cormorant Garamond both lack this glyph, renders as blank/tofu, viewers see nothing.

**Rule**:
- **Every character appearing in animation must exist in your chosen font**
- Common rare character blacklist: `␣ ␀ ␐ ␋ ␨ ↩ ⏎ ⌘ ⌥ ⌃ ⇧ ␦ ␖ ␛`
- To express "space / enter / tab" metacharacters, use **CSS-constructed semantic boxes**:
  ```html
  <span class="space-key">Space</span>
  ```
  ```css
  .space-key {
    display: inline-flex;
    padding: 4px 14px;
    border: 1.5px solid var(--accent);
    border-radius: 4px;
    font-family: monospace;
    font-size: 0.3em;
    letter-spacing: 0.2em;
    text-transform: uppercase;
  }
  ```
- Emoji also needs verification: some emoji outside Noto Emoji font fallback to gray squares, best use `emoji` font-family or SVG

## 3. Data-Driven Grid/Flex Templates

**Bug encountered**: Code has `const N = 6` tokens, but CSS hardcoded `grid-template-columns: 80px repeat(5, 1fr)`. Result 6th token has no column, entire matrix misaligned.

**Rule**:
- When count comes from JS array (`TOKENS.length`), CSS template should also be data-driven
- Method A: Use CSS variables injected from JS
  ```js
  el.style.setProperty('--cols', N);
  ```
  ```css
  .grid { grid-template-columns: 80px repeat(var(--cols), 1fr); }
  ```
- Method B: Use `grid-auto-flow: column` let browser auto-expand
- **Forbid "fixed number + JS constant" combination**, if N changes CSS won't sync

## 4. Transition Gaps — Scene Switches Must Be Continuous

**Bug encountered**: zoom1 (13-19s) → zoom2 (19.2-23s) gap, main sentence already hidden, zoom1 fade out (0.6s) + zoom2 fade in (0.6s) + stagger delay (0.2s+) = about 1 second pure blank screen. Viewers think animation crashed.

**Rule**:
- When switching scenes continuously, fade out and fade in must **cross-overlap**, not first one completely disappears then next starts
  ```js
  // Bad:
  if (t >= 19) hideZoom('zoom1');      // 19.0s out
  if (t >= 19.4) showZoom('zoom2');    // 19.4s in → 0.4s blank gap

  // Good:
  if (t >= 18.6) hideZoom('zoom1');    // Start fade out 0.4s early
  if (t >= 18.6) showZoom('zoom2');    // Simultaneously fade in (cross-fade)
  ```
- Or use an "anchor element" (like main sentence) as visual connection between scenes, briefly returns during zoom switch
- Calculate CSS transition duration clearly, avoid triggering next before transition finishes

## 5. Pure Render Principle — Animation State Must Be Seekable

**Bug encountered**: animation state was chained through `setTimeout` + `fireOnce(key, fn)`. It played fine in normal playback, but during frame-by-frame recording or when seeking to an arbitrary timestamp, earlier `setTimeout` calls had already fired, so the animation could not "go back in time."

**Rule**:
- Ideally, `render(t)` should be a **pure function**: given `t`, it produces exactly one DOM state
- If you must use side effects (such as toggling classes), pair a `fired` set with an explicit reset:
  ```js
  const fired = new Set();
  function fireOnce(key, fn) { if (!fired.has(key)) { fired.add(key); fn(); } }
  function reset() { fired.clear(); /* 清所有 .show class */ }
  ```
- Expose `window.__seek(t)` for Playwright / debugging:
  ```js
  window.__seek = (t) => { reset(); render(t); };
  ```
- Animation-related `setTimeout` calls should not span more than 1 second, or seeking backward will become unreliable

## 6. Measuring Before Fonts Load = Measuring the Wrong Thing

**Bug encountered**: `charRect(idx)` was called as soon as `DOMContentLoaded` fired to measure bracket positions, but the fonts had not loaded yet. Every character width came from the fallback font, so all positions were wrong. When the real font loaded (~500ms later), the bracket's `left: Xpx` still used the old value and stayed permanently offset.

**Rule**:
- Any layout code that depends on DOM measurement (`getBoundingClientRect`, `offsetWidth`) **must** be wrapped in `document.fonts.ready.then()`
  ```js
  document.fonts.ready.then(() => {
    requestAnimationFrame(() => {
      buildBrackets(...);  // 此时字体已就绪，测量准确
      tick();              // 动画开始
    });
  });
  ```
- The extra `requestAnimationFrame` gives the browser one frame to commit layout
- If you use the Google Fonts CDN, add `<link rel="preconnect">` to speed up first load

## 7. Recording Prep — Leave Hooks for Video Export

**Bug encountered**: Playwright `recordVideo` defaults to 25fps and starts recording as soon as the context is created. The page-load and font-load time from the first 2 seconds was captured too. The delivered video opened with 2 seconds of blank / flashing frames.

**Rule**:
- Provide a `render-video.js` utility to handle: warmup navigate → reload to restart the animation → wait for duration → ffmpeg trim at the head + convert to H.264 MP4
- The animation's **frame 0** must already be a complete initial state with the final layout in place (not blank or loading)
- Want 60fps? Use ffmpeg `minterpolate` as post-processing; do not rely on the browser's source frame rate
- Want a GIF? Use a two-stage palette workflow (`palettegen` + `paletteuse`); a 30s 1080p animation can be compressed to around 3MB

See `video-export.md` for the full script invocation flow.

## 8. Batch Export — Temp Directories Must Include PID to Prevent Parallel Conflicts

**Bug encountered**: three `render-video.js` processes recorded three HTML files in parallel. Because `TMP_DIR` was named using only `Date.now()`, all three processes launched in the same millisecond and shared the same temp directory. The first process to finish cleaned it up, and the other two crashed with `ENOENT` when reading it.

**Rule**:
- Any temporary directory that might be used by multiple processes must include a **PID or random suffix** in its name:
  ```js
  const TMP_DIR = path.join(DIR, '.video-tmp-' + Date.now() + '-' + process.pid);
  ```
- If you truly want multiple files in parallel, use shell `&` + `wait` rather than forking inside one Node script
- When recording multiple HTML files in batch, the conservative approach is to run them **serially** (up to 2 can run in parallel; for 3 or more, queue them properly)

## 9. Progress Bars / Replay Buttons in the Recording — UI Chrome Contaminates the Video

**Bug encountered**: the animation HTML included a `.progress` bar, `.replay` button, and `.counter` timestamp for human debugging. When exported as MP4, those elements appeared at the bottom of the video, as if the developer tools had been captured into the deliverable.

**Rule**:
- Manage human-facing "chrome elements" in HTML (progress bar / replay button / footer / masthead / counter / phase labels) separately from the actual video content
- Standardize on the class name `.no-record`: any element with this class is automatically hidden by the recording script
- On the script side (`render-video.js`), inject CSS by default to hide common chrome class names:
  ```
  .progress .counter .phases .replay .masthead .footer .no-record [data-role="chrome"]
  ```
- Inject it using Playwright `addInitScript` (applies before every navigate and remains stable on reload)
- If you want to view the original HTML with the chrome visible, add the `--keep-chrome` flag

## 10. Repeated Animation in the Opening Seconds — Warmup Frame Leakage

**Bug encountered**: the old `render-video.js` flow was `goto → wait fonts 1.5s → reload → wait duration`. Recording started as soon as the context was created, so part of the animation already played during the warmup phase. After reload, it restarted from 0. The first few seconds of the video became "mid-animation + reset + animation starting from 0," which felt obviously duplicated.

**Rule**:
- **Warmup and Record must use separate contexts**:
  - Warmup context (without `recordVideo`): only loads the URL, waits for fonts, then closes
  - Record context (with `recordVideo`): starts from a fresh state and records the animation from t=0
- ffmpeg `-ss trim` can only trim a small amount of Playwright startup latency (~0.3s); it **cannot** hide warmup frames. The source must be clean
- Closing the recording context is what writes the WebM file to disk—this is a Playwright constraint
- Recommended code pattern:
  ```js
  // Phase 1: warmup (throwaway)
  const warmupCtx = await browser.newContext({ viewport });
  const warmupPage = await warmupCtx.newPage();
  await warmupPage.goto(url, { waitUntil: 'networkidle' });
  await warmupPage.waitForTimeout(1200);
  await warmupCtx.close();

  // Phase 2: record (fresh)
  const recordCtx = await browser.newContext({ viewport, recordVideo });
  const page = await recordCtx.newPage();
  await page.goto(url, { waitUntil: 'networkidle' });
  await page.waitForTimeout(DURATION * 1000);
  await page.close();
  await recordCtx.close();
  ```

## 11. Do Not Draw "Fake Chrome" Inside the Frame — Decorative Player UI Collides with Real Chrome

**Bug encountered**: the animation already used the `Stage` component, which includes a scrubber, timecode, and pause button (all part of `.no-record` chrome and hidden on export). Then a decorative "magazine page-number style progress bar" was added at the bottom of the frame—``00:60 ──── CLAUDE-DESIGN / ANATOMY``—because it looked nice. **Result**: users saw two progress bars—one from the Stage controller, one decorative. They visually collided and were interpreted as a bug: "Why is there another progress bar inside the video?"

**Rule**:

- Stage already provides a scrubber, timecode, and pause/replay controls. **Do not draw** extra progress indicators, current timecodes, copyright strips, or chapter counters inside the frame—they either collide with the chrome or become filler slop (violating the "earn its place" principle).
- "Page-number feel," "magazine feel," and "bottom signature strip" are **decorative urges** that AI adds at very high frequency. Every time one appears, question it—does it communicate anything irreplaceable, or is it only filling space?
- If you truly believe a bottom strip must exist (for example, because the animation is specifically about player UI), then it must be **narratively necessary** and **visually distinct from the Stage scrubber** (different position, different form, different tonal treatment).

**Element ownership test** (every element drawn into the canvas must be able to answer this):

| What it belongs to | Treatment |
|------------|------|
| The narrative content of a specific scene | OK, keep it |
| Global chrome (controls / debugging) | Add the `.no-record` class and hide it on export |
| **Neither part of any scene nor chrome** | **Delete it**. It has no owner, which means it is filler slop |

**Self-check (3 seconds before delivery)**: take a still frame and ask yourself—

- Is there anything in the frame that **looks like video player UI** (horizontal progress bars, timecodes, control-button shapes)?
- If so, would deleting it harm the narrative? If not, delete it.
- Is the same kind of information (progress / time / attribution) appearing twice? Consolidate it into one chrome location.

**Counterexamples**: a bottom strip that says `00:42 ──── PROJECT NAME`, a chapter counter in the bottom-right like "CH 03 / 06", or a version tag like "v0.3.1" on the edge of the frame—all of these are fake-chrome filler.

## 12. Blank Pre-Roll + Recording Start Offset — The `__ready` × tick × lastTick Triple Trap

**Bug encountered (A · blank pre-roll)**: a 60-second animation was exported to MP4, but the first 2-3 seconds were a blank page. `ffmpeg --trim=0.3` could not remove it.

**Bug encountered (B · start offset, real incident on 2026-04-20)**: a 24-second video was exported, and users felt that "the first real frame only starts at 19 seconds." In reality, recording began with the animation already at t=5, ran to t=24, looped back to t=0, then recorded 5 more seconds to the end—so the last 5 seconds of the video were actually the true beginning of the animation.

**Root cause** (both problems share the same root cause):

Playwright `recordVideo` starts writing WebM at the moment `newContext()` is called. Meanwhile, Babel / React / font loading consumes L seconds (2-6s). The recording script waits for `window.__ready = true` as the anchor that says "the animation starts here"—and this must be paired exactly with animation `time = 0`. There are two common ways to get it wrong:

| Wrong pattern | Symptom |
|------|------|
| `__ready` is set in `useEffect` or synchronous setup (before the first tick frame) | The recording script thinks the animation has started, but the WebM is still recording a blank page → **blank pre-roll** |
| `lastTick = performance.now()` is initialized at the **top level of the script** | The L seconds spent loading fonts get counted into the first frame's `dt`, so `time` jumps instantly to L → the entire recording is delayed by L seconds → **start offset** |

**✅ Correct full starter tick template** (handwritten animations must use this skeleton):

```js
// ━━━━━━ state ━━━━━━
let time = 0;
let playing = false;   // ❗ 默认不播，等字体 ready 再启动
let lastTick = null;   // ❗ sentinel——tick 首帧时 dt 强制为 0（别用 performance.now()）
const fired = new Set();

// ━━━━━━ tick ━━━━━━
function tick(now) {
  if (lastTick === null) {
    lastTick = now;
    window.__ready = true;   // ✅ pair：「录屏起点」与「动画 t=0」同一帧
    render(0);               // 再渲一次确保 DOM 就绪（此时字体已 ready）
    requestAnimationFrame(tick);
    return;
  }
  const dt = (now - lastTick) / 1000;   // 首帧之后 dt 才开始推进
  lastTick = now;

  if (playing) {
    let t = time + dt;
    if (t >= DURATION) {
      t = window.__recording ? DURATION - 0.001 : 0;  // 录制时不 loop，留 0.001s 保留末帧
      if (!window.__recording) fired.clear();
    }
    time = t;
    render(time);
  }
  requestAnimationFrame(tick);
}

// ━━━━━━ boot ━━━━━━
// 不要在顶层立即 rAF——等字体加载完才启动
document.fonts.ready.then(() => {
  render(0);                 // 先把初始画面画出来（字体已就绪）
  playing = true;
  requestAnimationFrame(tick);  // 首次 tick 会 pair __ready + t=0
});

// ━━━━━━ seek 接口（供 render-video 防御性矫正用）━━━━━━
window.__seek = (t) => { fired.clear(); time = t; lastTick = null; render(t); };
```

**Why this template is correct**:

| Stage | Why it must work this way |
|------|-------------|
| `lastTick = null` + first-frame `return` | Prevents the L seconds between script load and first tick execution from being counted into animation time |
| `playing = false` by default | Even if `tick` runs while fonts are loading, it does not advance time, which avoids render misalignment |
| `__ready` is set on the first tick frame | This is when the recording script starts timing, and the corresponding frame is the true t=0 of the animation |
| Tick starts only inside `document.fonts.ready.then(...)` | Avoids fallback-font width measurement and prevents a first-frame font jump |
| `window.__seek` exists | Lets `render-video.js` actively correct drift—a second line of defense |

**Corresponding defenses on the recording-script side**:
1. Inject `window.__recording = true` via `addInitScript` (before `page.goto`)
2. Use `waitForFunction(() => window.__ready === true)` and record that offset for ffmpeg trimming
3. **Additionally**: after `__ready`, actively call `page.evaluate(() => window.__seek && window.__seek(0))` to force any HTML-side time drift back to zero—this is the second line of defense for HTML that does not strictly follow the starter template

**Validation method**: after exporting the MP4
```bash
ffmpeg -i video.mp4 -ss 0 -vframes 1 frame-0.png
ffmpeg -i video.mp4 -ss $DURATION-0.1 -vframes 1 frame-end.png
```
The first frame must be the animation's initial t=0 state (not mid-sequence, not black), and the last frame must be the animation's final state (not a frame from a second loop).

**Reference implementation**: the Stage component in `assets/animations.jsx` and `scripts/render-video.js` already follow this protocol. Handwritten HTML must use the starter tick template—every line exists because it prevents a real bug.

## 13. Disable Looping During Recording — The `window.__recording` Signal

**Bug encountered**: the animation Stage defaulted to `loop=true` for convenient browser preview. `render-video.js` waited an extra 300ms buffer after recording `duration` seconds before stopping, and that 300ms let the Stage enter the next loop. When ffmpeg later clipped with `-t DURATION`, the last 0.5-1s fell into the next cycle—the video ending suddenly jumped back to the first frame (Scene 1), and viewers assumed the video was broken.

**Root cause**: there was no handshake protocol between the recording script and the HTML saying "I am currently recording." The HTML did not know it was being recorded, so it kept looping as if it were in an interactive browser preview.

**Rule**:

1. **Recording script**: inject `window.__recording = true` via `addInitScript` (before `page.goto`):
   ```js
   await recordCtx.addInitScript(() => { window.__recording = true; });
   ```

2. **Stage component**: detect this signal and force `loop=false`:
   ```js
   const effectiveLoop = (typeof window !== 'undefined' && window.__recording) ? false : loop;
   // ...
   if (next >= duration) return effectiveLoop ? 0 : duration - 0.001;
   //                                                       ↑ 留 0.001 防止 Sprite end=duration 被关掉
   ```

3. **`fadeOut` on the ending Sprite**: in recording scenarios, set `fadeOut={0}`. Otherwise the end of the video will fade toward transparency or darkness—users expect the video to stop on a crisp final frame, not dissolve away. In handwritten HTML, ending Sprites should generally use `fadeOut={0}`.

**Reference implementation**: the Stage in `assets/animations.jsx` and `scripts/render-video.js` already include this handshake. Handwritten Stage implementations must detect `__recording`—otherwise this failure mode is inevitable during recording.

**Validation**: after exporting the MP4, run `ffmpeg -ss 19.8 -i video.mp4 -frames:v 1 end.png` and check whether the final 0.2 seconds still show the expected last frame, with no sudden jump to another scene.

## 14. Use Frame Duplication for 60fps by Default — `minterpolate` Has Weak Compatibility

**Bug encountered**: a 60fps MP4 generated by `convert-formats.sh` using `minterpolate=fps=60:mi_mode=mci...` could not be opened in some versions of macOS QuickTime / Safari (either a black screen or outright refusal to play). VLC / Chrome could open it.

**Root cause**: the H.264 elementary stream produced by `minterpolate` contains certain SEI / SPS fields that some players do not parse correctly.

**Rule**:

- Use a simple `fps=60` filter (frame duplication) for default 60fps output; compatibility is broad (QuickTime/Safari/Chrome/VLC can all open it)
- Use the `--minterpolate` flag only when you explicitly want high-quality interpolation—and **only after locally testing** the target player before delivery
- The main value of the 60fps label is **platform algorithm recognition** (Bilibili / YouTube are more likely to serve a 60fps stream when tagged as such); for CSS animation, the perceived smoothness improvement is minor
- Add `-profile:v high -level 4.0` to improve general H.264 compatibility

**`convert-formats.sh` now defaults to compatibility mode**. If you need high-quality interpolation, add the `--minterpolate` flag:
```bash
bash convert-formats.sh input.mp4 --minterpolate
```

## 15. The `file://` + External `.jsx` CORS Trap — Single-File Delivery Must Inline the Engine

**Bug encountered**: the animation HTML loaded the engine externally with `<script type="text/babel" src="animations.jsx"></script>`. When the file was opened locally by double-clicking (`file://` protocol), Babel Standalone tried to fetch the `.jsx` over XHR, Chrome threw `Cross origin requests are only supported for protocol schemes: http, https, chrome, chrome-extension...`, and the whole page went black. It did not raise a `pageerror`, only a console error, which made it easy to misdiagnose as "the animation never started."

Starting an HTTP server may still not save you—if the machine has a global proxy enabled, even `localhost` may be proxied and return 502 / connection failures.

**Rule**:

- **Single-file delivery (HTML that works when double-clicked)** → `animations.jsx` must be **inlined** inside a `<script type="text/babel">...</script>` tag; do not use `src="animations.jsx"`
- **Multi-file projects (demoed via HTTP server)** → external loading is acceptable, but the delivery must clearly document the `python3 -m http.server 8000` command
- The decision rule is simple: are you delivering an "HTML file" or "a project directory that requires a server"? Use inline for the former
- The Stage component / `animations.jsx` is often 200+ lines; pasting it into the HTML `<script>` block is completely acceptable—do not be afraid of the file size

**Minimum validation**: double-click the generated HTML—**do not** open it through any server. It only passes if the Stage correctly shows the first animation frame.

## 16. Inverted Color Context Across Scenes — Do Not Hardcode Colors for In-Frame Elements

**Bug encountered**: in a multi-scene animation, elements that appear **across scenes**—such as `ChapterLabel`, `SceneNumber`, and `Watermark`—were hardcoded inside the component as `color: '#1A1A1A'` (dark text). The first four scenes had light backgrounds, so everything looked fine. But in the fifth scene with a black background, "05" and the watermark disappeared entirely—no error, no failed check, just critical information becoming invisible.

**Rule**:

- **In-frame elements reused across multiple scenes** (chapter labels / scene numbers / timecodes / watermarks / copyright bars) must **never hardcode color values**
- Use one of these three approaches instead:
  1. **`currentColor` inheritance**: the element only sets `color: currentColor`, and the parent scene container sets the computed `color`
  2. **`invert` prop**: the component accepts something like `<ChapterLabel invert />` to switch between light and dark manually
  3. **Automatic calculation from background color**: `color: contrast-color(var(--scene-bg))` (CSS 4 new API, or a JS-based check)
- Before delivery, use Playwright to capture a **representative frame from each scene**, then visually verify that all "cross-scene elements" remain visible

What makes this pitfall so dangerous is that **there is no bug alert**. Only a human eye or OCR will catch it.

## Quick Self-Check Checklist (5 Seconds Before Starting)

- [ ] Does every `position: absolute` element have a parent with `position: relative`?
- [ ] Do all special characters in the animation (`␣` `⌘` `emoji`) actually exist in the chosen font?
- [ ] Does the Grid/Flex template count match the JS data length?
- [ ] Do scene transitions use cross-fade, with no pure blank gap longer than 0.3s?
- [ ] Is DOM measurement code wrapped in `document.fonts.ready.then()`?
- [ ] Is `render(t)` pure, or does it have a clear reset mechanism?
- [ ] Is frame 0 a complete initial state rather than a blank frame?
- [ ] Is there no decorative "fake chrome" inside the frame (progress bar / timecode / bottom signature strip colliding with the Stage scrubber)?
- [ ] Does the first animation tick frame set `window.__ready = true` in sync? (Built into `animations.jsx`; add it manually in handwritten HTML)
- [ ] Does Stage detect `window.__recording` and force `loop=false`? (Required in handwritten HTML)
- [ ] Is the ending Sprite's `fadeOut` set to 0 (so the video ends on a crisp frame)?
- [ ] Does the default 60fps MP4 use frame-duplication mode for compatibility, with `--minterpolate` reserved for high-quality interpolation only?
- [ ] After export, did you capture frame 0 and the last frame to verify they are the animation's true initial / final states?
- [ ] If a specific brand is involved (Stripe/Anthropic/Lovart/...): did you complete the "brand asset protocol" (the five steps in `SKILL.md` §1.a)? Did you write `brand-spec.md`?
- [ ] For single-file HTML delivery: is `animations.jsx` inlined rather than referenced as `src="..."`? (Under `file://`, external `.jsx` will fail with a CORS black screen)
- [ ] Do cross-scene elements (chapter labels / watermarks / scene numbers) avoid hardcoded colors, and remain visible against every scene background?
