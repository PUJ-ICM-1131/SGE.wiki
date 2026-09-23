---
name: Agrotech Fieldwork
colors:
  surface: '#f0fdeb'
  surface-dim: '#d1decd'
  surface-bright: '#f0fdeb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eaf7e6'
  surface-container: '#e4f2e0'
  surface-container-high: '#dfecda'
  surface-container-highest: '#d9e6d5'
  on-surface: '#131e13'
  on-surface-variant: '#424940'
  inverse-surface: '#283327'
  inverse-on-surface: '#e7f5e3'
  outline: '#72796f'
  outline-variant: '#c2c9bd'
  surface-tint: '#3f683e'
  primary: '#052f0c'
  on-primary: '#ffffff'
  primary-container: '#1e4620'
  on-primary-container: '#87b483'
  inverse-primary: '#a4d29f'
  secondary: '#904d00'
  on-secondary: '#ffffff'
  secondary-container: '#fe932c'
  on-secondary-container: '#663500'
  tertiary: '#002c39'
  on-tertiary: '#ffffff'
  tertiary-container: '#004456'
  on-tertiary-container: '#62b3d2'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#c0efba'
  primary-fixed-dim: '#a4d29f'
  on-primary-fixed: '#002105'
  on-primary-fixed-variant: '#274f28'
  secondary-fixed: '#ffdcc3'
  secondary-fixed-dim: '#ffb77d'
  on-secondary-fixed: '#2f1500'
  on-secondary-fixed-variant: '#6e3900'
  tertiary-fixed: '#b9eaff'
  tertiary-fixed-dim: '#81d1f0'
  on-tertiary-fixed: '#001f29'
  on-tertiary-fixed-variant: '#004d62'
  background: '#f0fdeb'
  on-background: '#131e13'
  surface-variant: '#d9e6d5'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '800'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-xl-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '800'
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 22px
    fontWeight: '700'
    lineHeight: 30px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 20px
    fontWeight: '700'
    lineHeight: 28px
  headline-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-lg:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.03em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  gutter: 1rem
  gutter-tablet: 1.5rem
  gutter-desktop: 2rem
  margin: 1rem
  margin-tablet: 2rem
  margin-desktop: 3rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.25rem
---

## Brand & Style

This design system serves livestock operators, dairy managers, and field hands working in demanding agricultural environments. The visual language bridges heavy-duty utility and modern agricultural intelligence. Rather than feeling like abstract consumer software, the interface behaves like an essential farm tool: dependable, legible under direct sunlight, grounded in natural tones, and functional with one-handed or gloved operation.

The aesthetic direction combines **Corporate / Modern agrotech precision** with **Tactile, high-visibility field pragmatism**:
- **Field Ergonomics:** All actionable zones exceed standard mobile footprints (minimum 48px touch targets) with generous spacing to avoid false taps during field inspections.
- **Sunlight Legibility:** Surfaces reject low-contrast gray-on-gray layering in favor of crisp warm sand canvases, high-contrast dark forest slate typography, and decisive semantic indicators.
- **Agricultural Authority:** Earthy, deep forest greens evoke healthy pasture and livestock stewardship, paired with warm ochre accents reminiscent of harvest, grain, and high-priority field actions.

## Colors

The palette is anchored in high-visibility nature tones calibrated for direct daylight exposure and quick scanning in barns, pastures, and milking parlors.

### Core Roles
- **Primary (`#1E4620` / `#2D6A4F`):** Deep agricultural forest green. Dictates core brand presence, primary navigation bars, primary submit actions, and active livestock herd states.
- **Secondary (`#D97706` / `#B45309`):** Warm amber/ochre. Designates urgent tasks, feed alerts, pending veterinary interventions, and high-emphasis floating action targets.
- **Tertiary (`#0E7490`):** Crisp cyan-slate. Dedicated exclusively to dairy operations, bulk milk tank volumes, cooling temperatures, and yield telemetry.
- **Neutral Surface & Base:** 
  - Canvas Base: `#F4F1EA` (Warm field sand) to mitigate screen glare compared to harsh pure white.
  - Surface Containers: `#FFFFFF` (Crisp daylight white) for elevated record cards and data tables.
  - Borders & Outlines: `#D8D2C2` (Muted loam) providing structured separation without visual clutter.

