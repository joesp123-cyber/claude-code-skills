---
name: frontend-design-workflow
description: "End-to-end workflow for creating production-quality frontend designs using wireframes, brainstorming, and the frontend-design plugin. Use this skill when the user wants to build a polished UI, website, landing page, web app, or component and wants a structured design process rather than jumping straight to code. Triggers when user mentions 'design workflow', 'wireframe to code', 'design process', 'UI design pipeline', 'frontend brainstorm', or when they want to go from idea → wireframe → design plan → production code. Also use when the user has a wireframe or mockup and wants to turn it into high-quality code, or when they want to improve the visual quality of an existing frontend. Also covers the SEO basics every site needs (search-phrase page titles, compressed images, internal links). Also use it to check a design for AI-slop tells ('does this look AI-made', 'slop check', 'make it look less AI')."
---

# Frontend Design Workflow

A structured 5-step process for creating distinctive, production-grade frontends. Goes from idea → wireframe → brainstorm → design plan → polished code.

## Why This Workflow

Jumping straight from a description to code produces generic results. This workflow adds two critical steps — wireframing and brainstorming — that dramatically improve output quality by:
1. Separating **structure** (wireframe) from **aesthetics** (design plan)
2. Forcing deliberate design decisions before writing code
3. Making it easy to iterate on layout without rewriting code

## Prerequisites

### Required Plugins
If using Claude Code with Superpowers marketplace:
```
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace
/plugin install frontend-design@claude-plugins-official
```

If using Claude.ai: the frontend-design skill should be available. The brainstorm step can be done manually in conversation.

### Key Reference
The Anthropic frontend aesthetics cookbook contains principles for avoiding generic "AI slop" design:
https://github.com/anthropics/claude-cookbooks/blob/main/coding/prompting_for_frontend_aesthetics.ipynb

Core principles from the cookbook:
- Choose a BOLD aesthetic direction (brutalist, maximalist, editorial, organic, etc.)
- Avoid generic fonts (Inter, Roboto, Arial) — pick distinctive, characterful fonts
- Dominant colors with sharp accents beat timid, evenly-distributed palettes
- One well-orchestrated page load animation creates more delight than scattered micro-interactions
- Unexpected layouts: asymmetry, overlap, diagonal flow, grid-breaking elements

## The 5-Step Process

### Step 1: Define the Brief

Before any design work, capture these essentials:

**What are we building?**
- Type: landing page / dashboard / web app / component / portfolio / form
- Purpose: what problem does it solve? who uses it?
- Content: what text, images, data needs to be shown?

**What's the vibe?**
Pick ONE dominant aesthetic direction:
- Brutally minimal
- Maximalist chaos
- Retro-futuristic
- Organic / natural
- Luxury / refined
- Playful / toy-like
- Editorial / magazine
- Brutalist / raw
- Art deco / geometric
- Soft / pastel
- Industrial / utilitarian
- Dark / moody
- Corporate / clean (avoid if possible — too generic)

**Technical constraints:**
- Framework: HTML/CSS/JS, React, Vue, Svelte?
- Responsive requirements?
- Accessibility needs?
- Must integrate with existing design system?

**Inspiration:**
- Any reference sites or designs they like?
- Brand colors or existing identity?
- Specific fonts or typography preferences?

### Step 2: Generate Wireframes

Wireframes define STRUCTURE without aesthetics. This is critical — it's much easier to describe layout changes on a wireframe than on a finished design.

**Tools for wireframing:**
- https://bareminimum.design/ — minimal wireframe generator
- Gemini with image generation — describe layout, get wireframe
- Excalidraw (excalidraw.com) — hand-drawn style, great for quick sketches
- Figma — if the user already uses it
- Even pen and paper → photo upload works

**What a good wireframe shows:**
- Layout structure (header, hero, sections, footer)
- Content hierarchy (what's biggest, what's secondary)
- Navigation structure
- Component placement (cards, forms, tables, charts)
- Responsive breakpoints (optional but helpful)

**What a wireframe does NOT show:**
- Colors, fonts, shadows, gradients
- Final copy / text
- Images or illustrations
- Animations or interactions

**If the user doesn't have a wireframe:**
Help them create one by asking about layout preferences, then generate a simple ASCII or SVG wireframe:

```
┌─────────────────────────────────┐
│  Logo          Nav    Nav   CTA │
├─────────────────────────────────┤
│                                 │
│      Hero Headline              │
│      Subtitle text              │
│      [Primary CTA] [Secondary] │
│                                 │
├─────────┬───────────┬───────────┤
│ Card 1  │  Card 2   │  Card 3  │
│ Icon    │  Icon     │  Icon    │
│ Text    │  Text     │  Text    │
├─────────┴───────────┴───────────┤
│      Feature Section            │
│  Image left  │  Text right     │
├─────────────────────────────────┤
│      Footer                     │
└─────────────────────────────────┘
```

