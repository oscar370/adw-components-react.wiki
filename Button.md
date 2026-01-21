### Button Component

#### Usage
```tsx
// Regular (default)
<Button>Save</Button>

// Flat (transparent)
<Button variant="flat">Cancel</Button>

// Suggested (primary action)
<Button variant="suggested">Submit</Button>

// Destructive (danger)
<Button variant="destructive">Delete</Button>

// Pill (rounded)
<Button variant="pill">Click Me</Button>

// Custom accent
<Button variant="suggested" accent="bg-[#ff6b6b]">Alert</Button>
```

#### Dependencies
- **clsx** (for conditional class merging)
- **Tailwind CSS variables** defined in index.css:
  - `--card-bg`, `--accent`, `--destructive`, `--hover`
  - *Required for all variants to render correctly*

#### Considerations
- **Wrapper structure**: Uses a `<div>` container for rounded corners/shadows (not a direct `<button>` element)
- **Variant behavior**:
  - `flat`: Transparent background with no shadow
  - `pill`: Fully rounded (`rounded-full`) with default background
  - `suggested`/`destructive`: White text on accent colors
- **Accessibility**:
  - You can define aria attributes in the component itself.
  - Disabled state automatically applies `opacity-60` and `cursor-not-allowed`
- **Customization**:
  - `accent` prop accepts any valid Tailwind class (e.g., `bg-[#ff6b6b]`)
  - *Avoid using `accent` with built-in variants (e.g., `suggested`), as it overrides default styles*