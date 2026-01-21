## Usage
```tsx
// Basic usage
<SwitchRow
  title="Notifications"
  checked={notificationsEnabled}
  onChange={() => setNotificationsEnabled(!notificationsEnabled)}
/>

// With subtitle
<SwitchRow
  title="Dark Mode"
  subtitle="Switch to dark theme"
  checked={darkMode}
  onChange={() => setDarkMode(!darkMode)}
/>

// With icon
<SwitchRow
  title="Location Services"
  icon={<MapPin className="h-4 w-4" />}
  checked={locationServicesEnabled}
  onChange={() => setLocationServicesEnabled(!locationServicesEnabled)}
/>
```

## Dependencies
- Tailwind
- CSS variables: `--hover`, `--accent`, `--border`, `--dim-fg`

## Considerations
- Designed for `ListBox` component
- The `checked` prop must be a boolean (controlled component)
- The `onChange` callback is called with no arguments (parent handles state update)
- Uses hidden checkbox for full accessibility (keyboard navigation, screen readers)