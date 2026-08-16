---
name: Deep Indigo Marketplace
colors:
  surface: '#fbf8ff'
  surface-dim: '#dbd9e0'
  surface-bright: '#fbf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f2f9'
  surface-container: '#efedf4'
  surface-container-high: '#eae7ee'
  surface-container-highest: '#e4e1e8'
  on-surface: '#1b1b20'
  on-surface-variant: '#454652'
  inverse-surface: '#303035'
  inverse-on-surface: '#f2eff6'
  outline: '#767683'
  outline-variant: '#c6c5d4'
  surface-tint: '#4c56af'
  primary: '#000666'
  on-primary: '#ffffff'
  primary-container: '#1a237e'
  on-primary-container: '#8690ee'
  inverse-primary: '#bdc2ff'
  secondary: '#0858c7'
  on-secondary: '#ffffff'
  secondary-container: '#558dfe'
  on-secondary-container: '#002761'
  tertiary: '#000864'
  on-tertiary: '#ffffff'
  tertiary-container: '#19237e'
  on-tertiary-container: '#8690ed'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e0e0ff'
  primary-fixed-dim: '#bdc2ff'
  on-primary-fixed: '#000767'
  on-primary-fixed-variant: '#343d96'
  secondary-fixed: '#d9e2ff'
  secondary-fixed-dim: '#b0c6ff'
  on-secondary-fixed: '#001944'
  on-secondary-fixed-variant: '#00429a'
  tertiary-fixed: '#dfe0ff'
  tertiary-fixed-dim: '#bdc2ff'
  on-tertiary-fixed: '#000865'
  on-tertiary-fixed-variant: '#333d95'
  background: '#fbf8ff'
  on-background: '#1b1b20'
  surface-variant: '#e4e1e8'
  status-success: '#2e7d32'
  status-error: '#d32f2f'
  status-warning: '#ff8f00'
  skeleton-base: '#e4e1ea'
  skeleton-highlight: '#f5f2fb'
  surface-border: '#c6c5d4'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  price-display:
    fontFamily: Inter
    fontSize: 22px
    fontWeight: '700'
    lineHeight: 28px
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '700'
    lineHeight: 32px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  container-max: 1280px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The design system establishes a premium, production-ready marketplace aesthetic for digital assets and software. It leverages a **Corporate / Modern** style with high-density information layouts, ensuring the interface feels like a reliable tool for professional users. 

The personality is authoritative yet accessible, using a "Technical Precision" narrative. This is achieved through a strict adherence to a 4px grid, generous whitespace to prevent cognitive overload during complex transactions, and a clear visual hierarchy that prioritizes status visibility and actionability. The goal is to evoke a sense of security and systematic order, ensuring users feel their digital licenses and purchases are managed with enterprise-grade stability.

## Colors

The palette is anchored by **Deep Indigo (#1a237e)**, which serves as the primary brand anchor for navigation and high-level structure. 

- **Primary:** Deep Indigo is used for key structural elements to reinforce stability.
- **Secondary:** A bright Electric Blue is utilized for primary calls to action (CTA) and interactive focal points.
- **Semantic Palette:** The system uses a strict semantic logic for status communication:
    - **Active (Success):** A deep Emerald Green for positive license states.
    - **Expired (Error):** A high-visibility Red for critical alerts.
    - **Pending (Warning):** A warm Amber for transitional states.
- **Interactive States:** Hover states should darken the primary/secondary colors by 10%, while active (pressed) states should include a 20% overlay of the brand color.
- **Skeleton Loaders:** Use a subtle pulse animation between `skeleton-base` and `skeleton-highlight` to maintain perceived performance during data fetching.

## Typography

The design system exclusively uses **Inter** to ensure maximum legibility and a systematic, clean-room aesthetic. 

- **Weight & Contrast:** High weight contrast is used between labels (Semi-Bold/Bold) and body copy (Regular) to aid in rapid scanning of technical data.
- **Price Display:** Monetary values use a specialized `price-display` token, ensuring prices are visually distinct and easy to locate.
- **Responsive Scaling:** On mobile, `display-lg` automatically maps to `display-lg-mobile` (24px) to prevent title wrapping on small viewports while maintaining high visual impact.

## Layout & Spacing

This design system follows a **Fluid Grid** model built on a 4px baseline. 

- **Layout Philosophy:** The content stretches to fill the container width while respecting a maximum width of 1280px on desktop to maintain readability.
- **Breakpoints:**
    - **Mobile:** Single column, 16px margins, 16px gutters between vertical elements.
    - **Tablet:** 6-column grid, 24px margins.
    - **Desktop:** 12-column grid, 64px margins.
- **Rhythm:** Internal component padding is strictly `md` (16px), while vertical section separation uses `lg` (24px) or `xl` (32px) to create clear groupings.

## Elevation & Depth

Hierarchy is established through **Low-contrast outlines** and **Tonal layers** rather than heavy shadows, maintaining the clean, modern look.

- **Surface Tiering:** The background uses `neutral-color-hex`. Cards and interactive containers sit one tier higher using a 1px solid border (`surface-border`) to define boundaries.
- **Soft Shadows:** Only use shadows to denote interactivity. On hover, apply a very soft, diffused shadow: `0px 4px 20px rgba(26, 35, 126, 0.08)`.
- **Interactive Depth:** When a component is pressed, it should "sink" visually by removing the shadow and slightly darkening the background surface, creating a tactile response.

## Shapes

The design system utilizes **Rounded** geometry to balance the professional Indigo color palette with a modern, approachable feel.

- **Standard Elements:** Most cards, containers, and primary UI blocks use `rounded-lg` (16px) for a soft, premium appearance.
- **Interactive Controls:** Buttons, input fields, and checkboxes use a tighter `rounded` (8px) corner to suggest precision and functional intent.
- **Badges:** Semantic status labels and "Premium" tags utilize "Pill-shaped" (Full) rounding to visually separate them from structural layout components.

## Components

### Buttons & Inputs
- **Primary Action:** Solid `secondary_color_hex` with white text. Must have 8px corners.
- **Secondary/Ghost:** `primary_color_hex` border (1px) with transparent background.
- **Input Fields:** 1px `surface-border` with 8px corners. On focus, the border transitions to the primary color with a 2px outer glow.

### Software & Marketplace Cards
- **Structure:** 16px internal padding. 1px border. 16px corner radius.
- **Status Indicator:** Positioned in the top-right, using semantic background colors and white text in a pill-shaped badge.
- **Interactive State:** On hover, the border color shifts to the brand primary and a soft shadow is applied.

### Skeleton Loaders
- **Visuals:** Rectangular blocks with 4px or 8px corners depending on the element they represent.
- **Motion:** A linear gradient "shimmer" effect moving from left to right every 1.5 seconds.

### Lists & Data Rows
- Use 1px bottom borders for separation. 
- Ensure `label-md` is used for metadata titles (e.g., "License Key:") and `body-md` for the actual data.