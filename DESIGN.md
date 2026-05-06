---
name: The Nest Performance System
colors:
  surface: '#fcf9f8'
  surface-dim: '#dcd9d9'
  surface-bright: '#fcf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3f2'
  surface-container: '#f0eded'
  surface-container-high: '#eae7e7'
  surface-container-highest: '#e5e2e1'
  on-surface: '#1c1b1b'
  on-surface-variant: '#5e3f3a'
  inverse-surface: '#313030'
  inverse-on-surface: '#f3f0ef'
  outline: '#926e69'
  outline-variant: '#e8bdb6'
  surface-tint: '#c00000'
  primary: '#9e0000'
  on-primary: '#ffffff'
  primary-container: '#cc0000'
  on-primary-container: '#ffdad4'
  inverse-primary: '#ffb4a8'
  secondary: '#5e5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2e2e2'
  on-secondary-container: '#646464'
  tertiary: '#4b4d4d'
  on-tertiary: '#ffffff'
  tertiary-container: '#636565'
  on-tertiary-container: '#e2e3e3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#930000'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c6'
  on-secondary-fixed: '#1b1b1b'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#fcf9f8'
  on-background: '#1c1b1b'
  surface-variant: '#e5e2e1'
typography:
  display-xl:
    fontFamily: Lexend
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Lexend
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Lexend
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Lexend
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Lexend
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-bold:
    fontFamily: Lexend
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  stats-number:
    fontFamily: Lexend
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.0'
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 48px
  xl: 64px
  gutter: 20px
  container-max: 1280px
---

## Brand & Style

This design system establishes a high-performance visual language that bridges the gap between elite collegiate athletics and clinical medical precision. The brand personality is aggressive, disciplined, and authoritative, designed to instill confidence in professional athletes while maintaining the structured clarity required for medical diagnostics.

The style is **Modern Athletic**, characterized by high-contrast layouts, heavy typography, and a "performance-first" mentality. It borrows heavily from university sports branding—using thick borders, bold accents, and a rigid grid—but refines these elements with the cleanliness of modern medical interfaces to ensure the data remains the hero. It evokes a sense of urgency, motion, and peak physical condition.

## Colors

The palette is rooted in a tri-color dominance: **Power Red**, **Solid Black**, and **Clean White**. 

- **Power Red (#CC0000):** Used for primary actions, critical alerts, and brand signifiers. It represents energy and the "live" nature of sports medicine.
- **Solid Black (#000000):** Used for deep backgrounds, heavy headers, and primary text in light mode to provide maximum contrast.
- **Clean White (#FFFFFF):** Used for canvas areas and card surfaces to maintain medical hygiene and readability.

In **Dark Mode**, the system flips to a "Stadium at Night" aesthetic. Surfaces use a layered grayscale (#0A0A0A to #1A1A1A) to maintain depth, while the Power Red is slightly brightened (#FF0000) to maintain its punch against the dark background.

## Typography

Lexend is utilized across the entire system for its exceptional readability and "active" feel. For the sports-medicine context, we leverage its varied weights to create a clear information hierarchy.

- **Headlines:** Set in ExtraBold or Bold with tight letter-spacing and frequent use of Uppercase to mimic varsity jersey aesthetics.
- **Body:** Set with generous line-height to ensure medical reports and athlete data are easily digestible.
- **Stats:** A specialized "Stats Number" style is used for performance metrics (heart rate, recovery scores, etc.), emphasizing the data-heavy nature of the product.

## Layout & Spacing

The system uses a **Fixed-Width Modular Grid** for desktop (12 columns) and a fluid layout for tablet and mobile. The layout philosophy is "Dense but Organized."

Spacing follows a strict 4pt baseline grid. Margins are intentionally wide (48px+) on main containers to provide the "white space" needed for a premium medical feel, while internal component spacing is tighter to maintain an energetic, high-performance atmosphere. Sections should be separated by heavy horizontal dividers (2px+) to reinforce the structural, athletic look.

## Elevation & Depth

To maintain the bold, athletic aesthetic, the design system avoids soft, ethereal shadows. Instead, it uses **Bold Borders and Tonal Layering**.

- **Level 0 (Background):** Solid White or Solid Black.
- **Level 1 (Cards):** Defined by 1px or 2px solid borders (#E5E5E5 in light mode, #333333 in dark mode).
- **Level 2 (Active/Floating):** Instead of a shadow, an active state is indicated by a "Hard Shadow" offset—a solid block of color (Primary Red) shifted 4px down and right behind the element.
- **Interactive Depth:** When a user hovers over a card, the border weight increases or changes color to Primary Red, creating a "focus" effect common in professional scouting tools.

## Shapes

The design system utilizes **Sharp (0px)** corners for all primary containers, buttons, and input fields. This choice reflects the "no-nonsense," clinical, and aggressive nature of elite sports performance. 

Occasional "pill" shapes are reserved exclusively for status chips (e.g., "Active," "Recovering") to differentiate them from actionable buttons. Any decorative elements, such as photography frames or section headers, should maintain 90-degree angles to reinforce the grid-based, architectural feel of the brand.

## Components

- **Buttons:** Rectangular, sharp-edged, and high-contrast. Primary buttons are Solid Red with White text. Secondary buttons are Solid Black with White text. 
- **Data Chips:** Small, uppercase labels with a 2px left-border of the Primary Red to denote category without overwhelming the content.
- **Input Fields:** Solid white backgrounds with a thick 2px black bottom border. On focus, the border transitions to Red.
- **Cards:** White containers with a 1px neutral border. Headers within cards should have a solid black background with white uppercase Lexend text.
- **Performance Toggles:** High-contrast switches that use Red for the "On" state.
- **Medical Charts:** Line graphs should use the Primary Red for the data line, set against a dark grey grid to ensure the performance metrics "pop" against the UI.
- **Progress Bars:** Thick, blocky bars. Instead of smooth gradients, use segmented blocks to indicate progress, mimicking digital scoreboards.