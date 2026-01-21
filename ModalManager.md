## Usage
```tsx
// Open a modal (from anywhere in the app)
const modalId = modal.open("Settings", <SettingsContent />);

// Close a specific modal
modal.close(modalId);

// Close topmost modal
modal.close();

// Close all modals
modal.closeAll();
```

**Required Setup**:
```tsx
// In your root component (e.g., App.tsx)
function App() {
  return (
    <>
      <ModalManager />
      {/* ... other components */}
    </>
  );
}
```

## Dependencies
- **`Modal` component** (requires `@headlessui/react`)

## Considerations
- **Stack Management**:
   - **`close()`**: Closes the *topmost* modal (last added)
   - **`closeAll()`**: Immediately removes all modals (no animation)
   - **`close()` uses 200ms timeout** to remove modals from stack (matches `Modal`'s fade-out transition)
- **Singleton Constraints**:
   - **Only one `ModalManager` instance should exist** (placed in root)
   - Global `modal` object is shared across the app (no isolation)
- **Animation Timing**:
   - The 200ms timeout in `close()` aligns with the `Modal` component's fade-out transition
   - **Do not change this value** without updating the `Modal` component