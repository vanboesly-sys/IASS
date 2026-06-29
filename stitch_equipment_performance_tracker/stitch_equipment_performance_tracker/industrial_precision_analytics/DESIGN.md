---
name: Industrial Precision Analytics
colors:
  surface: '#131315'
  surface-dim: '#131315'
  surface-bright: '#39393b'
  surface-container-lowest: '#0e0e10'
  surface-container-low: '#1b1b1d'
  surface-container: '#1f1f21'
  surface-container-high: '#2a2a2c'
  surface-container-highest: '#353437'
  on-surface: '#e4e2e4'
  on-surface-variant: '#c1c6d7'
  inverse-surface: '#e4e2e4'
  inverse-on-surface: '#303032'
  outline: '#8b90a0'
  outline-variant: '#414755'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e69'
  primary-container: '#4b8eff'
  on-primary-container: '#00285c'
  inverse-primary: '#005bc1'
  secondary: '#68d3ff'
  on-secondary: '#003546'
  secondary-container: '#139cc7'
  on-secondary-container: '#002e3d'
  tertiary: '#ffb595'
  on-tertiary: '#571e00'
  tertiary-container: '#ef6719'
  on-tertiary-container: '#4c1a00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#bee9ff'
  secondary-fixed-dim: '#68d3ff'
  on-secondary-fixed: '#001f2a'
  on-secondary-fixed-variant: '#004d64'
  tertiary-fixed: '#ffdbcc'
  tertiary-fixed-dim: '#ffb595'
  on-tertiary-fixed: '#351000'
  on-tertiary-fixed-variant: '#7c2e00'
  background: '#131315'
  on-background: '#e4e2e4'
  surface-variant: '#353437'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.25'
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  data-display:
    fontFamily: JetBrains Mono
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: -0.05em
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '500'
    lineHeight: '1'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 20px
  margin-mobile: 16px
  margin-desktop: 32px
---

## Brand & Style
The design system is engineered for high-stakes industrial environments where clarity and rapid data processing are paramount. It adopts a **Modern Corporate** aesthetic with a lean toward **Minimalism** to ensure that critical performance metrics remain the focal point. 

The personality is authoritative, precise, and reliable. It targets plant managers and systems engineers who require a "heads-up display" experience that minimizes cognitive load while maximizing information density. The visual language utilizes a dark-mode foundation to reduce eye strain during long monitoring shifts, employing subtle glassmorphism and soft shadows to organize complex data into a digestible, card-based hierarchy.

## Colors
This design system utilizes a **Dark Mode** primary palette to optimize contrast for data visualization. 

- **Primary Blue (#007AFF):** Reserved for primary actions, active navigation states, and key interactive elements.
- **Surface Palette:** The background uses a Deep Slate (#0A0A0C), while components sit on Surface Cards (#1C1C1E) to create a clear structural distinction.
- **Functional Colors:** Success Green, Warning Amber, and Danger Red are calibrated for high legibility against dark backgrounds, used strictly for status indicators and threshold alerts to prevent "alert fatigue."
- **Data Visualization:** Use the Secondary Blue and varied tints of the neutral scale for multi-line charts to maintain a monochromatic, professional feel.

## Typography
The system relies on **Inter** for its exceptional readability in digital interfaces. Its tall x-height and geometric clarity ensure that even small labels are legible. 

For technical data points, such as RPM, temperature, or pressure readings, we introduce **JetBrains Mono**. This monospaced font prevents "jumping" numbers during real-time data refreshes, providing a stable visual experience for monitoring fluctuating metrics. Headlines are kept tight with slight negative letter-spacing to maintain a dense, professional look appropriate for industrial dashboards.

## Layout & Spacing
The layout follows a **Fixed-Fluid Hybrid** model. The sidebar navigation remains a fixed 240px width on desktop, while the main content area utilizes a 12-column fluid grid.

- **Rhythm:** A 4px baseline grid governs all spacing. Components typically use 16px (md) or 24px (lg) padding to maintain internal breathing room within dense data environments.
- **Grid:** On desktop, cards span 3, 4, or 6 columns depending on the complexity of the visualization.
- **Responsive Behavior:** 
  - **Desktop:** Multi-column layout with persistent sidebar.
  - **Tablet:** 2-column card layout; sidebar collapses to an icon-only rail.
  - **Mobile:** Single-column stack; margins reduce to 16px; sidebar moves to a bottom navigation or "hamburger" overlay.

## Elevation & Depth
Depth is created through **Tonal Layering** rather than aggressive shadows. 

1. **Floor:** The application background (#0A0A0C) is the lowest level.
2. **Cards/Plates:** Dashboard cards use a slightly lighter (#1C1C1E) fill with a 1px subtle border (#2C2C2E) to define edges.
3. **Floating Elements:** Modals and tooltips use a soft, 15% opacity black shadow with a 20px blur and a subtle Primary Blue tint to indicate interactivity.
4. **Active States:** Hovering over a card or interactive chart element should trigger a slight "lift" effect using a subtle outer glow of the Primary Blue at 10% opacity.

## Shapes
To maintain a professional and "engineered" feel, the system uses **Soft (0.25rem)** roundedness. 

- **Cards & Sections:** Use `rounded-lg` (0.5rem) to provide a modern look that isn't overly organic or playful.
- **Buttons & Inputs:** Use the base 4px (0.25rem) radius for a sharp, precise appearance.
- **Status Badges:** These are the only elements allowed to be "pill-shaped" to distinguish them from interactive buttons.

## Components
- **Data Visualization Cards:** Contain a header with a title and "more" menu, a primary metric in JetBrains Mono, and a Sparkline or Line Chart showing a 24-hour trend.
- **Status Badges:** Small, high-contrast indicators. Use a background tint of the status color at 20% opacity with 100% opacity text for maximum legibility.
- **Buttons:** 
  - *Primary:* Solid #007AFF with white text. 
  - *Secondary:* Ghost style with Primary Blue border and text.
- **Progress Bars:** Thin 4px tracks. The "fill" should use a subtle gradient and change color based on threshold (e.g., turning Red at 90%).
- **Sidebar:** Darker than the main background (#050505). Active items are indicated by a 3px Primary Blue vertical bar on the left edge.
- **Input Fields:** Darker surface (#0A0A0C) with a subtle 1px border. On focus, the border transitions to Primary Blue with a subtle 2px glow.
- **Real-time Line Charts:** Use 2px stroke width for lines. Fill the area under the line with a 5% opacity gradient of the line color for depth.