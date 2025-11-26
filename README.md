# Edzest Brand System

A comprehensive, reusable CSS design system containing brand colors, typography, and component styles for consistent brand experiences across projects.

## 🎨 Features

- **Brand Colors**: Complete color palette with CSS variables
- **Typography**: Pre-configured heading and body text styles
- **Buttons**: Ready-to-use button components with multiple variants
- **Utility Classes**: Quick styling classes for common use cases
- **Responsive**: Mobile-first responsive design
- **Lightweight**: Minimal CSS footprint

## 🚀 Quick Start

### Method 1: CDN (Recommended)

Add this to your HTML `<head>`:

```html
<link rel="stylesheet" href="https://edzest.github.io/edzest-brand/edzest-brand.css">
```

### Method 2: Download

1. Download `edzest-brand.css` from this repository
2. Include it in your project:
   ```html
   <link rel="stylesheet" href="path/to/edzest-brand.css">
   ```

## 📖 Documentation

Visit the [live documentation](https://edzest.github.io/edzest-brand/) for complete usage guidelines, examples, and API reference.

## 🎯 Usage Examples

### Using CSS Variables

```css
.my-button {
    background-color: var(--edzest-primary-color);
    color: white;
    padding: 1rem 2rem;
    border-radius: 8px;
}
```

### Using Button Classes

```html
<button class="edzest-button">Primary Button</button>
<button class="edzest-button edzest-button-secondary">Secondary</button>
<button class="edzest-button edzest-button-accent">Accent</button>
<button class="edzest-button edzest-button-outline">Outline</button>
```

### Using Utility Classes

```html
<div class="edzest-bg-primary">Primary Background</div>
<p class="edzest-text-accent">Accent Text Color</p>
<section class="edzest-section">Section with padding</section>
```

## 🎨 Brand Colors

| Color | Variable | Hex | Usage |
|-------|----------|-----|-------|
| Primary | `--edzest-primary-color` | #4748AC | Buttons, links, key elements |
| Secondary | `--edzest-secondary-color` | #8A8BFF | Hover states, secondary elements |
| Accent | `--edzest-accent-color` | #FFB870 | Highlights, callouts |
| Neutral Dark | `--edzest-neutral-dark-color` | #2A2A40 | Headings, text |
| Neutral Light | `--edzest-neutral-light-color` | #F5F6FA | Backgrounds |

## 📝 Typography

- **Headings**: Use `Sentient` font family (serif)
- **Body Text**: Use `GeneralSans` font family (sans-serif)

**Note**: You'll need to include the font files in your project or override the font-family in your CSS.

## 🔧 Customization

You can override CSS variables in your own stylesheet:

```css
:root {
    --edzest-primary-color: #your-color;
    --edzest-secondary-color: #your-color;
}
```

## 📦 Components

### Buttons

- `.edzest-button` - Primary button
- `.edzest-button-secondary` - Secondary variant
- `.edzest-button-accent` - Accent variant
- `.edzest-button-outline` - Outline variant
- `.edzest-button-full-width` - Full width button

### Utility Classes

- `.edzest-text-primary` - Primary text color
- `.edzest-text-secondary` - Secondary text color
- `.edzest-text-accent` - Accent text color
- `.edzest-bg-primary` - Primary background
- `.edzest-bg-secondary` - Secondary background
- `.edzest-bg-accent` - Accent background
- `.edzest-bg-neutral-light` - Neutral light background
- `.edzest-bg-neutral-dark` - Neutral dark background
- `.edzest-section` - Section with standard padding
- `.edzest-container` - Container with max-width

## 📱 Responsive

The CSS includes responsive breakpoints:
- Mobile: ≤480px
- Tablet: ≤968px
- Desktop: >968px

## 🤝 Contributing

This is a brand system for Edzest. For updates or changes, please contact the brand team.

## 📄 License

Copyright © Edzest. All rights reserved.

## 🔗 Links

- [Live Documentation](https://edzest.github.io/edzest-brand/)
- [GitHub Repository](https://github.com/edzest/edzest-brand)

