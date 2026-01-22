## Usage
```tsx
// Basic text input row
<Entry
  label="Username" 
  name="username" 
  placeholder="Enter your username" 
/>

// Email input with custom type
<Entry
  label="Email" 
  name="email" 
  type="email" 
  placeholder="name@example.com" 
/>

// Password input with value handling
<Entry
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