---
name: Igor Mazeti Portfolio
description: A precise, editorial portfolio connecting data work and software projects.
colors:
  primary-dark: "#3b82f6"
  primary-light: "#175cd3"
  background-dark: "#080b12"
  surface-dark: "#111d35"
  foreground-dark: "#f8fafc"
  muted-dark: "#a8b4c7"
  border-dark: "#273448"
  background-light: "#f7f9fc"
  surface-light: "#dcebff"
  foreground-light: "#0a1425"
  muted-light: "#536477"
  border-light: "#c5d4e6"
  project-visual: "#101b31"
  project-visual-gym: "#162949"
  project-visual-text: "#e7f0ff"
typography:
  display:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(70px, 10.2vw, 146px)"
    fontWeight: 700
    lineHeight: 0.98
    letterSpacing: "-0.083em"
  headline:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(42px, 5.4vw, 72px)"
    fontWeight: 700
    lineHeight: 1.04
    letterSpacing: "-0.067em"
  title:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(29px, 3vw, 39px)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.055em"
  body:
    fontFamily: "Inter, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "JetBrains Mono, monospace"
    fontSize: "11px"
    fontWeight: 600
    letterSpacing: "0.1em"
rounded:
  control: "0px"
  circle: "50%"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "32px"
components:
  button-primary:
    backgroundColor: "{colors.primary-dark}"
    textColor: "#071120"
    rounded: "{rounded.control}"
    padding: "0 19px"
    height: "52px"
  button-primary-light:
    backgroundColor: "{colors.primary-light}"
    textColor: "#ffffff"
    rounded: "{rounded.control}"
    padding: "0 19px"
    height: "52px"
  project-card:
    backgroundColor: "{colors.background-dark}"
    rounded: "{rounded.control}"
    padding: "29px"
  theme-toggle:
    rounded: "{rounded.circle}"
    size: "40px"
    height: "40px"
---

## Overview

**Creative North Star: "The Data Editorial"**

This portfolio treats project work as the main artifact. Large, sharply set Space Grotesk headlines introduce the author and each section; restrained Inter paragraphs explain the work; JetBrains Mono labels add a measured technical register. The overall character is precise and confident, with open spacing around important content and fine borders organizing the page.

The blue identity persists across light and dark themes. Project imagery and case studies carry the visual interest, while the interface provides clear routes through the work, resumes, and contact options. The guide merges the existing commitment to preserve the v1 identity and factual content with the implemented system. The portfolio's current rhythm and reduced-motion behavior remain the reference.

**Key Characteristics:**
- Project-led hierarchy with oversized editorial headings.
- Two complete theme palettes using one blue action color each.
- Flat, square-edged cards and sections separated by fine borders.
- A consistent three-font system for display, body, and metadata.
- Responsive layouts that collapse to one column on narrow screens.

## Colors

### Primary
- **Signal Blue** (`primary-dark`): the dark-theme action color for links, focus, and emphasis.
- **Clear Blue** (`primary-light`): the corresponding action color in the light theme.

### Neutral
- **Midnight Canvas / Deep Navy Surface**: dark-theme page and raised-surface colors.
- **Porcelain Canvas / Ice Blue Surface**: light-theme page and raised-surface colors.
- **Cool White / Ink Text**: primary text in dark and light themes.
- **Slate Mist / Harbor Slate**: supporting text in dark and light themes.
- **Blue Graphite / Mist Border**: dividers, card outlines, and control borders by theme.

### Project imagery
- **Panel Navy** and **Gym Navy** provide the dark image-stage backgrounds; **Frosted Blue** is used for text on those stages.

Use the light or dark token set consistently with the active theme. Accent color marks actions, active navigation, focus, and small emphasis; keep body copy on the theme's foreground or muted text colors.

**The Two-Theme Rule.** Resolve backgrounds, text, borders, and actions from the active theme together; do not mix light and dark token sets within one surface.

## Typography

**Display Font:** Space Grotesk (sans-serif fallback)  
**Body Font:** Inter (Arial, sans-serif fallback)  
**Label/Mono Font:** JetBrains Mono (monospace fallback)

**Character:** Space Grotesk gives names and project titles a compact, assertive voice. Inter keeps explanatory copy familiar and readable. JetBrains Mono is reserved for short metadata, numbering, technology tags, and uppercase eyebrows.

