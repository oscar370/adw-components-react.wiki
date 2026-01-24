## Usage
```tsx
// Default (regular)
<Button>Submit</Button>

// Flat variant (no background)
<Button variant="flat">Cancel</Button>

// Suggested (accent background)
<Button variant="suggested">Save</Button>

// Destructive (red background)
<Button variant="destructive">Delete</Button>

// Pill variant (rounded full)
<Button variant="pill">View All</Button>

// Custom accent color
<Button accent="bg-[#FF6B6B]">Custom</Button>
```

## Dependencies
- clsx and twMerge (for class merging)
- Tailwind CSS (for utility classes and CSS variables: `--card-bg`, `--accent`, `--destructive`, `--hover`)

## Considerations
- The component accepts the same attributes as a button
- The component wraps the button in a container div for rounded corners, background color and shadows
- `variant` prop defines background and text styling
- `pill` variant uses `rounded-full` for circular buttons
- Disabled state uses `opacity-60` and `cursor-not-allowed`
- `accent` prop overrides background color (use with caution for consistency)
- Container maintains fixed height/width via `h-fit w-fit` while allowing content to shrink