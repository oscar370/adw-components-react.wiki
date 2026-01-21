## Usage
```tsx
// In your app's root layout (e.g., App.tsx)
function App() {
  return (
    <div>
      {/* Other content */}
      <ModalManager />
    </div>
  );
}

// Open a modal from anywhere in your app
const handleOpen = () => {
  modal.open("Settings", (
    <div className="p-4">Custom modal content</div>
  ));
};

// Close the top modal
const handleClose = () => {
  modal.close();
};

// Close a specific modal by ID
const handleSpecificClose = () => {
  const id = modal.open("Confirmation", ...);
  modal.close(id);
};

// Close all modals
const handleCloseAll = () => {
  modal.closeAll();
};
```

## Dependencies
- `@headlessui/react` (for modal stack management)
- `react-i18next` (requires "arias" namespace for modal titles)
- Tailwind CSS (requires `--dialog-bg` token for modal background)
- Browser support for `crypto.randomUUID()` (standard API)

## Considerations
- **Stack management**: 
  - Modals are managed as a stack (last opened appears on top)
  - Closing a modal removes it from the stack after 200ms (for transition)
  - `modal.close()` closes the top modal by default
- **Accessibility**: 
  - Inherits Headless UI's focus management
  - Requires translation namespace "arias" for modal titles (`@/lib/i18next`)