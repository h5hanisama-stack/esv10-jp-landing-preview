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
| Accent rose light | --brand-rose-light | #E3A1AA | #F2BFC5 | CTA highlight ramp |
| Accent rose deep | --brand-rose-deep | #98535F | #B76E79 | CTA depth ramp |
| Accent champagne light | --brand-champagne-light | #FFE9B9 | #FFE9B9 | CTA rim and accessible focus ring |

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
- Primary: Noto Sans JP, Noto Sans KR (mixed-script fallback), Hiragino Sans, Yu Gothic, YuGothic, Meiryo, sans-serif
- Before/after media token: --before-after-media-ratio: 1280 / 821
- Before/after label tokens: --before-after-label-inset: 2.25cqw, --before-after-label-size: 3.45cqw, --before-after-label-color: rgba(255, 255, 255, 0.94)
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

### Final Experience CTA
- **Structure**: the final conversion section uses the supplied 16 / 9 ESV10 promotional video, a two-line Japanese headline, supporting copy, and one large anchor button connected to LINE. The video is a real native video element with autoplay, muted, loop, an explicit poster, intrinsic 16 / 9 sizing, metadata-only preload, and WebM/MP4 sources for broad desktop and mobile playback support. It has no controls and ignores pointer input so it remains a non-interactive, continuously playing visual.
- **Sizing**: cap the content at `--final-experience-max-width: 760px`. The primary consultation button uses the full available width up to 620px and `--final-experience-button-height: 88px` so it is the final visual hook instead of a secondary control.
- **Surface**: use the cream page surface, a softly elevated video frame with an inset highlight, and a dimensional rose ramp from `--brand-rose-light` through `--brand-rose` to `--brand-rose-deep`. The thin champagne edge and soft rose/brown shadow carry the emphasis without introducing a separate card.
- **States**: a real anchor opens the existing LINE consultation route. Hover raises it 2px; keyboard focus has a high-contrast champagne focus ring; active returns it to rest.
- **Motion**: a fine champagne-and-rose conic highlight continuously orbits the pill edge every 3.8s using transform only. The motion is intentionally limited to the actionable control, so it works as a persistent consultation affordance rather than decorative page motion. Under `prefers-reduced-motion`, the orbit stops and leaves a static, low-opacity rim highlight.

### Visual Pain Section
- **Structure**: speech bubble, illustration, checklist, short solution line.
- **Spacing**: 32-40px outer rhythm, 12-16px checklist rhythm.
- **Surface**: tonal cream background; speech bubble may have soft shadow, no hard border.

### Before/After Carousel
- **Structure**: horizontal scroll-snap cards with a shared 1280 / 821 media frame matching the existing horizontal split-image cases.
- **Media rule**: the three vertical stacked sources are rendered as left/right panels using their top/bottom halves inside the shared frame; the two existing horizontal split images use their native single-image layout.
- **Label treatment**: English DOM labels Before and After are plain white Arial/Helvetica text, positioned at the top-left of each panel with no pill surface, shadow, or border so they match the embedded labels.
- **Orientation rule**: the three vertical sources map the source top half to Before and bottom half to After; the existing horizontal split images retain their embedded labels.
- **Interaction**: the active card controls the track height so shorter horizontal cases do not leave an empty cream region or misplace the arrows.
- **Carousel tokens**: track gap/padding, slide surface/radius/border/shadow, caption spacing, control size/offset/surface, dot size/gap, and caption typography are all declared as --before-after-* tokens in the page root.

### Visible Extraction Video Pair
- **Structure**: a shared summary card introduces two equal 9 / 16 muted autoplay video cards, ordered left-to-right as treatment then post-treatment confirmation. The video grid sits directly before the technical document archive.
- **Media rule**: preserve native vertical framing. The confirmation video may use a 1.28 visual zoom to make the proof frame legible; retain a dark lower gradient beneath labels.
- **Sizing**: content remains inside the existing 42px section inset. At the 640px landing width, each card is about 271 × 482px; at a 375px mobile viewport, each is about 125 × 221px.
- **Label treatment**: use English step labels with the existing Latin/body stack. Mobile labels stay at or above 9px, and the After badge has a semi-opaque brown surface for contrast.
- **Copy treatment**: use “毛穴汚れが、目に見える形で残る。” rather than asserting a specific device component shown in the footage.

