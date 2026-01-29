### Usage

```tsx
// Basic search input
<EntrySearch placeholder="Search networks..." />

// Controlled search input
<EntrySearch 
  value={query} 
  onChange={(e) => setQuery(e.target.value)} 
  placeholder="Search..." 
/>
```

### Dependencies

- `lucide-react`, Tailwind CSS, and CSS variables (`--hover`, `--card-bg`, `--dim-fg`)

### Considerations

- Inherits all standard `InputHTMLAttributes` for full HTML input compatibility
- Wraps the input in a decorative container with a fixed search icon prefix
- Applies a background color change on container hover via the `--hover` variable