# KasFlowAI Design System Specification

**Architectural Forest Ledger**
Single source of truth for KasFlowAI web surfaces:
- Tokens: `design/tokens.css`
- Reusable Components: `design/components.css`
- Living Showcase: `design/design-system.html`
- Root Reference: `DESIGN.md`
- Product Truth: `PRODUCT.md`

---

## 1. Visual Architecture

KasFlowAI pairs **Deep Forest atmospheric dark surfaces** (`#071511` / `#0D2620` / `#173F35`) with **crisp light architectural grids** (`#FFFFFF` / `#F9F9F7`, framed by 1px `#DEDFD6` structural hairlines):

- **Landing Page (`design/landing.html`, Persuade):** Alternates dark atmospheric Forest bands (Sticky Header + Hero Showcase, Ecosystem & Governance Rail, Closing CTA Banner) with crisp white hairline-framed sections and two-tone headlines.
- **Dashboard (`design/dashboard.html`, Operate):** Anchors navigation on a persistent `248px` Deep Forest sidebar while keeping all operational work surfaces (`#overview`, `#review`, `#collection-tax`) calm, flat, and scan-first on Warm Bone and Pure White.
- **Design System (`design/design-system.html`, Read):** Consumes `tokens.css` and `components.css` directly with click-to-copy tokens and live component specimens.

---

## 2. Color Tokens (`design/tokens.css`)

### Brand & Dark Atmospheric Forest
| CSS Variable | Hex | Role |
|---|---|---|
| `--kf-dark-base` | `#071511` | Deep Forest Night canvas (Hero, Ecosystem, Closing, Sidebar) |
| `--kf-dark-canopy` | `#0D2620` | Dark canopy mid-tone, dark tags, toast, tooltip |
| `--kf-dark-surface` | `#0F2A23` | Dark glass showcase panel and dark controls |
| `--kf-brand` | `#173F35` | Primary forest CTA, focus ring, active nav |
| `--kf-brand-hover` | `#0F3028` | Primary hover state |
| `--kf-brand-active` | `#0B251F` | Primary active state |
| `--kf-brand-soft` | `#E5EEE8` | Soft sage hover, selected rows, featured tier |
| `--kf-on-dark` | `#F4F7F5` | Primary text on dark forest |
| `--kf-on-dark-muted` | `#A9C2B6` | Secondary text on dark forest |
| `--kf-dark-emerald` | `#8DE2B9` | Verified/active indicator on dark forest |
| `--kf-dark-amber` | `#F8D489` | HITL warning indicator on dark forest |
| `--kf-dark-crimson` | `#F7B3B7` | Tax block indicator on dark forest |

### Light Neutrals & Hairlines
| CSS Variable | Hex | Role |
|---|---|---|
| `--kf-surface` | `#FFFFFF` | Editorial sections, operational panels, tables |
| `--kf-ground` | `#F9F9F7` | Warm Bone dashboard canvas, code blocks, document preview |
| `--kf-surface-subtle` | `#F4F4F0` | Tablist tracks, quiet subtle fills |
| `--kf-border-subtle` | `#DEDFD6` | 1px structural vertical rails and border-collapsed grids |
| `--kf-border-strong` | `#79877D` | Interactive inputs and button outlines |
| `--kf-text` | `#17241F` | Primary body and headline ink (15.5:1 on white) |
| `--kf-text-muted` | `#5B675E` | Supporting copy and metadata (>5:1 on white/bone) |
| `--kf-text-soft` | `#617066` | Muted second half of two-tone headlines (5.0:1 on white) |

### Semantic Status Separation
| CSS Variable | Hex | Soft Fill | Role |
|---|---|---|---|
| `--kf-success` | `#11764F` | `#E7F4EB` | `Selisih Rp0`, verified evidence, settled cash |
| `--kf-whatsapp` | `#176C43` | `#E7F3EA` | WhatsApp channel identity (never approval status) |
| `--kf-warning` | `#895500` | `#FFF1D2` | HITL review gates (`> Rp25jt`, `PPN > Rp500`, `VIP Draft-Only`) |
| `--kf-critical` | `#B9383E` | `#FCEDEE` | Hard tax blocks (`PER-11/PJ/2025 Pasal 49 & 33b`), destructive actions |
| `--kf-info` | `#255E87` | `#EAF1F8` | Neutral informational state |

---

## 3. Typography & Geometry

- **Display & Headings:** `Schibsted Grotesk` (self-hosted variable WOFF2 in `design/fonts/schibsted-grotesk.css`).
- **Body & Controls:** `Public Sans` (self-hosted variable WOFF2 in `design/fonts/public-sans.css`).
- **Identifiers & Code:** `IBM Plex Mono` (`0.75rem`, `tabular-nums`).
- **Locked Type Scale:** `0.75rem`, `0.875rem`, `1rem`, `1.125rem`, `1.35rem`, `2.25rem`, `2.75rem`, `3.75rem`.
- **Locked Radius Scale:** `0px` (`--kf-radius-none`), `6px` (`--kf-radius-sm`), `8px` (`--kf-radius-md`), `12px` (`--kf-radius-lg`), `999px` (`--kf-radius-pill`).
- **Elevation:** Forest-tinted soft shadows only (`--kf-shadow-sm`, `--kf-shadow-md`, `--kf-shadow-dark`). Zero unblurred hard-offset shadows.

---

## 4. Reusable Component Library (`design/components.css`)

All surfaces import `tokens.css` and `components.css` before surface CSS:
- `ui-btn` (`--primary`, `--inverted`, `--outline-dark`, `--ghost`, `--ghost-dark`, `--sm`, `--icon`) + `ui-btn-group`
- `ui-badge` (`--tag` 22px dark forest monospace tag; 24px neutral white chips with 6px semantic status dots `--emerald`, `--amber`, `--crimson`; icon-colored `--wa`; dark glass `--dark*`) + `ui-badge-group`
- `ui-trace` + `ui-trace--dark` (reasoning and deterministic gate steps)
- `ui-code` (header, line numbers, semantic diff highlights, copy action)
- `ui-tabs` + `ui-tabs--dark`
- `ui-item` (selectable border-divided queue/finding rows)
- `ui-progress`, `ui-alert`, `ui-accordion`, `ui-breadcrumb`, `ui-marker`, `ui-kbd`, `ui-sep-h`, `ui-sep-v`

---

## 5. Non-Negotiable Product & Craft Guardrails

1. **5 Hard Gates remain non-bypassable:** `> Rp25.000.000`, `Selisih PPN > Rp500`, `Confidence < 95%`, `VIP Draft-Only`, and `Wajib Pajak Sign-Off`.
2. **Honest labels always visible:** `Data Simulasi Ilustratif`, `Mode demo aktif`, and `Target Pilot Y0` (never invent client logos, testimonials, or historical ROI).
3. **Zero slop rules:** No nested cards, no hard-offset shadows, no repeating diagonal stripes, no decorative tiled grid gradients, no skipped heading levels, no eyebrows above section headings, and zero em-dashes in marketing copy.