### Step 3: Brainstorm Design Direction

This is where the magic happens. Take the brief + wireframe and explore creative directions.

**If using Claude Code with Superpowers:**
```
/superpowers:brainstorm
```
Feed it:
- The brief from Step 1
- The wireframe from Step 2
- Ask it to propose 2-3 distinct aesthetic directions
- Answer its clarifying questions

**If using Claude.ai (manual brainstorm):**

Ask Claude to propose design directions. Structure the conversation:

"Based on this wireframe and brief, propose 3 distinct design directions. For each, specify:
1. **Name** — a descriptive 2-3 word name
2. **Aesthetic** — the overall feel and mood
3. **Typography** — specific font pairing (display + body)
4. **Color palette** — 4-5 colors with hex codes
5. **Key visual element** — the ONE thing that makes it memorable
6. **Layout twist** — how it departs from the wireframe for visual interest
7. **Motion** — what animates and how"

**Evaluate and choose:**
The user picks one direction (or mixes elements from multiple). Get confirmation before proceeding.

### Step 4: Create the Design Plan

Consolidate everything into a concrete design plan document:

```markdown
# Design Plan: [Project Name]

## Aesthetic Direction
[Chosen direction with reasoning]

## Typography
- Display: [Font name] — [where to use, weight, size range]
- Body: [Font name] — [where to use, weight, size range]
- Source: Google Fonts / Adobe Fonts / system

## Color Palette
- Primary: #XXXXXX — [usage]
- Secondary: #XXXXXX — [usage]
- Accent: #XXXXXX — [usage]
- Background: #XXXXXX
- Text: #XXXXXX
- Muted: #XXXXXX

## Layout
[Description referencing wireframe sections]
- [Section]: [specific layout decisions]
- Responsive: [breakpoint strategy]

## Components
- Cards: [style description]
- Buttons: [style, hover states]
- Navigation: [style, behavior]
- [Other components...]

## Motion & Interaction
- Page load: [animation sequence]
- Scroll: [triggered effects]
- Hover: [micro-interactions]
- Transitions: [between states]

## Visual Details
- Background treatment: [gradients, patterns, textures]
- Shadows: [style and usage]
- Borders: [style and usage]
- Spacing rhythm: [base unit]

## The "One Thing"
[What makes this design memorable and unforgettable]
```

### Step 5: Generate Production Code

Take the design plan + wireframe and generate the actual code.

**If using Claude Code:**
```
/frontend-design:frontend-design
```
Feed it the design plan from Step 4 and the wireframe from Step 2.

**If using Claude.ai:**
Provide the design plan and wireframe, then ask Claude to generate the code. Include these instructions:

"Generate production-ready code following this design plan. Requirements:
- Single HTML file with embedded CSS and JS (or single React component)
- Use the exact fonts and colors specified
- Implement all animations described
- Make it responsive
- The design should be distinctive — avoid anything that looks AI-generated
- Pay meticulous attention to spacing, typography, and visual details
- Include real content (not lorem ipsum) where possible
- Pass the AI-Slop Check below: none of the 20 tells unless deliberately chosen"

## AI-Slop Check (run before showing anything)

None of these is bad on its own, but when several pile up, a design reads as AI-made at a glance. Check every build against this list (and the UX tells below it for apps) before it ships. **Rule: zero by default. Allow at most two, and only when you chose each one on purpose for this brand and can say why.**

| # | Tell | Do this instead |
|---|---|---|
| 1 | Arrows on every button (→, ↗) | Plain labels; keep an arrow for at most one primary action that actually goes somewhere |
| 2 | Little dots between words (Fast · Simple · Secure) | Write a sentence, or a real list |
| 3 | Eyebrow labels above every heading | One eyebrow on the whole page at most, and only if it adds information |
| 4 | Cream / beige backgrounds | Pick the background from the brand: true white, a real brand tint, dark, or photography |
| 5 | One italic (or serif-swapped) word in the headline | Set the headline in one style; get emphasis from size, weight or layout |
| 6 | Sparkle / ✨ icons | No AI glyphs, ever, unless the product is literally an AI feature and the brand asks for it |
| 7 | Everything in a card | Let content sit on the page; use cards only for things that are truly separate, clickable objects |
| 8 | The word "quiet" (quiet luxury, quietly powerful) | Say the specific quality |
| 9 | Numbered sections (01 / 02 / 03) | Number only real sequences (steps, a process); otherwise use headings |
| 10 | Pulsing green "live" / status dots | Show status only for something that actually has a live status |
| 11 | Blurry glow / gradient blob behind the hero | Use a real image, product, illustration or a solid field |
| 12 | Instrument Serif (and the usual AI pairings it rides with) | Choose fonts for the brand; avoid the current default AI picks (Instrument Serif, Inter, Geist + serif italic) |
| 13 | Coloured left borders on cards and callouts | Use spacing, a heading or a background change |
| 14 | Three icon cards in a row (icon, title, two lines) | Vary the layout: one big feature plus a list, a comparison, a photo-led row, a table |
| 15 | Pills / badges above the headline ("New", "Now in beta") | Only for genuine news, and never as decoration |
| 16 | The word "real" (real results, real people, built for real teams) | Delete it, or be specific |
| 17 | Made-up stats (10x faster, 98% satisfaction, 500+ clients) | Use only numbers the client has given you and can back up. If there are none, show no stats |
| 18 | Two-word sentences. Like this. For drama. | Write full sentences with a subject and a verb |
| 19 | Every section fading/sliding in on scroll | Animate one or two things that matter; the rest just appears |
| 20 | Dithering / grain / halftone overlays as decoration | Only when it is the brand's actual visual language |

