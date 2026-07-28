---
name: FunctionalCoachNM Design System
colors:
  surface: '#f9f9fa'
  surface-dim: '#dadadb'
  surface-bright: '#f9f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeef'
  surface-container-high: '#e8e8e9'
  surface-container-highest: '#e2e2e3'
  on-surface: '#1a1c1d'
  on-surface-variant: '#585f66'
  inverse-surface: '#2f3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#8e7164'
  outline-variant: '#e7e3de'
  surface-tint: '#a33e00'
  primary: '#a33e00'
  on-primary: '#ffffff'
  primary-container: '#fe6605'
  on-primary-container: '#551d00'
  inverse-primary: '#ffb596'
  secondary: '#585f64'
  on-secondary: '#ffffff'
  secondary-container: '#dce3e9'
  on-secondary-container: '#5e656a'
  tertiary: '#0061a2'
  on-tertiary: '#ffffff'
  tertiary-container: '#009bfe'
  on-tertiary-container: '#003155'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdbcd'
  primary-fixed-dim: '#ffb596'
  on-primary-fixed: '#360f00'
  on-primary-fixed-variant: '#7c2e00'
  secondary-fixed: '#dce3e9'
  secondary-fixed-dim: '#c0c7cd'
  on-secondary-fixed: '#161d20'
  on-secondary-fixed-variant: '#41484c'
  tertiary-fixed: '#d1e4ff'
  tertiary-fixed-dim: '#9dcaff'
  on-tertiary-fixed: '#001d36'
  on-tertiary-fixed-variant: '#00497c'
  background: '#f9f9fa'
  on-background: '#1a1c1d'
  surface-variant: '#e2e2e3'
typography:
  display-lg:
    fontFamily: Fraunces
    fontSize: 52px
    fontWeight: '600'
    lineHeight: '1.12'
    letterSpacing: -0.01em
  display-lg-mobile:
    fontFamily: Fraunces
    fontSize: 38px
    fontWeight: '600'
    lineHeight: '1.15'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Fraunces
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.25'
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '400'
    lineHeight: '1.5'
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.5'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1200px
  gutter: 20px
---

## Brand & Style
The design system for this product is built on a **Modern Corporate** foundation with a high-energy **Functional Fitness** edge. It balances technical precision with human inclusivity, ensuring the environment feels professional yet welcoming to all fitness levels. 

The aesthetic is characterized by cleanliness, ample whitespace, and strategic bursts of energy. It avoids the aggressive "grit" of traditional gyms in favor of a "boutique studio" feel—organized, safe, and premium. The user interface prioritizes clarity and rapid action, specifically optimized for high-conversion touchpoints like WhatsApp integration.

## Colors
The palette is engineered for high legibility and "call-to-action" dominance. 

- **Primary Orange (#FE6605):** Used exclusively for interactive elements, progress indicators, and primary CTAs. It represents metabolic energy and movement.
- **Surface Neutrals:** The UI utilizes **White (#FFFFFF)** for primary content cards and **Light Gray (#F7F7F8)** for section backgrounds to create a subtle rhythm during scrolling.
- **Deep Slate (#192024):** Reserved strictly for the footer and high-contrast text to anchor the layout and provide a professional, grounded finish.
- **Typography:** All body text and headers utilize **#191C1F** to ensure WCAG AA accessibility standards are met against light backgrounds.

## Typography
The system pairs **Fraunces** (display serif) with **Hanken Grotesk** (UI/body sans) to move the brand from "corporate template" to "boutique premium." Fraunces is used exclusively for the largest display headlines, section titles (H1/H2) and the pull-quote — its warm, soft-contrast curves read as editorial and human, which is where a fitness-template brand most needs differentiation. Hanken Grotesk stays for everything functional — body copy, navigation, labels, buttons, card titles — keeping the interface crisp and legible. This split creates real hierarchy contrast between "statement" and "interface" text instead of one typeface doing both jobs.

Display/headline weights were pulled back from ExtraBold (800) to SemiBold (600): Fraunces at very heavy weights loses the elegance of its letterforms, while 600 still reads confident and strong. Body copy maintains a consistent **1.5–1.6 line-height** for readability on mobile. Mobile-specific overrides are applied to the largest display sizes to prevent awkward line breaks on narrow viewports.

## Layout & Spacing
The design follows a **Fluid Grid** model with a mobile-first philosophy.

- **Mobile:** Single column layout with 20px horizontal margins. Spacing between sections is kept at `lg` (48px) to allow content to breathe.
- **Desktop:** 12-column grid with a 1200px max-width container. 
- **Spacing Rhythm:** All spacing is derived from an 8px base unit. 
- **Touch Targets:** Interactive elements (buttons, inputs) must maintain a minimum height of 48px to accommodate comfortable mobile interaction.

## Elevation & Depth
This system uses **Ambient Shadows** to create a subtle sense of physical layering without cluttering the clean aesthetic.

- **Level 1 (Cards/Inputs):** A single-layer soft shadow: `0px 4px 12px rgba(25, 32, 36, 0.08)`.
- **Hover States:** Interactive elements increase shadow spread and slightly decrease opacity to simulate the element "lifting" toward the user.
- **Glow Effect:** Primary buttons utilize a specialized `0px 0px 15px rgba(254, 102, 5, 0.3)` outer glow during hover states to emphasize the "energy" of the brand.

## Shapes
The shape language is defined as **Rounded**, utilizing a base radius of 8px to 12px. 

- **Components (Buttons, Inputs):** 8px radius for a precise, professional look.
- **Containers (Cards, Section Overlays):** 12px radius to soften the visual impact and appear more inclusive.
- **Iconography:** Icons should feature rounded caps and corners to match the UI's geometry.

## Components

### Buttons
- **Primary:** Background #FE6605, text #FFFFFF, 8px border-radius. On hover, apply a sutil orange glow and 2px lift.
- **WhatsApp CTA:** Floating action button (FAB) or high-visibility fixed bar with the WhatsApp brand color or primary orange, featuring a "Start Chat" label for immediate conversion.

### Cards
- **Structure:** White background (#FFFFFF) with a 12px border-radius and Level 1 shadow. 
- **Usage:** Used for service descriptions (Functional Training, HIIT, Yoga) and testimonials.

### Input Fields
- **Styling:** Light gray stroke (#D1D5DB) or #F7F7F8 background, 8px border-radius. 
- **Active State:** Border transitions to #FE6605 with a subtle 2px glow.

### Chips & Tags
- Used for "Schedule" or "Intensity Level" indicators. Small 4px radius, light gray background, and bold #191C1F labels.

### Lists
- Bullet points should be replaced by custom Primary Orange (#FE6605) checkmarks or geometric icons to reinforce the coaching brand.