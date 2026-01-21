## Usage
```tsx
// Default page (no subpage)
<NavigationPage title="Home">
  <HomePageContent />
</NavigationPage>

// Subpage (e.g., nested route)
<NavigationPage title="Profile" isSubPage>
  <ProfileContent />
</NavigationPage>
```

## Dependencies
- motion/react
- react-router-dom
- `HeaderBar` component
- `AnimatedRoutes` component
- Tailwind

## Considerations
- Requires React Router context for navigation type detection
- Exit animation direction varies based on navigation type
- Animation variants are controlled by isSubPage prop
- HeaderBar must be implemented as a sibling component