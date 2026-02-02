## Usage
```tsx
// Basic header bar (main page)
<HeaderBar title="Dashboard" />

// Sub-page header bar (with back button)
<HeaderBar title="User Profile" isSubPage />
```

## Dependencies
- lucide-react (for ChevronLeft icon)
- react-i18next
- react-router-dom (for `useNavigate` and navigation)
- Tailwind

## Considerations
- Must import `Sidebar`, or remove the use of the button
- Must have translation namespace "arias" with keys (`@/lib/i18next`)
- The button to go back first checks if there is a state called `backTo` in the router. Passing this state would allow you to change the route to where you want the user to go back to.
- If there is no state, it will go back by default (if there is something in the history) with `navigate(-1)`.
- If there is nothing in the history to go back to, it will use `navigate(..)` to go back hierarchically. That is: “deep1/deep2” → “deep1”
- `isSubPage` prop determines whether to show BackButton or Sidebar.ToggleButton
- **Accessibility**:
  - Back button has proper `aria-label` and `title` using translations
  - Title uses `aria-labelledby` for screen readers