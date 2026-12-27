# Content Guidelines: Anti-AI Slop, Content Principles, Scale Specifications

The easiest traps to fall into in AI design. This is a "what not to do" checklist, more important than "what to do"—because AI slop is the default, it will happen if you don't actively avoid it.

## AI Slop Complete Blacklist

### Visual Traps

**❌ Aggressive Gradient Backgrounds**
- Purple → Pink → Blue full-screen gradients (typical AI-generated website flavor)
- Rainbow gradient in any direction
- Mesh gradient filling background
- ✅ If using gradients: subtle, monochromatic, intentionally accented (like button hover)

**❌ Rounded Cards + Left Border Accent Color**
```css
/* This is the typical signature of AI-flavored cards */
.card {
  border-radius: 12px;
  border-left: 4px solid #3b82f6;
  padding: 16px;
}
```
These cards are rampant in AI-generated Dashboards. Want emphasis? Use more design-conscious ways: background color contrast, weight/size contrast, plain dividers, or just don't separate into cards.

**❌ Emoji Decoration**
Unless the brand itself uses emoji (like Notion, Slack), don't put emoji in UI. **Especially don't**:
- 🚀 ⚡️ ✨ 🎯 💡 before headings
- ✅ in feature lists
- → in CTA buttons (standalone arrow OK, emoji arrow not OK)

No icons? Use real icon libraries (Lucide/Heroicons/Phosphor), or use placeholders.

**❌ SVG-Drawn Imagery**
Don't try to draw with SVG: people, scenes, devices, objects, abstract art. AI-drawn SVG imagery looks obviously AI-flavored, childish and cheap. **A gray rectangle + "Illustration 1200×800" text label is 100 times better than a clumsy SVG hero illustration**.

Only scenarios where SVG is acceptable:
- True icons (16×16 to 32×32 level)
- Geometric shapes as decorative elements
- Data viz charts

**❌ Excessive Iconography**
Not every heading/feature/section needs an icon. Icon overuse makes the interface look like a toy. Less is more.

