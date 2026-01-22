## Usage
```tsx
// Basic usage (as div)
<ActionRow title="Profile" subtitle="View your profile" />

// As button (interactive)
<ActionRow
  title="Edit"
  onClick={() => console.log('Edit clicked')}
  as="button"
/>

// As Link
<ActionRow
  title="Dashboard"
  to="/dashboard"
  isActive={currentPath === '/dashboard'}
  forceHover
  as={Link}
/>

// With icon and property variant
<ActionRow
  title="Location"
  subtitle="Current location"
  icon={<MapPin className="h-4 w-4" />}
  property
/>
```

## Dependencies
- clsx (for class merging)
- Tailwind CSS (for utility classes and CSS variables: `--hover`, `--active`, `--accent`, `--dim-fg`)

## Considerations
- The component must be wrapped in `Listbox` component
- The `as` prop can be any element; it will inherit the attributes of that element.
- The `hover` style is only applied when the `onClick` prop is passed. It can be forced using the `forceHover` prop, but it will still remain inactive if it also has the `isActive` prop
- `property` variant changes title/subtitle to smaller, dimmed style (`text-sm` and `text-(--dim-fg)`)
- Icon color defaults to `--accent` (override with `accent` prop)
- Accessibility: `aria-current` for active items, hidden icon container for screen readers
- Non-interactive mode uses `select-text` for copy-paste behavior