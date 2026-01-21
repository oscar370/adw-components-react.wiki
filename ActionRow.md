## Usage
```tsx
// As a button
<ActionRow 
  as="button"
  title="Settings" 
  subtitle="Account preferences" 
  icon={<SettingsIcon />}
  onClick={() => console.log("Settings clicked")}
/>

// As a Link (React Router)
<ActionRow
  as={Link} 
  title="Dashboard" 
  to="/dashboard"
  isActive={true}
  icon={<DashboardIcon />}
  accent="text-(--text)"
/>

// As a static row
<ActionRow 
  title="Storage" 
  subtitle="5.2 GB used" 
  property={true}
  icon={<StorageIcon />}
/>
```

## Dependencies
- **clsx** (for conditional class names)
- **react-router-dom** (for `Link` component)
- **Tailwind CSS variables** defined in index.css:
  - `--hover`, `--active`, `--accent`, `--dim-fg`

## Considerations
- Must be used as a child of `ListBox`
- **Required props**:
  - `as="button"`: Requires `onClick`
  - `as="a"`: Requires `href`
  - `as="Link"`: Requires `to`
- `property={true}` adjusts styling for property rows (smaller text, no hover states)
- Uses `aria-current="page"` for accessibility when `isActive` is true
- The prop `accent` applies classes to the icon, by default it will set the color defined with `--accent`.