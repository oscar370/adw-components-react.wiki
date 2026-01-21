# ListBox

## Usage

```tsx
<ListBox title="My List" description="A list of items" headerButton={<Button>+</Button>}>
  <ActionRow title="Item 1" />
  <ActionRow title="Item 2" />
</ListBox>
```

## Dependencies

- **Tailwind CSS** (required for styling)
- Tailwind CSS variables defined in index.css (e.g., `--border`, `--card-bg`, `--dim-fg`)

## Considerations

- The `as` prop is optional (defaults to `"section"`) but must be `"section"` or `"nav"`
- Children must be `ActionRow`, `SwitchRow`, `ButtonRow` or `SelectRow` for proper styling
- The `headerButton` is optional and accepts any React node
- Requires Tailwind variables to be defined in `index.css` to avoid broken styles
- When using `as="nav"` the styles changes
- The `title` and `description` are optional but recommended for accessibility