# Design Context: Starting from Existing Context

**This is the most important one thing for this skill.**

Good hi-fi design always grows from existing design context. **Creating hi-fi from scratch is a last resort and will always produce generic work**. So for every design task, first ask: Is there anything to reference?

## What is Design Context

Prioritized from high to low:

### 1. User's Design System/UI Kit
User's own product's existing component library, color tokens, typography specs, icon system. **The ideal scenario**.

### 2. User's Codebase
If user provides codebase, it contains living component implementations. Read those component files:
- `theme.ts` / `colors.ts` / `tokens.css` / `_variables.scss`
- Specific components (Button.tsx, Card.tsx)
- Layout scaffolds (App.tsx, MainLayout.tsx)
- Global stylesheets

**Read code and copy exact values**: hex codes, spacing scale, font stack, border radius. Don't recreate from memory.

### 3. User's Published Product
If user has a live product but no code, use Playwright or ask user for screenshots.

```bash
# Screenshot a public URL with Playwright
npx playwright screenshot https://example.com screenshot.png --viewport-size=1920,1080
```

Lets you see the real visual vocabulary.

### 4. Brand Guidelines/Logo/Existing Assets
User might have: Logo files, brand color specs, marketing materials, slide templates. These are all context.

### 5. Competitive References
User says "like XX website" — have them provide URL or screenshots. **Don't** work from vague impressions in your training data.

### 6. Known Design Systems (Fallback)
If none of the above exists, use recognized design systems as base:
- Apple HIG
- Material Design 3
- Radix Colors (color schemes)
- shadcn/ui (components)
- Tailwind default palette

Clearly tell user what you're using, so they know it's a starting point, not final.

## Process for Acquiring Context

### Step 1: Ask User

Must-ask checklist at task start (from `workflow.md`):

```markdown
1. Do you have an existing design system/UI kit/component library? Where?
2. Do you have brand guidelines, color/font specifications?
3. Can you provide screenshots or URLs of existing products?
4. Is there a codebase I can read?
```

### Step 2: When User Says "No", Help Them Find

Don't give up immediately. Try:

```markdown
Let me see if there are any clues:
- Do you have related designs from previous projects?
- What colors/fonts does your company marketing website use?
- What style is your product Logo? Can you share one?
- Are there products you admire as reference?
```

### Step 3: Read All Available Context

If user provides codebase path, you read:
1. **First list file structure**: Find style/theme/component related files
2. **Read theme/token files**: Lift specific hex/px values
3. **Read 2-3 representative components**: See visual vocabulary (hover state, shadow, border, padding patterns)
4. **Read global stylesheet**: Base resets, font loading
5. **If there are Figma links/screenshots**: Look at images, but **trust code more**

**Important**: **Don't** glance once and work from impressions. Reading down should yield 30+ specific values to truly lift.

### Step 4: Vocalize the System You'll Use

After reviewing context, tell user what system you'll use:

```markdown
Based on your codebase and product screenshots, the design system I've extracted:

**Colors**
- Primary: #C27558 (from tokens.css)
- Background: #FDF9F0
- Text: #1A1A1A
- Muted: #6B6B6B

**Typography**
- Display: Instrument Serif (from global.css @font-face)
- Body: Geist Sans
- Mono: JetBrains Mono

**Spacing** (from your scale system)
- 4, 8, 12, 16, 24, 32, 48, 64

**Shadow patterns**
- `0 1px 2px rgba(0,0,0,0.04)` (subtle card)
- `0 10px 40px rgba(0,0,0,0.1)` (elevated modal)

**Border-radius**
- Small components 4px, cards 12px, buttons 8px

**Component vocabulary**
- Button: filled primary, outlined secondary, ghost tertiary, all 8px radius
- Card: white background, subtle shadow, no border

I'll start working with this system. Confirm no issues?
```

After user confirms, start working.

## Designing from Scratch (Fallback When No Context)

**Strong warning**: Output quality will significantly decline in this scenario. Tell user clearly.

```markdown
You don't have design context, so I can only work from general intuition.
Output will be "looks OK but lacks uniqueness".
Are you willing to continue, or should we first gather some reference materials?
```

If user insists you proceed, make decisions in this order:

### 1. Choose an Aesthetic Direction
Don't give generic results. Pick a clear direction:
- brutally minimal
- editorial/magazine
- brutalist/raw
- organic/natural
- luxury/refined
- playful/toy
- retro-futuristic
- soft/pastel

Tell user which you chose.

### 2. Choose a Known Design System as Skeleton
- Use Radix Colors for color schemes (https://www.radix-ui.com/colors)
- Use shadcn/ui for component vocabulary (https://ui.shadcn.com)
- Use Tailwind spacing scale (multiples of 4)

### 3. Choose Distinctive Font Pairings

Don't use Inter/Roboto. Recommended combinations (from Google Fonts):
- Instrument Serif + Geist Sans
- Cormorant Garamond + Inter Tight
- Bricolage Grotesque + Söhne (paid)
- Fraunces + Work Sans (note Fraunces overused by AI)
- JetBrains Mono + Geist Sans (technical feel)

### 4. Every Key Decision Has Reasoning

Don't choose silently. Write in HTML comments:

```html
<!--
Design decisions:
- Primary color: warm terracotta (oklch 0.65 0.18 25) — fits the "editorial" direction  
- Display: Instrument Serif for humanist, literary feel
- Body: Geist Sans for cleanness contrast
- No gradients — committed to minimal, no AI slop
- Spacing: 8px base, golden ratio friendly (8/13/21/34)
-->
```

## Import Strategy (When User Provides Codebase)

If user says "import this codebase for reference":

### Small (<50 files)
Read everything, internalize the context.

### Medium (50-500 files)
Focus on:
- `src/components/` or `components/`
- All styles/tokens/theme related files
- 2-3 representative full-page components (Home.tsx, Dashboard.tsx)

### Large (>500 files)
Have user specify focus:
- "I'm making settings page" → read existing settings-related
- "I'm making a new feature" → read overall shell + closest reference
- Don't aim for completeness, aim for accuracy

## Working with Figma/Design Files

If user provides Figma link:

- **Don't** expect you can directly "convert Figma to HTML" — that requires additional tools
- Figma links usually aren't publicly accessible
- Ask user to: Export as **screenshots** for you + tell you specific color/spacing values

If only given Figma screenshots, tell user:
- I can see the visuals, but can't extract exact values
- For key numbers (hex, px) please tell me, or export as code (Figma supports this)

## Final Reminder

**A project's design quality ceiling is determined by the quality of context you obtain**.

Spending 10 minutes gathering context is more valuable than spending 1 hour creating hi-fi from scratch.

**When encountering no context, prioritize asking user for it, rather than forcing ahead**.
