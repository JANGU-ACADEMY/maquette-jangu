# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the visual identity and UI design system for **Jangu Academy** — a Senegalese EdTech platform for secondary school students (13–19 ans). The name comes from the Wolof word « jàng » (apprendre). The platform targets two product lines: **Formations** (on-demand courses) and **Classes Premium** (fixed-duration cohort with live lessons and human follow-up).

This repository contains no build system, no package manager, and no test suite. It is a design deliverable: HTML mockups, brand assets, and brand documentation.

## File Organization

- `*.dc.html` — design mockup files (standalone, open directly in a browser, no server needed)
- `Jangu - Brand Board (autonome).html` — fully self-contained brand board (no external dependencies)
- `support.js` / `image-slot.js` — runtime support for the `.dc.html` mockups; do not edit without understanding the image-slot system
- `.image-slots.state.json` — tracks image placeholder state across mockups
- `logo/svg/` — authoritative vector logo files
- `logo/png/` — bitmap exports (transparent background) for tools that don't accept SVG
- `Jangu-Kit-Marque/` — brand kit to share with team and service providers
- `export-bannieres/` and `Jangu-Kit-Marque/02-bannieres-reseaux/` — social media banners at native platform dimensions
- `livrable/` — validated deliverables: interactive HTML prototypes (`interactif/`) and the brand charter (`charte/`)
- `scraps/` — working files, not for distribution

## Design System Tokens

```css
--vert-jangu:    #0E6B54   /* primary: buttons, links, active state */
--vert-profond:  #0A5443   /* dark backgrounds, hover */
--vert-voile:    #E6F0EC   /* light surfaces, active background */
--or-safran:     #F4B01F   /* accent — use sparingly, never on thin text */
--or-brule:      #D89610   /* accent hover */
--charbon:       #1A1D1B   /* body text, headings */
--blanc-casse:   #F7F5EF   /* page background */
--gris-sable:    #D8D5CC   /* borders, dividers */
--erreur:        #D64545   /* errors, failed payments */

--titre:  'Poppins', sans-serif;  /* weight 600/700 */
--texte:  'Inter', sans-serif;    /* weight 400/500/600 */

/* Type scale (mobile) */
--h1: 32px / line-height 1.1  / Poppins 700
--h2: 24px / line-height 1.2  / Poppins 600
--h3: 20px / line-height 1.3  / Poppins 600
--corps: 16px / line-height 1.55 / Inter 400
--meta: 14px / line-height 1.4 / Inter 500   /* absolute minimum */

--rayon-petit: 12px   --rayon-moyen: 20px   --rayon-grand: 28px
```

Color balance target: **60 % neutrals · 30 % green · 10 % gold.**

## Non-negotiable Brand Rules

**Logo**
- Three valid versions only: color (default), white (dark/photo backgrounds), charbon (monochrome print).
- Never distort, recolor, add shadows, gradients, or outlines.
- Minimum size: 24 px tall on screen, 8 mm in print.
- Protection zone: empty space equal to the height of the gold dot on all four sides.
- Below 24 px, simplify the symbol to 2 points (mid dot + gold summit).

**Gold (#F4B01F)**
- Never use on thin text or small characters.
- Only for: logo summit, CTA button, progress milestones, success checkmarks, section rule accents.

**Photography**
- Real Senegalese secondary school students only. Warm, natural light.
- Never use generic Western stock photography.

**Forbidden iconography everywhere:** book, graduation cap, pencil, lightbulb, brain, chalkboard, default corporate blue.

**Forbidden visual patterns:** aggressive gradients, emoji, colored left-border containers, overexposed fonts (Inter as heading, Roboto, Arial), decorative data/stats.

## Platform Context (affects all design decisions)

- **Mobile-first on entry-level Android**, often used in direct sunlight → high contrast, maximum readability, minimal graphics, lightweight pages.
- **Prices in FCFA.** Payment via mobile money (Wave, Orange Money). Never mention credit cards.
- **Touch targets**: never below 44 px.
- **Text floor**: never below 14 px on mobile, 24 px on slides, 12 pt in print.
- The platform is **objective-agnostic**: launch priorities are BFEM and Bac S2, but identity must not be locked to those exams.
- Respect `prefers-reduced-motion` in any animations.

## Key Design Decisions Already Validated

- **Classe Premium vs. cours à la demande** are visually distinct at a glance: Premium has a solid green banner + gold badge + enrollment counter + solid green CTA; on-demand has a pale green left rail + cream background + no counter + outline CTA.
- **Enrollment counter** uses two variables (enrolled count + launch threshold): fills green below 50 %, gold between 50–99 % (social urgency zone), green again at 100 % (launched).
- **Icons**: Lucide library, 24 px grid, 2 px stroke, rounded caps and corners. Two states — default (grey stroke on cream, sand border) and active (vert-voile background, vert-jangu stroke, gold accent on key detail only).

## Still Hypotheses (do not treat as final)

- Class Premium prices: 7 500 FCFA/mo (Bac S2), 5 000 (BFEM), 9 000 (Santé concours).
- On-demand prices: 3 000–4 000 FCFA, 12-month access.
- "2 premiers mois offerts" badge — currently on Classes Premium only.

## What Remains to Be Designed

- Individual on-demand course page (behind "Voir le cours").
- Registration/payment tunnel: pre-registration → mobile money deposit → confirmation → diaspora payment link sharing.
- Desktop versions of all screens.