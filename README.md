# Edzest Brand System

A comprehensive, reusable CSS design system containing brand colors, typography, and component styles for consistent brand experiences across projects.

## 🎨 Features

- **Brand Colors**: Complete color palette with CSS variables
- **Typography**: Pre-configured heading and body text styles using Sentient and GeneralSans fonts
- **Buttons**: Ready-to-use button components with hover effects
- **Utility Classes**: Quick styling classes for common use cases
- **Responsive**: Mobile-first responsive design with breakpoints
- **Lightweight**: Minimal CSS footprint

## 🚀 Quick Start

### Method 1: CDN (Recommended)

Add this to your HTML `<head>`:

```html
<link rel="stylesheet" href="https://edzest.github.io/edzest-brand/ez-brand.css">
```

### Method 2: Download

1. Download `ez-brand.css` from this repository
2. Include it in your project:
   ```html
   <link rel="stylesheet" href="path/to/ez-brand.css">
   ```
3. **Note**: Font paths are relative. Adjust the font paths in `ez-brand.css` based on your project structure, or ensure the `assets/fonts/` directory structure is maintained.

## 📖 Documentation

Visit the [live documentation](https://edzest.github.io/edzest-brand/) for complete usage guidelines, examples, and API reference.

## 🎯 Usage Examples

### Using CSS Variables

```css
.my-button {
    background-color: var(--ez-primary-color);
    color: white;
    padding: 1rem 2rem;
    border-radius: 8px;
}

/* Legacy variable names also work for backward compatibility */
.my-element {
    color: var(--primary-color); /* Same as --ez-primary-color */
}
```

### Using Button Classes

```html
<!-- Primary action button -->
<button class="ez-action-button">Click Me</button>

<!-- Full width button -->
<button class="ez-action-button ez-full-width">Full Width Button</button>
```

### Using Typography Classes

```html
<!-- Headings -->
<h1 class="ez-heading-h1">Main Heading</h1>
<h2 class="ez-heading-h2">Section Heading</h2>
<h3 class="ez-heading-h3">Subsection Heading</h3>

<!-- Body text -->
<p class="ez-body-text">Regular body text</p>
<p class="ez-body-text-large">Large body text</p>
<p class="ez-body-text-small">Small body text</p>
```

### Using Container Classes

```html
<!-- Standard container (1200px max-width) -->
<div class="ez-container">
    <!-- Your content -->
</div>

<!-- Narrow container (800px max-width) -->
<div class="ez-container-narrow">
    <!-- Your content -->
</div>

<!-- Wide container (1400px max-width) -->
<div class="ez-container-wide">
    <!-- Your content -->
</div>
```

### Using Logo Link Component

```html
<a href="/" class="ez-logo-link">
    <img src="path/to/logo.png" alt="Logo">
</a>
```

### Using Base Reset

```html
<!-- Apply reset to a specific container -->
<div class="ez-reset">
    <!-- All child elements will have reset styles -->
</div>
```

## 🎨 Brand Colors

| Color | Variable | Hex | Usage |
|-------|----------|-----|-------|
| Primary | `--ez-primary-color` | #4748AC | Buttons, links, key elements |
| Secondary | `--ez-secondary-color` | #8A8BFF | Hover states, secondary elements |
| Accent | `--ez-accent-color` | #FFB870 | Highlights, callouts |
| Neutral Dark | `--ez-neutral-dark-color` | #2A2A40 | Headings, text |
| Neutral Light | `--ez-neutral-light-color` | #F5F6FA | Backgrounds |

**Legacy Variables**: For backward compatibility, the following variables are also available:
- `--primary-color` (aliases to `--ez-primary-color`)
- `--secondary-color` (aliases to `--ez-secondary-color`)
- `--accent-color` (aliases to `--ez-accent-color`)
- `--neutral-light-color` (aliases to `--ez-neutral-light-color`)
- `--neutral-dark-color` (aliases to `--ez-neutral-dark-color`)

## 📝 Typography

The brand system uses two font families:

- **Headings**: `Sentient` (serif) - Used for all headings (h1, h2, h3)
- **Body Text**: `GeneralSans` (sans-serif) - Used for body text, buttons, and UI elements

### Typography Classes

- `.ez-heading-h1` - Hero heading (3.5rem, responsive)
- `.ez-heading-h2` - Section heading (2.5rem, responsive)
- `.ez-heading-h3` - Subsection heading (1.75rem, responsive)
- `.ez-body-text` - Regular body text (1rem)
- `.ez-body-text-large` - Large body text (1.25rem)
- `.ez-body-text-small` - Small body text (0.95rem)

**Note**: Font files must be included in your project. The CSS references fonts from `./assets/fonts/`. Adjust paths as needed.

## 📦 Components

### Buttons

- `.ez-action-button` - Primary action button with hover effects
  - Includes hover state (color change, lift effect)
  - Includes active state
  - Includes focus state for accessibility
- `.ez-action-button.ez-full-width` - Full width variant

### Logo Link

- `.ez-logo-link` - Styled logo link with hover opacity effect
  - Automatically styles contained images

### Containers

- `.ez-container` - Standard container (max-width: 1200px)
- `.ez-container-narrow` - Narrow container (max-width: 800px)
- `.ez-container-wide` - Wide container (max-width: 1400px)

### Base Reset

- `.ez-reset` - Applies box-sizing, margin, and padding reset to element and all children

## 📱 Responsive Breakpoints

The CSS includes responsive breakpoints with automatic adjustments:

- **Desktop**: >1024px (default styles)
- **Tablet**: ≤1024px (adjusted font sizes and padding)
- **Mobile**: ≤768px (further adjustments, buttons become full-width)
- **Small Mobile**: ≤480px (compact styles)

All typography and container classes automatically adjust at these breakpoints.

## 🔧 Customization

You can override CSS variables in your own stylesheet:

```css
:root {
    --ez-primary-color: #your-color;
    --ez-secondary-color: #your-color;
    --ez-accent-color: #your-color;
    --ez-neutral-light-color: #your-color;
    --ez-neutral-dark-color: #your-color;
}
```

## 📁 File Structure

When using this in external projects, maintain the following structure or update font paths:

```
your-project/
├── ez-brand.css
└── assets/
    └── fonts/
        ├── Sentient/
        │   └── Fonts/
        │       ├── TTF/
        │       │   └── Sentient-Variable.ttf
        │       └── OTF/
        │           └── Sentient-Bold.otf
        └── GeneralSans_Complete/
            └── Fonts/
                └── OTF/
                    ├── GeneralSans-Regular.otf
                    └── GeneralSans-Bold.otf
```

## 🤝 Contributing

This is a brand system for Edzest. For updates or changes, please contact the brand team.

## 📄 License

Copyright © Edzest. All rights reserved.

## 🔗 Links

- [Live Documentation](https://edzest.github.io/edzest-brand/)
- [GitHub Repository](https://github.com/edzest/edzest-brand)