### Technical Document Archive
- **Structure**: one approved document-library visual placed directly after the visible extraction videos and directly before the Before/After carousel. The visual itself carries the centered title “ESV10の信頼を証明する、13の公式資料” and subtitle “特許・認証・試験報告書を公開”.
- **Content rule**: show the 13 supplied first-page official documents together in the single library visual. Do not add a second on-page title, category dividers, document captions, PDF links, or click actions around it.
- **Sizing**: the responsive visual is capped at a 640px content width inside the 724px shell, using a 16px mobile side inset so document thumbnails remain prominent and legible.
- **Surface**: use the landing page’s base warm cream (brand-cream, #F5EDD8) throughout the visual, with only a barely visible low-contrast paper grain and restrained champagne-gold typography. Remove the separate white-silk canvas, botanical decoration, and visible full-canvas border so the asset blends into the LP; the page adds only the shared warm shadow token.
- **Accessibility**: retain a visually hidden Japanese H2 and a concise Japanese alt label. The image includes explicit 941 × 1672 intrinsic dimensions and lazy decoding.

### Asia Network Proof
- **Structure**: one selected, light editorial Asia-network visual replaces the former numeric stats banner. It sits immediately after the results section and before the divider and business-model section.
- **Content rule**: the visual carries “ESV10の広がり”, Japan 200+ and Korea 500+ salon results, expansion in China, Singapore, and Indonesia, plus the ESNAH message that it is one of only five authorized Japanese sales agencies and the first company to establish a partnership with the Korean headquarters. Do not add English labels, duplicate the copy outside the visual, or turn the illustrated consultation bar into a second clickable control.
- **Sizing**: use the same responsive 724px shell as the document library, with 42px side insets on the landing shell and 16px side insets on mobile. Preserve the supplied 941 × 1672 ratio and reserve the intrinsic dimensions to prevent layout shift.
- **Surface**: the asset’s #F5EDD8 cream edge is intended to blend into the landing background. Do not add a card frame, visible border, or outer shadow.
- **Motion**: a transparent, non-interactive SVG overlay follows the existing Asia routes. Five rose points use a champagne core, halo, and glint that pulse through transform and opacity on a 2.25s cadence. The routes use a rose-to-champagne-gold base plus a wider rose-and-gold sheen layer that brightens and fades in a sequential 2.6s rhythm, so the line itself reads as polished light during fast scroll. Do not add travelling circles, dots, or comets to the routes; do not use white moving dots, neon hues, or motion that covers copy or makes the map harder to read.
- **Reduced motion**: disable the point and route-sheen animations under `prefers-reduced-motion`; retain a brighter but static rose-and-gold route treatment and the supplied image’s original points and lines.
- **Accessibility**: retain a visually hidden Japanese H2 and concise Japanese alt label; load lazily and decode asynchronously.

## 6. Motion & Interaction

| Type | Duration | Easing | Usage |
|------|----------|--------|-------|
| Micro | 120-180ms | ease-out | Button press |
| Standard | 200-300ms | ease-in-out | Hover and focus |
| Emphasis | 600-1200ms | cubic-bezier(0.16, 1, 0.3, 1) | Image/card reveals |

### Rules
- Animate transform and opacity only.
- Respect reduced motion for decorative effects.
- The Asia-network overlay is decorative evidence of regional connection, has `pointer-events: none`, and must never become a fake clickable control.
- The Asia-network point pulse and route sheen may be brighter than other decorative motion because their job is quick-scroll wayfinding, but they must remain within the rose/champagne-gold palette and never flash as white or neon.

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
