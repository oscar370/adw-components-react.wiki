## Usage
```tsx
<Select
  title="Language"
  value="en"
  options={[
    { value: 'en', label: 'English' },
    { value: 'es', label: 'Spanish' },
  ]}
  placeholder="Select a option"
  onChange={handleLanguageChange}
/>
```

## Dependencies
- @headlessui/react
- lucide-react
- Tailwind with CSS variables: `--hover`, `--dim-fg`, `--accent`, `--dialog-bg`

## Considerations
- The `value` must match one of the `options`'s `value` to display correct label
- The `options` array must contain at least one item
- Uses Headless UI's Listbox for keyboard accessibility and screen reader support
- The `title` prop is optional
- The `placeholder` prop is optional. When there is no valid value to display as a label, that placeholder will be used as a fallback