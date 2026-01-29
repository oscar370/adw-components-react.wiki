## Usage
```tsx
// Basic text input row
<EntryRow 
  title="Username" 
  name="username" 
  placeholder="Enter your username" 
/>

// Email input with custom type
<EntryRow 
  title="Email" 
  name="email" 
  type="email" 
  placeholder="name@example.com" 
/>

// Password input with value handling
<EntryRow 
  title="Password" 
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
  - The static checkmark SVG can be disabled with the `disabledIcon` prop
  - Input type defaults to "text" but supports all standard HTML types