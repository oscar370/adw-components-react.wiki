### Usage

```tsx
// Basic search input
<EntrySearchRow placeholder="Search networks..." />

// Controlled search input
<EntrySearchRow 
  value={query} 
  onChange={(e) => setQuery(e.target.value)} 
  placeholder="Search..." 
/>
```

### Dependencies

- Lucide Icons
- Tailwind CSS, and CSS variables (`--hover`, `--card-bg`, `--dim-fg`)

### Considerations

- Must be used within `ListBox` component
- Inherits all standard `InputHTMLAttributes` for full HTML input compatibility
- Applies a background color change on container hover via the `--hover` variable