### Typography Neutrals
- **Text Primary (`#142314`):** Near-black deep forest slate providing maximum contrast against warm sand and white backdrops (exceeding WCAG AAA standards).
- **Text Secondary (`#3D4D3D`):** Olive-tinted charcoal for field labels, timestamps, and secondary identifiers.
- **Text Muted (`#657565`):** Subdued green-gray strictly reserved for inactive hints and secondary metadata.

### Domain Semantics
- **Yield & Positive Cash Flow (`#047857` / Emerald):** Milk weight surplus, calving success, positive gross revenue.
- **Health Alert & Field Loss (`#B91C1C` / Deep Ruby):** Withdrawal periods, mastitis alerts, sick pen isolation, immediate supply deficit.
- **Warning & Pre-Weaning (`#D97706` / Ochre):** Gestation countdowns, scheduled vaccine windows, quarantine monitoring.

## Typography

The typographic hierarchy prioritizes rapid character discrimination across harsh outdoor glare and fast-paced pen walks.

- **Primary Typeface (Plus Jakarta Sans):** Selected for wide counters, tall x-height, and robust geometric terminals that remain legible on high-density displays tilted in direct sunlight. Heavy weights (`700` and `800`) are used for key metric values (e.g., current milk tank capacity, animal ear tag titles).
- **Technical & Data Typeface (JetBrains Mono):** Dedicated to national livestock identifier codes (RFID / Ear tags), temperature logs, somatic cell count (SCC) measurements, and decimal batch quantities. Monospaced tabular figures guarantee column stability in fast-scrolling livestock inventories.
- **Field Legibility Rule:** No dynamic UI body copy drops below 13px. Critical animal states, dosages, and batch numbers must use `JetBrains Mono` at `600` weight or higher to prevent visual ambiguity between digits like `0`, `O`, `8`, and `B`.

## Layout & Spacing

Field operations require an ergonomic layout tailored for one-handed handheld use on mobile devices and rugged mounted tablets in tractors or milking stations.

### Grid & Canvas Structure
- **Mobile (<640px):** 4-column fluid layout with `1rem` (16px) margins and `1rem` gutters. All primary CTAs and critical data panels dock within the lower 60% of the screen (thumb zone).
- **Tablet (640px - 1024px):** 8-column layout with `2rem` outer margins. Accommodates split-view pen inspections (herd list on left, animal biometric sheet on right).
- **Desktop / Farm Office (>1024px):** 12-column layout max-width constrained to `1280px` with `3rem` margins for dense herd ledger analysis and batch reporting.

### Spatial Rhythm
Layout vertical rhythm relies strictly on the `4px` / `8px` baseline. Padding within components handling operational data must never compress touch boundaries:
- Standard list entries and metric tiles enforce minimum vertical heights of 56px.
- Separation between unrelated card modules utilizes `space-lg` (24px) to prevent accidental neighboring clicks on rough terrain.

## Elevation & Depth

To maximize sunlight contrast and eliminate muddy visual artifacts, the design system utilizes **crisp tonal layering paired with low-contrast structural borders**, rather than heavy blurred drop shadows.

