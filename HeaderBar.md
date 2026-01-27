## Usage
```tsx
// Basic header bar (main page)
<HeaderBar title="Dashboard" />

// Sub-page header bar (with back button)
<HeaderBar title="User Profile" backTo="/dashboard" isSubPage />
```

## Dependencies
- lucide-react (for ChevronLeft icon)
- react-i18next
- react-router-dom (for `useNavigate` and navigation)
- Tailwind

## Considerations
- Must import `Sidebar`, or remove the use of the button
- Must have translation namespace "arias" with keys (`@/lib/i18next`)
- The prop `backTo` is optional. The default behavior is to go hierarchically backward (ex: "deep1/deep2" → "deep1")
- **Accessibility**:
  - Back button has proper `aria-label` and `title` using translations
  - Title uses `aria-labelledby` for screen readers
  - Semantic navigation structure with proper focus management
- **Behavioral constraints**:
  - `isSubPage` prop determines whether to show BackButton or Sidebar.ToggleButton
  - BackButton navigates to previous route (`navigate(-1)`)