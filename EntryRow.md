## Usage
```tsx
// Basic text input row
<EntryRow 
  label="Username" 
  id="username" 
  placeholder="Enter your username" 
/>

// Email input with custom type
<EntryRow 
  label="Email" 
  id="email" 
  type="email" 
  placeholder="name@example.com" 
/>

// Password input with value handling
<EntryRow 
  label="Password" 
  id="password" 
  type="password" 
  value={password} 
  onChange={(e) => setPassword(e.target.value)} 
/>
```

## Dependencies
- clsx (for class merging)
- Tailwind CSS (requires CSS variables: `--dim-fg`, `--hover`)

## Considerations
- The component accepts the same attributes as an input
- Must be used within `ListBox` component
- **Accessibility**:
  - Properly associated label via `htmlFor={id}`
  - Focus states use `focus-within` for label background
  - Screen reader support via semantic label structure
- **Behavioral notes**:
  - The static checkmark SVG is always visible (not interactive)
  - Input type defaults to "text" but supports all standard HTML types