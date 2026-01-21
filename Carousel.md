## Usage
```tsx
// Basic carousel with 3 slides
<Carousel slides={[
  <div key="1">Slide 1</div>,
  <div key="2">Slide 2</div>,
  <div key="3">Slide 3</div>
]} />

// Auto-playing carousel with custom interval
<Carousel 
  slides={slides} 
  autoPlay 
  interval={4000} 
  label="Image gallery"
/>
```

## Dependencies
- lucide-react (for Chevron icons)
- motion (via `motion/react`)
- react-i18next
- Tailwind CSS (requires CSS variables: `--accent`, `--hover`)

## Considerations
- Requires translation namespace "arias" for ARIA labels (`@/lib/i18next`)
- Auto-play pauses on mouse hover/focus and resumes on mouse leave/blur
- Swipe gestures require minimum confidence threshold (10,000) for navigation
- Keyboard navigation supported via ArrowLeft/ArrowRight keys
- **Screen reader accessibility**:
  * Live region announces current slide number
  * Proper tablist structure for slide indicators
  * ARIA labels for all interactive elements
- Slide indicators use role="tab" with aria-selected state
- Slide content must be provided as array of React nodes
- Designed for full-width containers (uses `h-full w-full`)