- **Level 0 (Canvas):** Deep warm cream-sand (`#F4F1EA`). Acts as the non-reflective background surface.
- **Level 1 (Card & Module Layer):** Pure stark white (`#FFFFFF`) with a 1px solid perimeter border (`#D8D2C2`). Provides clean cutouts against the field sand canvas without relying on subtle shadows that wash out outdoors.
- **Level 2 (Active Inspection & Floating Elements):** Pure white surface elevated with an ambient, tinted ground contact shadow: `0 4px 16px -2px rgba(20, 35, 20, 0.12)`, anchored by a 1px primary-tinted border (`#C2CDC2`).
- **Level 3 (Modal Sheets & Veterinary Drawers):** High-level overlay surface using `#FFFFFF`, backed by a warm tinted dimming scrim (`rgba(20, 35, 20, 0.55)`).

## Shapes

The design system maintains a **Rounded (Level 2)** shape architecture, delivering an approachable agrotech aesthetic that remains structurally organized.

- **Data Cards and Metric Tiles:** Styled with `0.5rem` (8px) corner radius to preserve maximum interior grid area for dense agricultural metrics.
- **Interactive Buttons & Form Fields:** Built with `0.5rem` (8px) radius, providing a tactile, firm press target.
- **Status Indicators & Categorical Badges:** Rendered as full pill shapes (`9999px`) to create an immediate shape distinction between interactive layout cards and informational state tags.

## Components

### Buttons & Interactive Controls
- **Primary Buttons:** Minimum height of 48px (52px on mobile views). Filled deep forest green (`#1E4620`) with stark white bold text and 8px corners. Active press feedback shifts to `#143116` with a micro-scale of `0.98`.
- **Secondary / Action Buttons:** Minimum height 48px. Warm amber fill (`#D97706`) with pure white text, reserved for rapid field triggers: "Log Milk", "Record Birth", or "Add Treatment".
- **Outline Buttons:** 1.5px solid border (`#1E4620`), clear transparent background, high-contrast forest text.

### Status Chips & Badges
- Built as full pill shapes with minimum heights of 28px and horizontal padding of 12px.
- **Quarantine / Medical Alert:** Ruby background tint (`#FEE2E2`), ruby text (`#991B1B`), 1px ruby border (`#FCA5A5`).
- **Lactation / High Milk Yield:** Cyan background tint (`#CFFAFE`), cyan text (`#0E7490`), 1px cyan border (`#67E8F9`).
- **Dry Cow / Gestation:** Amber background tint (`#FEF3C7`), amber text (`#92400E`), 1px amber border (`#FCD34D`).
- Typography across all badges strictly utilizes `label-sm` (`JetBrains Mono`, 11px, weight `600`).

### Field Record Cards
- Constructed on pure white (`#FFFFFF`) with a 1px solid border (`#D8D2C2`) and an 8px radius.
- Cards feature a distinct 4px colored vertical status spine on the leading left edge (e.g., green for healthy active herd member, amber for pending vaccine, ruby for withholding milk status).
- Interior padding set to `16px` (`space-md`).

### Form Inputs & Numeric Steppers
- Height standard of 52px with 16px internal padding. 
- Border is 1.5px solid `#B8B09D` on resting state, transitioning to 2px solid `#1E4620` on active focus.
- Numeric fields (liters produced, dosage ml, animal weight in kg) incorporate dedicated wide increment/decrement stepper handles (+ / -) sized at 48x48px each, allowing adjustment with wet or gloved hands.

### Selection Controls (Checkboxes & Radios)
- Checkboxes and radio buttons feature explicit 24x24px dimensions with a 48x48px transparent touch hit-box.
- Selected state displays deep green fill (`#1E4620`) with a bold 2.5px white checkmark icon.

### Specialized Agrotech Components
- **Livestock ID Bar:** A fixed visual header component featuring the official 12-to-15-digit national tag number displayed in `label-lg` `JetBrains Mono` alongside a quick-glance visual ear-tag replica badge.
- **Bulk Milk Tank Level Gauge:** A high-contrast segmented vertical or horizontal progress gauge filled with tertiary cyan (`#0E7490`), featuring bold threshold indicators for max tank capacity and target cooling temperature (3.5°C–4.0°C).