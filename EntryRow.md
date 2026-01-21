## Usage
```tsx
<EntryRow
  label="Email"
  id="email"
  type="email"
  placeholder="Enter your email"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>
```

## Dependencies
- **`clsx`**: For dynamic class merging
- **Tailwind CSS variables**: `--dim-fg` (placeholder/text color), `--hover` (focus background)

## Considerations
- **Accessibility**:
  - Requires `id` prop for proper `htmlFor` association
  - Keyboard-navigable input with focus states
  - Semantic structure with `label` and `input` pairing
- **Design Constraints**:
  - Uses `min-h-13` (13px height) for consistent row sizing
  - Fixed checkmark icon (hardcoded SVG) as input suffix
- **Usage Context**:
  - Must be wrapped in `ListBox`
  - Requires controlled input pattern (via `value` and `onChange`). You can modify the props to accept other controllers (e.g., React Hook Form)
  - Default input type is `text` (can be overridden)