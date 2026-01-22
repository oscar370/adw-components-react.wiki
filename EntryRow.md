## Usage
```tsx
// Basic text input row
<EntryRow 
  label="Username" 
  name="username" 
  placeholder="Enter your username" 
/>

// Email input with custom type
<EntryRow 
  label="Email" 
  name="email" 
  type="email" 
  placeholder="name@example.com" 
/>

// Password input with value handling
<EntryRow 
  label="Password" 
  name="password" 
  type="password" 
  value={password} 
  onChange={(e) => setPassword(e.target.value)} 
/>
```

## Dependencies
- Tailwind CSS (requires CSS variables: `--dim-fg`, `--hover`)

## Considerations
- The component accepts the same attributes as an input
- Must be used within `ListBox` component
- Screen reader support via semantic label structure
- **Behavioral notes**:
  - The static checkmark SVG is always visible (not interactive)
  - Input type defaults to "text" but supports all standard HTML types