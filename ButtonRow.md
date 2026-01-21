## Usage
```tsx
// Default (regular)
<ButtonRow>Submit</ButtonRow>

// Suggested variant (accent background)
<ButtonRow variant="suggested">Save</ButtonRow>

// Destructive variant (red background)
<ButtonRow variant="destructive">Delete</ButtonRow>

// Disabled state
<ButtonRow disabled>Submit</ButtonRow>
```

## Dependencies
- clsx (for class merging)
- Tailwind CSS (for utility classes and CSS variables: `--accent`, `--destructive`, `--hover`)

## Considerations
- The component accepts the same attributes as a button
- Must be used within `ListBox` component
- `variant` prop affects background color and text color
- `accent` prop overrides background color (use sparingly for consistency)
- Disabled state uses Tailwind classes for visual feedback (`opacity-60`, `cursor-not-allowed`)
- Container uses `min-h-12` for consistent height across variants