### Responsive reading refinements
Headings use balanced wrapping and paragraphs use pretty wrapping where supported. Prose measures stay at or below 70ch where useful. On narrow screens, case prose uses 16px with 1.75 line-height and case headings scale fluidly below 700px.
### Hierarchy
- **Display** (700, responsive 70–146px, line-height 0.98): the home-page name; scales down at tablet and mobile breakpoints.
- **Headline** (700, responsive 42–72px, line-height 1.04): section headings.
- **Title** (700, responsive 29–39px, line-height 1.1): project-card titles.
- **Body** (400, 16px, line-height 1.7): general explanatory copy. Case-study prose uses 17px with a 1.75 line-height and a 70ch maximum measure.
- **Label** (600, 11px, letter-spacing 0.1em, uppercase): eyebrows, section indexes, and metadata.

**The Three-Voice Rule.** Use display, body, and mono faces for their established roles; do not use monospace as general paragraph text.

## Layout

The shared content container is fluid with a maximum width of 1200px and side gutters that grow from 40px to 96px. Desktop project and about sections use asymmetric or two-column grids; the project list gives the lead project more width. At 900px, the hero copy stacks; at 700px, navigation and multi-column content collapse into mobile patterns; at 400px, selected controls and footer content stack further.

Major home sections use generous responsive vertical spacing (`clamp(88px, 10vw, 144px)`). Case-study sections use a more compact responsive range (`clamp(48px, 7vw, 100px)`). Maintain the current spacious editorial rhythm while allowing long pages to be scanned through labels, headings, lists, and divider lines.

## Elevation & Depth

The interface is predominantly flat. Thin theme-aware borders, tonal surface changes, and small hover translations distinguish interactive elements; there is no general drop-shadow system. Project artwork may use restrained graphic rings and glows within the Gym OS visual, not as a general card treatment. Preserve that localized motif rather than spreading shadows across the interface.

## Shapes

Most surfaces use square corners and a crisp 1px border. The theme toggle and project-specific Gym OS orbit are circular exceptions. Image content remains uncropped in case studies on mobile. Keep the surface language geometric and uncluttered; do not round all cards or controls by default.

## Components

### Buttons and text links
Primary buttons are square, blue, and sized for clear action. They use a 1px accent border, 52px desktop height, 19px horizontal padding, and a small upward movement on hover. The academic review adds a 44px minimum target. Text links use a bottom border that turns accent blue on hover; back links include a directional arrow and also meet the 44px minimum target.

### Project cards
Cards combine a project-specific visual stage with a bordered information area. The lead DataVision card receives more grid width. Hover and keyboard focus raise the card slightly, turn its border blue, and reveal a small image zoom where applicable. Technology tags use compact mono text and thin borders.

### Resume cards
Resume choices are large, bordered links with a primary outline for the Data and BI resume. Hover or focus changes the surface to the theme's raised color and lifts the card slightly. Keep the two resume choices easy to compare.

### Navigation
The desktop header is sticky with a thin lower border. Active section links and hover states use the theme's accent. On small screens, the navigation becomes a full-screen menu with large stacked links, section labels, and a close control. The theme toggle remains circular and compact.

### Case-study sections
Case studies alternate descriptive copy with structured steps, full-width screenshots, and feature lists. Thin horizontal dividers and consistent section spacing provide rhythm without enclosing every block in a card. Keep screenshots fully visible at narrow widths.

## Do's and Don'ts

### Do:
- **Do** preserve the existing blue identity, light and dark themes, and factual portfolio content.
- **Do** use Space Grotesk for display, Inter for body copy, and JetBrains Mono for concise metadata.
- **Do** preserve the project-first hierarchy and responsive spacing already established in the code.
- **Do** keep interactive targets at least 44px and the visible keyboard focus outline at 3px.
- **Do** honor `prefers-reduced-motion` and preserve fully visible case-study imagery on mobile.

### Don't:
- **Don't** mix theme token sets or invent a new accent palette.
- **Don't** crop project screenshots on narrow screens.
- **Don't** add generalized shadows or rounded-card styling to a system built on flat surfaces and crisp borders.
- **Don't** use custom cursor behavior; retain native cursor feedback.
- **Don't** change factual content or imply the academic copy is the official portfolio.
