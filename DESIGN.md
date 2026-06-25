# ESv10 Japanese B2B Landing Design System

## 1. Atmosphere & Identity

Premium Korean beauty device for Japanese salon owners. The interface should feel warm, clinical, and consultation-ready rather than decorative. The signature is cream editorial surfaces with restrained brown typography and muted gold accents.

## 2. Color

| Role | Token | Light | Dark | Usage |
|------|-------|-------|------|-------|
| Surface primary | --brand-cream | #F5EDD8 | #1F1712 | Page background |
| Surface soft | --brand-cream-soft | #F1EAD8 | #2A1F15 | Section tonal shift |
| Surface light | --brand-cream-light | #FFFDF7 | #3D2E1F | Speech/card surfaces |
| Text primary | --brand-brown | #2A1F15 | #F5EDD8 | Headlines and body |
| Text secondary | --brand-brown-soft | #5C4A3A | #D7B269 | Supporting copy |
| Accent primary | --brand-gold | #B8985A | #D7B269 | Brand emphasis |
| Accent deep | --brand-gold-deep | #8B6F3F | #B8985A | Readable gold text |
| Accent rose | --brand-rose | #B76E79 | #D08B98 | CTA and soft highlights |

### Rules
- Use gold for brand emphasis instead of green.
- Use rose mainly for CTAs and subtle illustration details.
- Avoid visible borders when the section should blend into the cream page.

## 3. Typography

| Level | Size | Weight | Line Height | Tracking | Usage |
|-------|------|--------|-------------|----------|-------|
| Display | clamp(44px, 7vw, 72px) | 500 | 1.1 | 0.018em | Hero and major section headlines |
| H1 | clamp(34px, 5vw, 58px) | 500 | 1.2 | 0.018em | Section headlines |
| H2 | 28-42px | 500-600 | 1.2 | 0.02em | Feature headings |
| Body | 15-18px | 500 | 1.6 | 0 | Default copy |
| Label | 12-14px | 600 | 1.4 | 0.08em | Section labels |

### Font Stack
- Primary: Noto Sans JP, Hiragino Sans, Yu Gothic, YuGothic, Meiryo, sans-serif
- Latin: Poppins, Noto Sans, sans-serif

### Rules
- Keep Japanese copy readable over decorative font choices.
- Use lighter weights for editorial sections; avoid overly heavy gothic blocks.

## 4. Spacing & Layout

### Base Unit
All spacing derives from 4px.

| Token | Value | Usage |
|-------|-------|-------|
| --space-2 | 8px | Tight inline gaps |
| --space-4 | 16px | Mobile side padding |
| --space-6 | 24px | Card inner spacing |
| --space-8 | 32px | Section internal rhythm |
| --space-12 | 48px | Major group spacing |
| --space-16 | 64px | Section spacing |

### Grid
- Max landing width: 1280px.
- Main mobile content width: full width with 16px side padding.
- Breakpoints: 640px, 768px, 1024px, 1280px.

## 5. Components

### Consultation CTA
- **Structure**: anchor button connected to LINE.
- **States**: hover translate, active reset, visible focus.
- **Motion**: 200ms transform/opacity only.

### Visual Pain Section
- **Structure**: speech bubble, illustration, checklist, short solution line.
- **Spacing**: 32-40px outer rhythm, 12-16px checklist rhythm.
- **Surface**: tonal cream background; speech bubble may have soft shadow, no hard border.

## 6. Motion & Interaction

| Type | Duration | Easing | Usage |
|------|----------|--------|-------|
| Micro | 120-180ms | ease-out | Button press |
| Standard | 200-300ms | ease-in-out | Hover and focus |
| Emphasis | 600-1200ms | cubic-bezier(0.16, 1, 0.3, 1) | Image/card reveals |

### Rules
- Animate transform and opacity only.
- Respect reduced motion for decorative effects.

## 7. Depth & Surface

### Strategy
Tonal shift with selective soft shadows.

| Level | Value | Usage |
|-------|-------|-------|
| Speech soft | 0 14px 30px rgba(61, 46, 31, 0.045) | Small floating speech card |
| CTA soft | 0 14px 30px rgba(61, 46, 31, 0.14) | Pink/gold CTA buttons |

### Rules
- Do not make section containers look like generic bordered cards.
- Shadows should be warm brown and low opacity.
