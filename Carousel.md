## Usage
```tsx
<Carousel
  slides={[
    <div key="1">Slide 1 Content</div>,
    <div key="2">Slide 2 Content</div>,
  ]}
  autoPlay={true}
  interval={3000}
  label="Product Carousel"
/>
```

## Dependencies
- **`lucide-react`**: For navigation icons (`ChevronLeft`, `ChevronRight`)
- **`motion/react`**: For animations and gesture handling
- **`react-i18next`**: For internationalization. Translations are for aria attributes
- **Tailwind CSS variables**: `--accent` (for navigation dots/controls)

## Considerations
- **Accessibility**:
  - Fully keyboard-navigable (Arrow Left/Right keys)
  - Screen reader support via `aria-label`, `aria-roledescription`, and `aria-live`
  - Focus management (`onFocus`/`onBlur` pauses auto-play)
  - Slide index announced via `aria-live="polite"`
- **Auto-Play Behavior**:
  - Pauses on hover/focus (via `onMouseEnter`/`onFocus`)
  - Configurable interval (default: `5000ms`)
  - Requires `autoPlay={true}` to enable
- **Navigation**:
  - Swipe gestures with threshold (`swipeConfidenceThreshold`)
  - Dot-based navigation (tablist) with active state highlighting
  - Keyboard-accessible dot navigation
- **Translation Requirements**:
  - Must provide translation keys in `i18n`:
    ```json
    {
      "carousel": {
        "label": "Carousel",
        "previous-label": "Previous slide",
        "next-label": "Next slide",
        "tab-label": "Slide"
      }
    }
    ```

    > There are already translation files you can use in `src/lib/i18next`.

- **Performance**:
  - Uses `useReducedMotion` to respect system preferences
  - Optimized for layout transitions via `AnimatePresence`/`motion` components
- **Layout**:
  - It is recommended to wrap the component in a `div` or another component that adjusts the height and width. The component will try to occupy the entire space (`w-full h-full`)