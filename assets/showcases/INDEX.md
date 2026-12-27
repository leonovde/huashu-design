# Design Philosophy Showcases — Sample Asset Index

> 8 scenes × 3 styles = 24 prebuilt design samples
> Use these in Phase 3 when recommending design directions, so users can immediately see what a style actually looks like.

## Style Guide

| Code | School | Style Name | Visual Character |
|------|--------|------------|------------------|
| **Pentagram** | Information Architecture | Pentagram / Michael Bierut | restrained black-and-white, Swiss grids, strong type hierarchy, #E63946 red accents |
| **Build** | Minimalism | Build Studio | luxury-level whitespace (70%+), subtle weight shifts (200–600), #D4A574 warm gold, refined finish |
| **Takram** | Eastern Philosophy | Takram | soft-tech atmosphere, natural colors (beige / gray / green), rounded corners, charts treated like art |

## Scene Lookup Table

### Content Design Scenes

| # | Scene | Spec | Pentagram | Build | Takram |
|---|-------|------|-----------|-------|--------|
| 1 | WeChat cover | 1200×510 | `cover/cover-pentagram` | `cover/cover-build` | `cover/cover-takram` |
| 2 | PPT data slide | 1920×1080 | `ppt/ppt-pentagram` | `ppt/ppt-build` | `ppt/ppt-takram` |
| 3 | Vertical infographic | 1080×1920 | `infographic/infographic-pentagram` | `infographic/infographic-build` | `infographic/infographic-takram` |

### Website Design Scenes

| # | Scene | Spec | Pentagram | Build | Takram |
|---|-------|------|-----------|-------|--------|
| 4 | Personal homepage | 1440×900 | `website-homepage/homepage-pentagram` | `website-homepage/homepage-build` | `website-homepage/homepage-takram` |
| 5 | AI directory | 1440×900 | `website-ai-nav/ainav-pentagram` | `website-ai-nav/ainav-build` | `website-ai-nav/ainav-takram` |
| 6 | AI writing tool | 1440×900 | `website-ai-writing/aiwriting-pentagram` | `website-ai-writing/aiwriting-build` | `website-ai-writing/aiwriting-takram` |
| 7 | SaaS landing page | 1440×900 | `website-saas/saas-pentagram` | `website-saas/saas-build` | `website-saas/saas-takram` |
| 8 | Developer docs | 1440×900 | `website-devdocs/devdocs-pentagram` | `website-devdocs/devdocs-build` | `website-devdocs/devdocs-takram` |

> Each entry ships with both `.html` (source) and `.png` (screenshot) files.

## Usage Notes

### Referencing Samples in Phase 3

After recommending a direction, show the matching prebuilt screenshot for that scene:

```
"This is what a Pentagram-style WeChat cover looks like → [show cover/cover-pentagram.png]"
"This is the feel of a Takram-style PPT data slide → [show ppt/ppt-takram.png]"
```

### Scene-Matching Priority

1. If the user's scene has an exact match → show the matched scene directly
2. If there is no exact match but a nearby type → show the closest scene (for example, “product site” → show the SaaS landing page)
3. If nothing matches at all → skip the prebuilt sample and go straight into live generation in Phase 3.5

### Side-by-Side Comparison

The 3 styles for the same scene work well as a horizontal comparison to help users decide visually:

- “This is the same WeChat cover executed in three different styles.”
- Recommended order: Pentagram (rational restraint) → Build (luxury minimalism) → Takram (soft warmth)

## Scene Details

### WeChat Cover (`cover/`)
- Content: Claude Code Agent workflow — 8-agent parallel architecture
- Pentagram: giant red “8” + Swiss grid lines + data bars
- Build: ultra-thin “Agent” floating in 70% whitespace + warm gold rules
- Takram: 8-node radial workflow diagram as an art piece + beige ground

### PPT Data Slide (`ppt/`)
- Content: GLM-4.7 open-source model coding breakthrough (AIME 95.7 / SWE-bench 73.8% / τ²-Bench 87.4)
- Pentagram: 260px “95.7” anchor + red / gray / light-gray comparison bars
- Build: three floating 120px ultra-thin numerals + warm-gold comparison bars
- Takram: SVG radar chart + three-color overlays + rounded data cards

### Vertical Infographic (`infographic/`)
- Content: AI memory system CLAUDE.md optimized from 93KB to 22KB
- Pentagram: giant “93→22” numerals + numbered blocks + CSS data bars
- Build: extreme whitespace + soft-shadow cards + warm-gold connector lines
- Takram: SVG ring charts + organic flow curves + frosted cards

### Personal Homepage (`website-homepage/`)
- Content: portfolio homepage for indie developer Alex Chen
- Pentagram: 112px name lockup + Swiss grid columns + editorial numerals
- Build: glassy navigation + floating stats cards + ultra-thin type
- Takram: paper texture + small circular avatar + hairline dividers + asymmetrical layout

### AI Directory (`website-ai-nav/`)
- Content: AI Compass — a directory of 500+ AI tools
- Pentagram: square search box + numbered tool list + uppercase category tags
- Build: rounded search field + refined white tool cards + pill tags
- Takram: organic staggered card layout + soft category tags + chart-like connectors

### AI Writing Tool (`website-ai-writing/`)
- Content: Inkwell — AI writing assistant
- Pentagram: 86px headline + wireframe editor motif + gridded feature columns
- Build: floating editor card + warm-gold CTA + luxury writing atmosphere
- Takram: poetic serif headline + organic editor treatment + flowchart structure

### SaaS Landing Page (`website-saas/`)
- Content: Meridian — business intelligence analytics platform
- Pentagram: black-and-white split layout + structured dashboard + 140px “3x” anchor
- Build: floating dashboard cards + SVG area charts + warm-gold gradients
- Takram: rounded bar charts + process nodes + soft earth-tone palette

### Developer Docs (`website-devdocs/`)
- Content: Nexus API — unified AI model gateway
- Pentagram: left-side nav + square-corner code blocks + red string highlighting
- Build: centered floating code cards + soft shadows + warm-gold icons
- Takram: beige code blocks + flowchart connectors + dashed feature cards

## File Counts

- HTML source files: 24
- PNG screenshots: 24
- Total assets: 48 files

---

**Version**: v1.0
**Created**: 2026-02-13
**Used in**: design-philosophy skill Phase 3 recommendation flow
