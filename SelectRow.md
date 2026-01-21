## Usage
```tsx
// Default usage
<SelectRow
  title="Language"
  value="en"
  options={[
    { value: 'en', label: 'English' },
    { value: 'es', label: 'Spanish' },
  ]}
  onChange={handleLanguageChange}
/>

// With subtitle
<SelectRow
  title="Theme"
  subtitle="Current: Light"
  value="light"
  options={[
    { value: 'light', label: 'Light' },
    { value: 'dark', label: 'Dark' },
  ]}
  onChange={handleThemeChange}
/>

// With icon
<SelectRow
  title="Currency"
  icon={<CurrencyIcon />}
  value="usd"
  options={[
    { value: 'usd', label: 'USD' },
    { value: 'eur', label: 'EUR' },
  ]}
  onChange={handleCurrencyChange}
/>
```

## Dependencies
- @headlessui/react
- lucide-react
- Tailwind with CSS variables: `--hover`, `--dim-fg`, `--accent`, `--dialog-bg`

## Considerations
- The component expects to be used within `ListBox` component
- The `value` must match one of the `options`'s `value` to display correct label
- The `options` array must contain at least one item
- Uses Headless UI's Listbox for keyboard accessibility and screen reader support