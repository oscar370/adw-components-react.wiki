## Usage
```tsx
// Regular (default)
<ButtonRow>Save</ButtonRow>

// Suggested (primary action)
<ButtonRow variant="suggested">Submit</ButtonRow>

// Destructive (danger)
<ButtonRow variant="destructive">Delete</ButtonRow>

// Custom accent (overrides variant)
<ButtonRow variant="suggested" accent="bg-[#ff6b6b]">Alert</ButtonRow>
```

## Dependencies
- **clsx** (for conditional class merging)
- **Tailwind CSS variables** defined in index.css:
  - `--accent`, `--destructive`, `--hover`
  - *Required for all variants to render correctly*

## Considerations
- **List context**: Must be used as a child of `ListBox`
- **Customization**:
  - `accent` prop accepts any valid Tailwind class (e.g., `bg-[#ff6b6b]`)
  - *Avoid using `accent` with built-in variants (e.g., `suggested`), as it overrides default styles*
- **Accessibility**:
  - Disabled state automatically applies `opacity-60` and `cursor-not-allowed`
  - You can define aria attributes in the component itself.
- **Layout note**: Uses `min-h-12` for consistent height across all variants