### UX tells (apps, dashboards, forms)

The same check for product screens. These make an interface feel AI-built even when it looks polished:

| # | Tell | Do this instead |
|---|---|---|
| 21 | Everything dumped on one screen and labelled | Progressive disclosure: show what's needed for this step; put advanced options behind "More options" or a later step |
| 22 | Everything competes for attention (animations, badges, colours, cards all shouting) | One primary action per screen, visually dominant; everything else quieter. If you squint, the next step should be obvious |
| 23 | The form mirrors the code (every backend parameter is an input: model, temperature, IDs, flags) | Be opinionated: ask only what the user must decide (usually 1–2 fields). Prefill the rest with smart defaults or infer them from context, and keep them editable under "Advanced" |

Quick test: count the inputs and buttons on the main screen, then ask "which of these does a first-time user actually need?" Hide or default the rest.

Words in 8, 16 and 18 are copy problems too: run the page copy through the `stop-slot` skill as well.

**How to run the check:** take a full-page screenshot, count how many tells appear, and list them with their location (e.g. "hero: pill above headline, blurry glow, italic word"). Fix every unjustified one, then re-screenshot. Say the count in your hand-off ("AI-slop check: 0 tells" or "1 tell, kept on purpose: ...").

## SEO Basics (every website build)

Three things that help a new site rank, checked before handover:

1. **Page titles are search phrases, not labels.** Nobody searches "Home" or "Our Services". Each page's `<title>` (and H1) is what a customer would type: "Freight forwarder in Felixstowe | Tarnwell", "Helical pile foundations UK | Offsite Bases". One main phrase per page, no two pages with the same title, about 50–60 characters.
2. **Compress every image before it ships.** Run images through TinyPNG/Squoosh, or convert to WebP/AVIF at the size they're shown (a 4000px photo in a 600px slot is wasted load time). Give each image `width`/`height` and `loading="lazy"` below the fold. Target: no image over ~200 KB, and the hero under ~150 KB.
3. **Link your pages to each other in the copy, not just the nav.** Reviews link to pricing or contact, services link to related case studies, blog posts link to the service they're about. Use descriptive link text ("see our ocean freight rates"), not "click here". Every page should be reachable from at least one other page's body text.

For a full technical audit (sitemap, canonicals, schema, Core Web Vitals), use the SEO audit skill if installed.

## Security

If the build has logins, forms that save data, payments, uploads or an AI chat, also follow the `app-security` skill before it ships.

## Iteration

After the first version:

1. **Review** — Does it match the design plan? Is it memorable? Does it pass the AI-Slop Check?
2. **Screenshot** — Take a screenshot and evaluate objectively
3. **Refine** — Identify specific elements to improve
4. **Regenerate** — Feed refinements back into the process

Common refinements:
- "The typography needs more contrast between heading and body sizes"
- "Add more whitespace between sections"
- "The animation on scroll is too subtle — make it more dramatic"
- "The color accent isn't visible enough — increase saturation"
- "This looks too corporate — push it more toward [aesthetic direction]"

## Quick Mode (Skip wireframing)

For small components or when the user already has a clear vision:

1. Get the brief (Step 1) — at minimum: what, vibe, constraints
2. Skip wireframe — describe layout in words
3. Brainstorm 2-3 directions (Step 3)
4. Pick one and go straight to code (Step 5)

This works for: single components, small sections, cards, forms, navbars.
NOT recommended for: full pages, multi-section layouts, complex dashboards.

## Anti-Patterns

- **Skipping the aesthetic choice** → results in generic design
- **Using "clean and modern" as a direction** → too vague, always produces the same thing
- **Starting with colors before layout** → leads to poor hierarchy
- **Using more than 2 fonts** → cluttered typography
- **Animating everything** → overwhelming, no focal point
- **Ignoring mobile** → always design mobile-first or at least responsive
- **Using stock patterns** → purple gradients on white, card grids with rounded corners, blue CTAs
- **Stacking AI-slop tells** → see the AI-Slop Check: any pile-up of them reads as AI-made
