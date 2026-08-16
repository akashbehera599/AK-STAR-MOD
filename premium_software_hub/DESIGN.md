---
name: Premium Software Hub
colors:
  surface: '#fbf8ff'
  surface-dim: '#dbd9e1'
  surface-bright: '#fbf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f2fb'
  surface-container: '#efecf5'
  surface-container-high: '#eae7ef'
  surface-container-highest: '#e4e1ea'
  on-surface: '#1b1b21'
  on-surface-variant: '#454652'
  inverse-surface: '#303036'
  inverse-on-surface: '#f2eff8'
  outline: '#767683'
  outline-variant: '#c6c5d4'
  surface-tint: '#4c56af'
  primary: '#000666'
  on-primary: '#ffffff'
  primary-container: '#1a237e'
  on-primary-container: '#8690ee'
  inverse-primary: '#bdc2ff'
  secondary: '#0056c5'
  on-secondary: '#ffffff'
  secondary-container: '#0f6df3'
  on-secondary-container: '#fefcff'
  tertiary: '#380b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#5c1800'
  on-tertiary-container: '#e17c5a'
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
  on-secondary-fixed: '#001945'
  on-secondary-fixed-variant: '#00429b'
  tertiary-fixed: '#ffdbd0'
  tertiary-fixed-dim: '#ffb59d'
  on-tertiary-fixed: '#390c00'
  on-tertiary-fixed-variant: '#7b2e12'
  background: '#fbf8ff'
  on-background: '#1b1b21'
  surface-variant: '#e4e1ea'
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
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The design system establishes a premium, authoritative presence for a professional software marketplace. It targets a technical yet discerning audience of Android users who value security and seamless performance. The visual language balances **Corporate Modernism** with **High-Contrast** functional elements to instill immediate trust.

The interface utilizes a "Digital Vault" aesthetic: clean, structured layouts that suggest stability, punctuated by vibrant, glowing accents that denote activity and premium status. The primary emotional response should be one of confidence and reliability—users must feel that their digital assets are managed with high precision.

## Colors

The palette is anchored by **Midnight Blue**, providing a deep, professional foundation that differentiates the platform from consumer-grade app stores. 

- **Primary (Midnight Blue):** Used for headers, primary navigation, and core brand moments to anchor the UI.
- **Secondary (Electric Blue):** Reserved exclusively for high-priority actions, interactive states, and "Premium" signifiers.
- **Semantic Accents:** Emerald Green, Amber, and Crimson are utilized with high saturation to ensure license statuses (Active, Expiring, Expired) are unmistakable at a glance.
- **Surfaces:** In light mode, use soft slate grays (#F8FAFC) for backgrounds to reduce eye strain, while dark mode utilizes a deep charcoal base with slightly lighter slate overlays to create depth.

## Typography

The design system utilizes **Inter** exclusively to leverage its exceptional legibility and systematic feel. 

- **Hierarchy:** Use tight letter-spacing on larger headlines to create a premium "editorial" feel.
- **License Data:** For "License Duration" and "Status," use `label-md` with uppercase styling to create a distinct visual compartment that separates data from descriptive text.
- **Price:** Use `price-display` for all monetary values, ensuring they have the highest visual weight in software listings.
- **Mobile Adaptation:** On mobile devices, `display-lg` should scale down to 24px (`headline-md`) to ensure critical software titles do not wrap awkwardly.

## Layout & Spacing

This design system follows a **Fluid Grid** model with a strict 4px baseline. 

- **Mobile (Default):** A single-column layout with 16px side margins. Cards should span the full width of the safe area. 
- **Desktop:** A 12-column grid with a maximum content width of 1280px. Listings transition into a multi-column responsive masonry or grid layout (3-4 columns).
- **Rhythm:** Use `lg` (24px) spacing between distinct sections and `md` (16px) for internal card padding to maintain a breathable, premium density.

## Elevation & Depth

To maintain a modern professional look, the design system avoids heavy shadows in favor of **Tonal Layers** and **Subtle Outlines**.

- **Surface Tiers:** The main background is Level 0. Cards and interactive containers sit on Level 1, using a 1px border (#E2E8F0) and a very soft, diffused shadow (0px 4px 20px rgba(26, 35, 126, 0.05)).
- **Active States:** When a user interacts with a card, increase the shadow spread and add a subtle 1px border using the Secondary color (#2979FF).
- **Dark Mode Depth:** Use "Elevation Overlays"—as elements get closer to the user, their background color becomes slightly lighter (Slate-800 to Slate-700).

## Shapes

The shape language is defined by **Rounded** geometry (8px to 16px) to soften the professional tone and make the interface feel modern and accessible.

- **Primary Cards:** Use `rounded-lg` (16px) for the main software and license containers.
- **Buttons & Inputs:** Use `rounded-md` (8px) for a more precise, tool-like feel.
- **Status Badges:** Use "Pill-shaped" (Full Rounding) for 'PREMIUM' and 'ACTIVE' tags to differentiate them from functional UI components.

## Components

### Software Cards
The primary component for the marketplace. It must contain:
- **Header:** Icon (left), Title (right), and a "Pill" badge for 'Status'.
- **Body:** A 2-column data grid showing 'License Duration' and 'Version' with semi-bold labels.
- **Footer:** High-contrast price display and a Primary Action button.

### Status Badges
High-visibility markers with specific color logic:
- **Active:** Emerald background with white text.
- **Trial:** Midnight Blue outline with Midnight Blue text.
- **Warning:** Amber background with dark text for contrast.

### Buttons
- **Primary:** Solid Midnight Blue with white text for main navigation.
- **Action (CTA):** Solid Electric Blue with white text, used for "Buy Now" or "Download."
- **Secondary:** Ghost style (border only) for secondary actions like "View Details."

### Input Fields
Clean, outlined boxes with 8px corner radius. On focus, the border transitions to Electric Blue with a subtle outer glow to indicate readiness for input.

### Progress Indicators
Used for "License Duration" remaining. A horizontal bar with a background of Gray-200 and a fill color that changes from Success to Warning to Danger as the license nears expiration.