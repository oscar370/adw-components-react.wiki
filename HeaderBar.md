## Usage
```tsx
<HeaderBar title="Dashboard" isSubPage={true} />
```

## Dependencies
- **`lucide-react`**: For `ChevronLeft` icon
- **`react-i18next`**: For translation
- **`react-router-dom`**: For `useNavigate()` (back navigation)
- **`Sidebar`**: Required for `Sidebar.ToggleButton` (must be imported and configured)

## Considerations
- **Translation Requirements**:
  Must provide these keys in `i18n`:
  ```json
  {
    "arias": {
      "header-bar": {
        "title": "header-bar-title",
        "back-button": "Back"
      }
    }
  }
  ```
  > There are already translation files you can use in `src/lib/i18next`.

- **Accessibility**:
  - Semantic structure with `nav` and `ul` for screen readers

- **Layout**:
  - Uses Tailwind `grid-cols-3`
  - Left: Back button (subpages) or sidebar toggle (main pages)
  - Center: Title (centered via `text-center`)
  - Right: Empty

- **Behavior**:
  - `isSubPage={true}` → Shows back button (`navigate(-1)`)
  - `isSubPage={false}` → Shows sidebar toggle (requires `Sidebar` component)
  - Title is wrapped in `<span>` with `aria-labelledby`