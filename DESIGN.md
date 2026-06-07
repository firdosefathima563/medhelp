---
name: MedFind Design System
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#43474d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#74777e'
  outline-variant: '#c4c6ce'
  surface-tint: '#49607e'
  primary: '#000f22'
  on-primary: '#ffffff'
  primary-container: '#0b2540'
  on-primary-container: '#768dad'
  inverse-primary: '#b1c8eb'
  secondary: '#4648d4'
  on-secondary: '#ffffff'
  secondary-container: '#6063ee'
  on-secondary-container: '#fffbff'
  tertiary: '#1a0b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#391e00'
  on-tertiary-container: '#ae8359'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d3e4ff'
  primary-fixed-dim: '#b1c8eb'
  on-primary-fixed: '#011c37'
  on-primary-fixed-variant: '#314865'
  secondary-fixed: '#e1e0ff'
  secondary-fixed-dim: '#c0c1ff'
  on-secondary-fixed: '#07006c'
  on-secondary-fixed-variant: '#2f2ebe'
  tertiary-fixed: '#ffdcbe'
  tertiary-fixed-dim: '#eebd8f'
  on-tertiary-fixed: '#2c1600'
  on-tertiary-fixed-variant: '#61401c'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display-lg:
    fontFamily: Instrument Serif
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Instrument Serif
    fontSize: 36px
    fontWeight: '400'
    lineHeight: 42px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Instrument Serif
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
  headline-md:
    fontFamily: Instrument Serif
    fontSize: 24px
    fontWeight: '400'
    lineHeight: 32px
  title-lg:
    fontFamily: DM Sans
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: DM Sans
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.04em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 0.25rem
  sm: 0.5rem
  md: 1rem
  lg: 1.5rem
  xl: 2rem
  2xl: 3rem
  gutter: 1rem
  margin-mobile: 1rem
  margin-desktop: 2rem
---

## Brand & Style

This design system embodies a "Clinical Precision" aesthetic—merging the high-utility density of developer tools like Linear with the editorial refinement of Apple Health. The brand personality is authoritative yet empathetic, designed to instill immediate trust in healthcare professionals and patients alike. 

The style is **Minimalist and Modern**, characterized by:
- **Functional Clarity:** Removing all non-essential decorative elements to reduce cognitive load during critical medical workflows.
- **Subtle Luxury:** Utilizing generous whitespace and high-quality typography to create a "premium" feel that differentiates the platform from legacy medical software.
- **Micro-interactions:** Smooth, intentional motion transitions that provide haptic-like visual feedback, ensuring the UI feels responsive and "alive."
- **WCAG AA Compliance:** Every visual decision prioritizes legibility and accessibility, ensuring the interface is inclusive for users with varying visual abilities.

## Colors

The color palette is rooted in a deep, authoritative **Navy (#0B2540)**, used for primary actions and structural identity. This is balanced by a warm, off-white **Background (#FAFAF8)** that reduces eye strain compared to pure white.

- **Primary & Accent:** Use Navy for high-emphasis buttons and navigation. Use the Indigo Accent (#6366F1) sparingly for interactive highlights, active states, and feature discovery.
- **System States:** Emerald, Amber, and Red are reserved strictly for semantic feedback (Success, Warning, Danger). These should always be paired with high-contrast text to meet WCAG AA standards.
- **Tonal Neutrals:** Grays are slightly warmed to match the background, used primarily for secondary text, borders, and disabled states.

## Typography

The typographic hierarchy utilizes a "Dual-Tone" approach. **Instrument Serif** (Headlines) provides a sophisticated, editorial character for page titles and section headers, suggesting clinical expertise. **DM Sans** (Body/UI) handles all functional data, ensuring maximum readability at small sizes.

- **Scale:** Maintain a clear distinction between display text and functional text. 
- **Body Text:** Use `body-md` as the standard for all paragraph content and data entry.
- **Labels:** Use `label-sm` in all-caps for metadata, categories, and small utility labels to create a structured, "systematic" look.
- **Contrast:** Ensure all text passes a 4.5:1 ratio against its background.

## Layout & Spacing

This design system uses a **Fluid Grid** model with a base-4 spacing rhythm. The layout is designed to feel spacious and uncrowded, facilitating focus in high-stress medical environments.

- **Mobile (Base):** 4-column grid, 16px margins, 16px gutters.
- **Tablet:** 8-column grid, 24px margins, 20px gutters.
- **Desktop:** 12-column grid, max-width of 1440px, 32px margins, 24px gutters.
- **Rhythm:** Vertical rhythm should follow the `xl` (2rem) spacing for section separation and `md` (1rem) for component internal spacing.

## Elevation & Depth

To maintain a minimalist and clean aesthetic, depth is communicated through **Tonal Layering** and **Ghost Borders** rather than heavy shadows.

- **Level 0 (Surface):** The `#FAFAF8` background.
- **Level 1 (Card/Container):** Pure white `#FFFFFF` surfaces with a subtle 1px border in a low-opacity neutral (`rgba(0,0,0,0.05)`).
- **Level 2 (Popovers/Modals):** Pure white surfaces with a soft, highly diffused ambient shadow: `0 10px 30px rgba(11, 37, 64, 0.08)`.
- **Level 3 (Urgent/Active):** Slightly more pronounced shadow to indicate focus, with a tint of the Primary Navy color to anchor the element.

## Shapes

The shape language is **Rounded**, favoring a friendly and approachable feel that softens the "coldness" of medical data.

- **Buttons & Inputs:** Use the standard `0.5rem` (8px) radius.
- **Large Cards/Modals:** Use `rounded-xl` (1.5rem / 24px) to create a soft, protective container feel.
- **Selection States:** Small indicators or chips should use the `rounded-lg` (1rem / 16px) setting.
- **Consistency:** Avoid mixing sharp corners with rounded elements; maintain a consistent "radius family" across all nested components.

## Components

### Buttons
- **Primary:** Solid Navy (#0B2540) with White text. Medium padding: `12px 24px`.
- **Secondary:** Ghost style. Transparent background with a thin Navy border or a light Indigo tint for hover states.
- **Danger:** Solid Red (#DC2626). Reserved for destructive actions only.

### Input Fields
- **Default State:** White background, 1px light gray border. Label positioned above the field in `label-md`.
- **Focus State:** 2px Indigo (#6366F1) ring with a soft 4px outer blur.

### Cards
- White background, 1px neutral border. Use `xl` spacing for internal padding. Headers within cards should use `title-lg`.

### Chips & Badges
- Used for patient status or department tags. Use low-saturation backgrounds (10% opacity of the semantic color) with high-saturation text of the same hue.

### Data Lists
- Horizontal rules should be extremely light (`#F1F5F9`). Use `body-md` for primary list items and `label-sm` for secondary metadata.

### Motion
- All transitions (hover, active, modal entry) must use a **Custom Cubic-Bezier (0.4, 0, 0.2, 1)** for a "snappy" but organic feel, keeping durations between 150ms and 250ms.