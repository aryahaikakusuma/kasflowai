---
name: KasFlowAI
description: Architectural Forest Green visual system for Indonesian B2B Invoice-to-Cash and Coretax DJP compliance.
colors:
  forest-dark-base: "#071511"
  forest-dark-canopy: "#0D2620"
  forest-dark-surface: "#0F2A23"
  forest-primary: "#173F35"
  logo-forest: "#175E34"
  forest-hover: "#0F3028"
  forest-active: "#0B251F"
  sage-soft: "#E5EEE8"
  sage-tint: "#DCEAE1"
  emerald-settled: "#11764F"
  emerald-soft: "#E7F4EB"
  live-dot: "#1B9764"
  whatsapp-channel: "#176C43"
  whatsapp-soft: "#E7F3EA"
  amber-gate: "#895500"
  amber-dot: "#C98212"
  amber-soft: "#FFF1D2"
  crimson-block: "#B9383E"
  crimson-soft: "#FCEDEE"
  info-slate: "#255E87"
  info-soft: "#EAF1F8"
  pure-white: "#FFFFFF"
  warm-bone: "#F9F9F7"
  subtle-tint: "#F4F4F0"
  sidebar-paper: "#FCFCFA"
  border-hairline: "#DEDFD6"
  border-control: "#79877D"
  ink-primary: "#17241F"
  ink-secondary: "#5B675E"
  ink-soft: "#617066"
  on-forest: "#FFFFFF"
  on-forest-muted: "#A9C2B6"
  dark-emerald: "#8DE2B9"
  dark-amber: "#F8D489"
  dark-crimson: "#F7B3B7"
  dark-info: "#9AC7EA"
typography:
  display:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "3.75rem"
    fontWeight: 500
    lineHeight: 1.06
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "2.75rem"
    fontWeight: 500
    lineHeight: 1.14
    letterSpacing: "-0.03em"
  headline-sm:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "2.25rem"
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Schibsted Grotesk, system-ui, sans-serif"
    fontSize: "1.35rem"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.02em"
  lead:
    fontFamily: "Public Sans, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 500
    lineHeight: 1.45
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Public Sans, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: "0em"
  label:
    fontFamily: "Public Sans, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "0em"
  code:
    fontFamily: "IBM Plex Mono, Consolas, monospace"
    fontSize: "0.75rem"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: "0.01em"
    fontFeature: "'tnum' 1"
rounded:
  none: "0px"
  sm: "6px"
  md: "8px"
  lg: "12px"
  pill: "999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "32px"
  2xl: "48px"
  3xl: "64px"
  section-gap: "96px"
components:
  button-primary:
    backgroundColor: "{colors.forest-primary}"
    textColor: "{colors.on-forest}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "0 20px"
    height: "44px"
  button-inverted:
    backgroundColor: "{colors.pure-white}"
    textColor: "{colors.forest-dark-base}"
    typography: "{typography.label}"
    rounded: "{rounded.md}"
    padding: "0 20px"
    height: "44px"
  badge-tag:
    backgroundColor: "{colors.forest-dark-canopy}"
    textColor: "{colors.on-forest}"
    typography: "{typography.code}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  badge-gate:
    backgroundColor: "{colors.amber-soft}"
    textColor: "{colors.amber-gate}"
    typography: "{typography.code}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  card-grid:
    backgroundColor: "{colors.pure-white}"
    textColor: "{colors.ink-primary}"
    rounded: "{rounded.none}"
    padding: "24px"
  card-glass-dark:
    backgroundColor: "{colors.forest-dark-surface}"
    textColor: "{colors.on-forest}"
    rounded: "{rounded.lg}"
    padding: "24px"
  input-field:
    backgroundColor: "{colors.pure-white}"
    textColor: "{colors.ink-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: "10px 14px"
    height: "44px"
---

# Design System: KasFlowAI

## Overview

**Creative North Star: "The Architectural Forest Ledger"**

