---
name: Organic Mint Finance
colors:
  surface: '#f8faf8'
  surface-dim: '#d8dad9'
  surface-bright: '#f8faf8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f2'
  surface-container: '#eceeec'
  surface-container-high: '#e6e9e7'
  surface-container-highest: '#e1e3e1'
  on-surface: '#191c1b'
  on-surface-variant: '#3f4a3d'
  inverse-surface: '#2e3130'
  inverse-on-surface: '#eff1ef'
  outline: '#6f7a6c'
  outline-variant: '#becab9'
  surface-tint: '#006e21'
  primary: '#006e21'
  on-primary: '#ffffff'
  primary-container: '#98fb98'
  on-primary-container: '#067625'
  inverse-primary: '#7adc7d'
  secondary: '#635f40'
  on-secondary: '#ffffff'
  secondary-container: '#e8e0ba'
  on-secondary-container: '#686344'
  tertiary: '#52625b'
  on-tertiary: '#ffffff'
  tertiary-container: '#d7e9e0'
  on-tertiary-container: '#596962'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#96f996'
  primary-fixed-dim: '#7adc7d'
  on-primary-fixed: '#002105'
  on-primary-fixed-variant: '#005316'
  secondary-fixed: '#eae3bc'
  secondary-fixed-dim: '#cec7a2'
  on-secondary-fixed: '#1f1c04'
  on-secondary-fixed-variant: '#4b472b'
  tertiary-fixed: '#d5e7de'
  tertiary-fixed-dim: '#b9cbc2'
  on-tertiary-fixed: '#0f1e19'
  on-tertiary-fixed-variant: '#3a4a44'
  background: '#f8faf8'
  on-background: '#191c1b'
  surface-variant: '#e1e3e1'
typography:
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.5rem
  DEFAULT: 1rem
  md: 1.5rem
  lg: 2rem
  xl: 3rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 40px
  xl: 64px
  gutter: 20px
  margin-mobile: 20px
  margin-desktop: 120px
---

## Brand & Style

The design system is centered around the "Xiao Qing Xin" aesthetic—a modern, East Asian-inspired movement that emphasizes "small and fresh" visuals. It is designed to transform the often-stressful experience of personal finance into a calm, restorative ritual. 

The brand personality is **organic, breathable, and gentle**. It prioritizes clarity over density, using expansive white space to reduce cognitive load. The UI style blends **Minimalism** with **Glassmorphism**, utilizing soft-focus background blurs and translucent layers to suggest a sense of air and light. This creates a digital environment that feels like a sun-drenched, well-organized home office rather than a rigid corporate ledger.

## Colors

The palette is anchored by a refreshing Mint Green (#98FB98) to signify growth and vitality, paired with a sophisticated Sage Green (#B2AC88) for grounding and stability.

- **Primary (Mint Green):** Used for key actions, positive growth indicators, and primary navigation states.
- **Secondary (Sage Green):** Used for secondary information, muted icons, and grounding elements to provide an "earthy" balance.
- **Backgrounds:** Pure white is avoided. Surfaces use a "Pale Matcha" tint (#F8FAF8) to maintain a soft, low-contrast appearance that is easy on the eyes during extended sessions.
- **Glassmorphism:** Overlays use a semi-transparent white (80% opacity) with a high background blur (20px-32px) to maintain the "fresh" and airy feel.

## Typography

This design system utilizes **Plus Jakarta Sans** for its entire type scale. Its soft, rounded terminals and open apertures align perfectly with the "fresh and friendly" brand narrative.

Typography should be treated with generous line-heights to ensure the text "breathes." Headlines use a slightly tighter letter spacing and a bold weight to create a modern, confident hierarchy. For financial data and numbers, we utilize the medium weight of Plus Jakarta Sans to ensure legibility without appearing overly aggressive or clinical.

## Layout & Spacing

The layout philosophy follows a **fluid grid** with strict "safe zones" to maintain a minimalist feel. We use an 8px base unit to ensure consistency across all components.

- **Mobile:** A single-column layout with 20px side margins. Elements should be grouped in cards with 16px of internal padding.
- **Desktop:** A 12-column grid centered in a max-width container of 1280px. 
- **Vertical Rhythm:** Large vertical gaps (40px+) between major sections are encouraged to emphasize the "Xiao Qing Xin" aesthetic of openness and calm. Avoid cluttering the screen with too many small modules; group related financial metrics into a single, cohesive glassmorphic container.

## Elevation & Depth

This design system avoids high-contrast, black shadows. Depth is created through a combination of **Tonal Layers** and **Glassmorphism**:

1.  **The Base Layer:** The background tint (#F8FAF8).
2.  **The Sheet Layer:** White cards with a 1px border (#E0F2E9) and a very soft, diffused shadow. Shadows should use the Sage color (#B2AC88) at 10% opacity, with a high blur radius (30px) and a small Y-offset (8px) to feel organic and "floating."
3.  **The Glass Layer:** For floating action buttons, navigation bars, and modal overlays. These use a backdrop filter blur (24px) with a semi-transparent white fill, creating a sense of frosted glass that lets the green tints of the background glow through.

## Shapes

The shape language is dominated by **pill-shaped** and highly rounded forms. Square corners are strictly forbidden.

- **Standard Containers:** Use a minimum radius of 24px to appear soft and inviting.
- **Interactive Elements:** Buttons and tags utilize a fully rounded (pill) radius.
- **Nested Elements:** When placing a button inside a card, ensure the inner radius is proportional to the outer radius to maintain visual harmony.

## Components

### Buttons
Primary buttons use a solid Mint Green (#98FB98) fill with dark forest-green text for contrast. They are always pill-shaped. Secondary buttons use a Sage-tinted transparent background with a 1.5px border.

### Cards
Cards are the primary organizational unit. They should be styled with a white background, 24px corner radius, and a 1px "Sage-mist" border. Use internal padding of 24px to ensure content doesn't feel cramped.

### Input Fields
Inputs should feel recessed or flat. Use a light Sage-tinted background (#F0F4F0) with a 24px radius. Focus states are indicated by a 2px Mint Green border and a subtle inner glow.

### Chips & Progress Bars
Progress bars (for budget tracking) should be thick (12px height) with fully rounded ends. The track should be a very light tertiary green, while the fill uses the vibrant Mint Green.

### Selection Controls
Checkboxes and radio buttons should be slightly oversized (24px) to make them feel "squishy" and easy to interact with. When selected, they utilize a Mint Green fill with a white checkmark/dot.