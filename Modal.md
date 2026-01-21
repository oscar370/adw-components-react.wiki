## Usage
```tsx
<Modal title="Settings" open={isOpen} onClose={closeModal}>
  <div className="py-4">Content goes here</div>
</Modal>
```

## Dependencies
- `@headlessui/react` (for Dialog, DialogBackdrop, DialogPanel components)
- `react-i18next`
- Tailwind CSS (requires `--dialog-bg` token for background color)

## Considerations
- Must have translation namespace "arias" (`@/lib/i18next`)
- **Accessibility**:
  - Modal uses Headless UI's built-in focus management
  - Close button has proper `aria-label` and `title` using translations
  - Title uses `aria-labelledby` for screen reader accessibility
- **Behavioral constraints**:
  - Requires `open` prop to control visibility (boolean)
  - `onClose` must handle state management (e.g., `setOpen(false)`)