KasFlowAI combines editorial fintech precision with calm, verifiable Indonesian B2B tax governance. Marketing surfaces (`/`) alternate **Deep Forest Canopy atmospheric dark bands** (Hero, Ecosystem & Governance Rail, Closing CTA) with **crisp pure-white architectural hairline-framed sections** separated by 1px structural rails (`#DEDFD6`). Operational surfaces (`/app`) stay on quiet warm bone (`#F9F9F7`) and crisp white work panels with zero nested cards.

**Key Characteristics:**
- Shared token and reusable component foundation (`design/tokens.css` + `design/components.css`) aligned with shadcn/ui primitives (`Button`, `Button Group`, `Badge`, `Breadcrumb`, `Tabs`, `Trace`, `Code Block`, `Item`, `Marker`, `Progress`, `Alert`, `Accordion`, `Separator`, `Kbd`).
- Single cohesive Forest Green color family (`#071511` → `#0D2620` → `#173F35` → `#11764F` → `#E5EEE8`) paired with crisp white architectural grids and strict semantic separation for WhatsApp, Amber HITL gates, and Crimson Pasal 49/33b blocks.
- Sharp two-tone editorial headlines in self-hosted **Schibsted Grotesk**, paired with self-hosted **Public Sans** for UI/body and **IBM Plex Mono** for machine identifiers, XML/JSON code blocks, and SHA-256 digests.
- Flat structural honesty: zero gimmicky tilted 3D CSS slabs, zero hard-offset shadows, zero repeating diagonal stripes, zero nested card-inside-card clutter, and zero invented client logos or testimonials.

## Colors

### Primary & Atmospheric Forest
- **Deep Forest Night & Canopy** (`forest-dark-base` `#071511`, `forest-dark-canopy` `#0D2620`, `forest-dark-surface` `#0F2A23`): Atmospheric dark marketing bands with subtle radial canopy glow in `#173F35` and `#11764F`. Never pure `#000000`.
- **Deep Forest Ink** (`forest-primary` `#173F35`, hover `#0F3028`, active `#0B251F`): Primary buttons on light surfaces, active accents, dark label tags, and focus rings.
- **Soft Sage & Celadon** (`sage-soft` `#E5EEE8`, `sage-tint` `#DCEAE1`): Selected rows, subtle hover states, and selection highlights.

### Semantic Separation
- **Botanical Emerald** (`emerald-settled` `#11764F`, `emerald-soft` `#E7F4EB`, `live-dot` `#1B9764`): Verified matches (`Selisih Rp0`), settled allocations, and active status dots.
- **WhatsApp Channel** (`whatsapp-channel` `#176C43`, `whatsapp-soft` `#E7F3EA`): Channel badge only; never conflated with message approval.
- **Warm Stamp Amber** (`amber-gate` `#895500`, `amber-soft` `#FFF1D2`): Human-in-the-Loop gates (`> Rp25jt`, `PPN > Rp500`, `Confidence < 95%`, `VIP Draft-Only`).
- **Crimson Tax Seal** (`crimson-block` `#B9383E`, `crimson-soft` `#FCEDEE`): Hard tax blocks (`PER-11/PJ/2025 Pasal 49 & 33b`) and destructive actions.

### Light Neutrals & Hairlines
- **Pure White & Warm Bone** (`pure-white` `#FFFFFF`, `warm-bone` `#F9F9F7`, `subtle-tint` `#F4F4F0`): Crisp editorial sections and calm operational ground.
- **Hairline & Control Borders** (`border-hairline` `#DEDFD6`, `border-control` `#79877D`): Structural 1px vertical rails and border-collapsed grids versus interactive control borders.
- **Ink Ramp** (`ink-primary` `#17241F`, `ink-secondary` `#5B675E`, `ink-soft` `#617066`): Two-tone headlines combine `ink-primary` with `ink-soft` muted completions (≥5:1 contrast on white).

