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

// As Link (with react-router-dom)
<ActionRow
  title="Dashboard"
  to="/dashboard"
  isActive={currentPath === '/dashboard'}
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
- react-router-dom (for Link component)
- Tailwind CSS (for utility classes and CSS variables: `--hover`, `--active`, `--accent`, `--dim-fg`)

## Considerations
- The component must be wrapped in `Listbox` component
- `isActive` only affects interactive elements (button, anchor, Link) and sets `aria-current="page"`
- `property` variant changes title/subtitle to smaller, dimmed style (`text-sm` and `text-(--dim-fg)`)
- Icon color defaults to `--accent` (override with `accent` prop)
- Accessibility: `aria-current` for active items, hidden icon container for screen readers
- `as` prop must be one of: `"div"`, `"button"`, `"a"`, or `Link` (react-router)
- Non-interactive mode (`as="div"`) uses `select-text` for copy-paste behavior