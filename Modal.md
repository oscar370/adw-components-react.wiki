## Usage
```tsx
<Modal 
  title="Settings" 
  open={isModalOpen} 
  onClose={() => setIsModalOpen(false)}
>
  <div>Modal content here</div>
</Modal>
```

## Dependencies
- **`@headlessui/react`**: Core modal components (`Dialog`, `DialogBackdrop`, `DialogPanel`)
- **`react-i18next`**: For translation (`useTranslation("arias")`)
- **Tailwind CSS**: Custom variables (`--dialog-bg`, `max-w-150`)

## Considerations
- **Translation Requirements**:
   ```json
   {
     "arias": {
       "modal": {
         "title": "settings-title",
         "close-button": "Close"
       }
     }
   }
   ```
   > There are already translation files you can use in `src/lib/i18next`

- **Behavior**:
   - **Backdrop**: Black overlay with `50% opacity` (transitions out on close)
   - **Modal Panel**: Scales down (`95%`) and fades out on close
   - **Close Button**: Uses hardcoded SVG (themed via `currentColor`)

- **Layout**:
   - Header: Title centered (`text-center`), close button right-aligned
   - Body: Padded (`px-4`) with scrollable content (`overflow-y-auto`)