### Named Rules
- **The One-Brand-Family Rule.** Every atmospheric dark band, light accent, and tag draws strictly from the Forest, Emerald, Sage, Warm Bone, and semantic Amber/Crimson system.
- **The Semantic Separation Rule.** WhatsApp green, Amber HITL gate, Crimson Pasal 49 block, and Emerald verified completion always pair with explicit Indonesian status text.
- **The Tabular Money Rule.** Every Rupiah value (`Rp33.300.000`), percentage, DSO/TOP count, and invoice ID enforces `font-variant-numeric: tabular-nums` and Indonesian `id-ID` formatting.
- **The Zero-Em-Dash Marketing Rule.** Zero em-dashes (`—`) appear anywhere in landing page copy.
- **The No-Nested-Cards Rule.** Separate content using 1px border-collapsed grids and hairline dividers rather than stacking bordered cards inside cards.

## Typography

- **Display / Headings:** `Schibsted Grotesk` (self-hosted variable WOFF2 in `design/fonts/schibsted-grotesk.css`, weights 400–700). Tight negative tracking (`-0.035em` display, `-0.03em` section headings).
- **Body / UI:** `Public Sans` (self-hosted variable WOFF2 in `design/fonts/public-sans.css`, weights 400–600). Body measure capped at `60–65ch`.
- **Code / Identifiers:** `IBM Plex Mono` (`0.75rem`, `tabular-nums`) for invoice IDs, masked NPWP/NITKU, XML/JSON `Code Block` previews, dark monospace tags, and SHA-256 digests.

## Shapes & Elevation

- **Locked Radius Scale:** `0px` (border-collapsed architectural grid cells), `6px` (badges, dark label tags, tabs, kbd), `8px` (buttons, code blocks, alerts), `12px` (dark glass hero showcase panels, closing CTA banner), `999px` (circular pipeline nodes, status dots, progress tracks).
- **Shadows:** Soft forest-tinted shadows only (`0 2px 6px rgba(7, 21, 17, 0.06)`, `0 24px 60px rgba(3, 10, 8, 0.55)`). Zero hard-offset unblurred shadows.

## Shared Reusable Components (`design/components.css`)

- `ui-btn` & `ui-btn-group`: Primary forest, inverted crisp white (on dark forest), dark glass outline, light outline, ghost, 44px touch targets, `scale(0.98)` press feedback.
- `ui-badge` & `ui-badge--tag`: Compact 24px neutral hairline badges (`#FFFFFF`, `1px solid #DEDFD6`, `#17241F` ink) with 6px semantic status dots (Emerald `#11764F`, Amber `#C98212`, Crimson `#B9383E`), icon-colored WhatsApp chips, quiet Warm Bone metadata chips, and 22px dark-forest monospace architectural tags (`ui-badge--tag`).
- `ui-trace`: Step-by-step deterministic verification trace (`ui-trace`, `ui-trace--dark`) for hero showcase, feature previews, and role views.
- `ui-code`: Structured `Code Block` with header filename, line numbers, semantic highlight rows, and working copy action.
- `ui-tabs`, `ui-item`, `ui-progress`, `ui-breadcrumb`, `ui-alert`, `ui-accordion`, `ui-marker`, `ui-sep-h`, `ui-sep-v`.

## Do's and Don'ts

### Do:
- Import `design/tokens.css` and `design/components.css` as the single source of truth before page CSS.
- Alternate dark atmospheric Forest bands and crisp white architectural hairline-framed sections intentionally.
- Preserve all 5 non-bypassable hard gates (`> Rp25jt`, `PPN > Rp500`, `Confidence < 95%`, `VIP Draft-Only`, `Wajib Pajak Sign-Off`) and label all demo figures `Data Simulasi Ilustratif` / `Target Pilot Y0`.

### Don't:
- Don't nest bordered cards inside cards, use zero-blur hard-offset shadows, or draw repeating diagonal stripe fills.
- Don't invent customer logos, fake testimonials, or unverified ROI claims.
- Don't skip heading levels (`h1` → `h2` → `h3`) or add decorative eyebrows above section headings.