**❌ "Data Slop"**
Fabricated stats decoration:
- "10,000+ happy customers" (you don't even know if there are any)
- "99.9% uptime" (if you don't have real data, don't write it)
- Icons+numbers+words forming decorative "metric cards"
- Fancy fake data in mock tables

If you don't have real data, leave placeholders or ask the user.

**❌ "Quote Slop"**
Fabricated user testimonials, celebrity quotes decorating pages. Leave placeholders, ask users for real quotes.

### Typography Traps

**❌ Avoid These Overused Fonts**:
- Inter (AI-generated webpage default)
- Roboto
- Arial / Helvetica
- Pure system font stack
- Fraunces (AI discovered this and overused it)
- Space Grotesk (AI's recent favorite)

**✅ Use distinctive display+body pairings**. Inspiration directions:
- Serif display + sans body (editorial feel)
- Mono display + sans body (technical feel)
- Heavy display + light body (contrast)
- Variable font for hero weight animations

Font resources:
- Google Fonts lesser-known good options (Instrument Serif, Cormorant, Bricolage Grotesque, JetBrains Mono)
- Open-source font sites (Fraunces sibling fonts, Adobe Fonts)
- Don't invent font names out of thin air

### Color Traps

**❌ Inventing Colors from Scratch**
Don't design an entire unfamiliar color palette from scratch. This is usually disharmonious.

**✅ Strategies**:
1. Have brand colors → Use brand colors, missing color tokens use oklch interpolation
2. No brand colors but have reference → Extract colors from reference product screenshots
3. Completely from scratch → Choose a known color system (Radix Colors / Tailwind default palette / Anthropic brand), don't adjust yourself

**Defining colors in oklch** is the most modern approach:
```css
:root {
  --primary: oklch(0.65 0.18 25);      /* Warm terracotta */
  --primary-light: oklch(0.85 0.08 25); /* Same hue lighter */
  --primary-dark: oklch(0.45 0.20 25);  /* Same hue darker */
}
```
oklch ensures hue doesn't drift when adjusting lightness, better than hsl.

**❌ Adding Dark Mode with Random Inversion**
Not simply inverting colors. Good dark mode requires re-adjusting saturation, contrast, accent colors. If you don't want to do dark mode properly, don't do it.

### Layout Traps

**❌ Excessive Bento Grid**
Every AI-generated landing page wants bento. Unless your information structure truly suits bento, use other layouts.

**❌ Big Hero + 3-Column Features + Testimonials + CTA**
This landing page template has been overused. If you want innovation, truly innovate.

**❌ Every Card in Grid Looks the Same**
Asymmetric, different-sized cards, some with images some text-only, some spanning columns—this looks like real designer work.

## Content Principles

### 1. Don't Add Filler Content

Every element must earn its place. Blank space is a design problem, solve with **composition** (contrast, rhythm, whitespace), **not** by filling with content.

**Questions to identify filler**:
- If you remove this content, does the design get worse? If answer is "no," remove it.
- What real problem does this element solve? If "make page less empty," delete it.
- Does this stats/quote/feature have real data support? If not, don't write it out of thin air.

"One thousand no's for every yes."

### 2. Ask Before Adding Material

You think adding another section/page/section would be better? Ask the user first, don't add unilaterally.

Reason:
- User knows their audience better than you
- Adding content has cost, user might not want it
- Unilaterally adding content violates the "junior designer reporting work" relationship

### 3. Create a System Up Front

After exploring design context, **verbally state the system you'll use first**, let user confirm:

```markdown
My design system:
- Colors: #1A1A1A main + #F0EEE6 background + #D97757 accent (from your brand)
- Typography: Instrument Serif for display + Geist Sans for body
- Rhythm: Section titles use full-bleed colored background + white text; regular sections use white background
- Imagery: Hero uses full-bleed photos, feature section uses placeholders awaiting your input
- Use maximum 2 background colors, avoid clutter

Confirm this direction and I'll start.
```

Only start after user confirms. This check-in avoids "discovering wrong direction halfway through."

## Scale Specifications

### Slides (1920×1080)

- Body text minimum **24px**, ideal 28-36px
- Headings 60-120px
- Section titles 80-160px
- Hero headlines can use 180-240px large type
- Never use <24px text on slides

### Print Documents

- Body text minimum **10pt** (≈13.3px), ideal 11-12pt
- Headings 18-36pt
- Captions 8-9pt

### Web and Mobile

- Body text minimum **14px** (elderly-friendly use 16px)
- Mobile body text **16px** (avoid iOS auto-zoom)
- Hit targets (clickable elements) minimum **44×44px**
- Line height 1.5-1.7 (Chinese 1.7-1.8)

### Contrast

- Body vs background **at least 4.5:1** (WCAG AA)
- Large text vs background **at least 3:1**
- Use Chrome DevTools accessibility tools to check

## CSS Powerhouse Features

**Advanced CSS features** are designers' best friends, use boldly:

### Typography

```css
/* Make heading line breaks more natural, won't leave one word alone on last line */
h1, h2, h3 { text-wrap: balance; }

/* Body text wrapping, avoid widows and orphans */
p { text-wrap: pretty; }

/* Chinese typography gem: punctuation compression, line-start/end control */
p { 
  text-spacing-trim: space-all;
  hanging-punctuation: first;
}
```

### Layout

```css
/* CSS Grid + named areas = readability explosion */
.layout {
  display: grid;
  grid-template-areas:
    "header header"
    "sidebar main"
    "footer footer";
  grid-template-columns: 240px 1fr;
  grid-template-rows: auto 1fr auto;
}

/* Subgrid aligns card content */
.card { display: grid; grid-template-rows: subgrid; }
```

### Visual Effects

```css
/* Designed scrollbar */
* { scrollbar-width: thin; scrollbar-color: #666 transparent; }

/* Glassmorphism (use sparingly) */
.glass {
  backdrop-filter: blur(20px) saturate(150%);
  background: color-mix(in oklch, white 70%, transparent);
}

/* View transitions API makes page switching smooth */
@view-transition { navigation: auto; }
```

### Interaction

```css
/* :has() selector makes conditional styling easy */
.card:has(img) { padding-top: 0; } /* Cards with images have no top padding */

/* Container queries make components truly responsive */
@container (min-width: 500px) { ... }

/* New color-mix function */
.button:hover {
  background: color-mix(in oklch, var(--primary) 85%, black);
}
```

## Decision Quick Reference: When in Doubt

- Want to add a gradient? → Probably don't
- Want to add an emoji? → Don't
- Want to add rounded corners + border-left accent to cards? → Don't, use other methods
- Want to draw a hero illustration with SVG? → Don't, use placeholder
- Want to add a quote for decoration? → Ask user first if they have real quotes
- Want to add a row of icon features? → Ask first if icons needed, may not be necessary
- Use Inter? → Switch to something more distinctive
- Use purple gradient? → Switch to a color scheme with rationale

**When you feel "adding this would look better"—that's usually a sign of AI slop**. Make the simplest version first, only add when user requests.

