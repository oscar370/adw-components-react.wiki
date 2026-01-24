## Usage
```tsx
// Default horizontal layout with gap
<Box>
  <Button>Save</Button>
  <Button>Cancel</Button>
</Box>

// Vertical layout
<Box align="vertical">
  <div>Item 1</div>
  <div>Item 2</div>
</Box>

// Custom gap spacing
<Box gap={2.5}>
  <div>Content 1</div>
  <div>Content 2</div>
</Box>

// Linked variant (connected items with borders)
<Box linked>
  <Button>First</Button>
  <Button>Second</Button>
  <Button>Third</Button>
</Box>

// Linked vertical layout
<Box linked align="vertical">
  <div>Option A</div>
  <div>Option B</div>
</Box>
```

## Dependencies
- clsx (for class merging)
- Tailwind and CSS variable (`--border`)

## Considerations
- **Gap behavior**:
  - Default gap is `1.5`
  - Gap only applies when `linked` is false
- **Linked mode**:
  - When `linked=true`box.tsx, children are connected with shared borders
  - Children have `rounded-none` applied (original borders removed)
  - Horizontal layout: first child gets left border radius, last child gets right border radius
  - Vertical layout: first child gets top border radius, last child gets bottom border radius
  - Dividers use `--border` CSS variable for color (must be defined in CSS)
- Dividers are visual only (no screen reader impact)
- Gap only supports numeric values 
