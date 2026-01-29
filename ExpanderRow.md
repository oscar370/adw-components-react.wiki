### Usage

````tsx
// Basic usage with title and content
<ExpanderRow title="General Settings">
  <p>Content goes here</p>
</ExpanderRow>

// Usage with a subtitle
<ExpanderRow 
  title="Notifications" 
  subtitle="Manage how you receive alerts"
>
  <SwitchRow
    title="Activate"
    checked={notificationsEnabled}
    onChange={() => setNotificationsEnabled(!notificationsEnabled)}
  />
</ExpanderRow>
````

### Dependencies

- headlessui
- lucide-react
- Tailwind CSS, CSS variables (`--hover`, `--dim-fg`, `--expander-card-bg`)

### Considerations

- Built on Headless UI Disclosure for accessible expand/collapse functionality
- Rendered `ListBox` as parent container
- Subtitle prop accepts both strings and complex React nodes for layout flexibility