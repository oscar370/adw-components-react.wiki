## Usage
```tsx
// In App.tsx (root layout)
function App() {
  return (
    <AnimatedRoutes>
      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />
    </AnimatedRoutes>
  );
}

// With nested routes
<AnimatedRoutes>
  <Route path="/" element={<Layout />}>
    <Route index element={<Home />} />
    <Route path="dashboard" element={<Dashboard />} />
  </Route>
</AnimatedRoutes>
```

## Dependencies
- `motion/react` (for `AnimatePresence` animations)
- `react-router-dom` (for `Routes` and `useLocation`)

## Considerations
- On its own, it does nothing. It allows React Router DOM to unmount components when changing routes, and Motion to detect this and animate accordingly. To gain functionality, it must be used with the `NavigationPage` component
- Enforces `mode="wait"` for sequential route transitions
- Key is based on `location.pathname` (triggers animation on path change)
- Requires `Routes` as direct children (not other elements)