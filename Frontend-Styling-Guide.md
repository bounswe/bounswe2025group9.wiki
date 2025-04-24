# Styling Guide

## Overview

This document outlines the styling system used in the NutriHub frontend application. The system is built on top of Tailwind CSS and custom CSS components, with support for both light and dark themes.

## Theme System

### Theme Variables

The application uses CSS variables for consistent theming across components. There are two main themes:

1. **Dark Theme (Default)**

   - Dark backgrounds with light text
   - Blue accent colors
   - Deep shadows

<img width="1313" alt="image" src="https://github.com/user-attachments/assets/93273ea9-53ca-41cc-bcf4-73b4c3323e94" />


2. **Light Theme**
   - Light yellowish backgrounds
   - Green navbar/footer
   - Lighter shadows

<img width="1309" alt="image" src="https://github.com/user-attachments/assets/71e735e5-7e3f-4d34-ac59-3514c31875b3" />


### Theme Toggle

The theme can be toggled using the `ThemeToggle` component. The theme class `light-theme` is applied to the root element when in light mode.

## Component Classes

### Card Component

```css
.nh-card {
  background-color: var(--color-bg-secondary);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-md);
  padding: var(--space-6);
  overflow: hidden;
  border: 1px solid var(--color-gray-800);
}
```

<img width="403" alt="image" src="https://github.com/user-attachments/assets/659a7f3d-2c23-4abf-a4c8-ad16c3fb2997" />


### Button Components

```css
.nh-button {
  display: inline-block;
  padding: var(--space-2) var(--space-4);
  border-radius: var(--radius-md);
  font-weight: 500;
  transition: all 0.2s ease;
}

/* Button variants */
.nh-button-primary .nh-button-secondary .nh-button-outline .nh-button-lg;
```

<img width="211" alt="image" src="https://github.com/user-attachments/assets/53160080-486b-4c62-8459-1c6d79082eb7" />


### Typography

```css
.nh-title .nh-title-lg .nh-subtitle .nh-text .nh-text-light;
```

<img width="535" alt="image" src="https://github.com/user-attachments/assets/6421d855-9000-4b41-bd7c-b77d6d147735" />


### Layout Components

```css
.nh-container .nh-grid .nh-navbar .nh-footer;
```


## Usage Examples

### Card Usage

```tsx
<div className="nh-card">
  <h3 className="nh-subtitle">Card Title</h3>
  <p className="nh-text">Card content</p>
</div>
```

### Button Usage

```tsx
<button className="nh-button nh-button-primary">
  Primary Button
</button>

<button className="nh-button nh-button-secondary">
  Secondary Button
</button>

<button className="nh-button nh-button-outline">
  Outline Button
</button>
```

### Typography Usage

```tsx
<h1 className="nh-title-lg">Large Title</h1>
<h2 className="nh-title">Regular Title</h2>
<h3 className="nh-subtitle">Subtitle</h3>
<p className="nh-text">Regular text</p>
<p className="nh-text-light">Light text</p>
```

### Layout Usage

```tsx
<div className="nh-container">
  <div className="nh-grid">{/* Grid items */}</div>
</div>
```

## Best Practices

1. **Consistent Spacing**

   - Use the predefined spacing variables (`--space-*`)
   - Example: `padding: var(--space-4)`

2. **Responsive Design**

   - Use Tailwind's responsive prefixes (md:, lg:, etc.)
   - Example: `className="flex flex-col md:flex-row"`

3. **Theme Awareness**

   - Always consider both light and dark themes
   - Use theme variables for colors
   - Example: `color: var(--color-light)`

4. **Component Composition**
   - Combine utility classes with component classes
   - Example: `className="nh-card flex items-center"`

## Theme Variables Reference

### Colors

```css
--color-primary
--color-primary-hover
--color-bg-primary
--color-bg-secondary
--color-bg-tertiary
--color-dark
--color-light
```

### Spacing

```css
--space-1: 0.25rem
--space-2: 0.5rem
--space-4: 1rem
--space-6: 1.5rem
--space-8: 2rem
```

### Border Radius

```css
--radius-sm: 0.125rem
--radius-md: 0.375rem
--radius-lg: 0.5rem
```

### Shadows

```css
--shadow-sm
--shadow-md
--shadow-lg
```

## Example Components

### Navbar

```tsx
<nav className="nh-navbar">
  <div className="nh-container">{/* Navbar content */}</div>
</nav>
```

### Footer

```tsx
<footer className="nh-footer">
  <div className="nh-container">{/* Footer content */}</div>
</footer>
```

### Grid Layout

```tsx
<div className="nh-grid">
  <div className="nh-card">{/* Card content */}</div>
  {/* More cards */}
</div>
```

## Notes

- Always use the provided component classes for consistency
- Custom styles should be added sparingly and only when necessary
- Test components in both light and dark themes
- Use Tailwind utilities for layout and spacing when appropriate
