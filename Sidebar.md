## Usage
```tsx
// Basic usage with mobile toggle
<Sidebar open={isSidebarOpen} onToggle={toggleSidebar}>
  <Sidebar.Panel>
    {/* Sidebar content */}
  </Sidebar.Panel>
  <Sidebar.ToggleButton />
</Sidebar>
```

## Dependencies
- `lucide-react` (for ChevronLeft icon)
- `react-i18next` (for translation context)
- Custom hook: `useIsMobile` (from `@/hooks/use-is-mobile`)
- CSS variables: `--sidebar-bg` (background color)
- Tailwind

## Considerations
- The `Sidebar` component must be used as a wrapper for `Panel ` and `ToggleButton` children
- The `ToggleButton` only renders on mobile devices (desktop ignores it)
- On mobile, the sidebar is hidden by default (using `translate-x-[-100dvw]`) when `open` is false
- The `open` prop controls desktop visibility (always visible on desktop) but mobile behavior depends on `isMobile`
- The context's `toggleSidebar` only affects mobile view (desktop ignores toggle)
- Requires translation keys in `arias` namespace for `sidebar.toggle-button`
  > There are already translation files you can use in `@/lib/i18next`