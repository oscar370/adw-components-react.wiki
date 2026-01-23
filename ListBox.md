## Usage

```tsx
<ListBox title="My List" description="A list of items" headerButton={<Button>+</Button>}>
  <ActionRow title="Item 1" />
  <ActionRow title="Item 2" />
</ListBox>
```

## Dependencies

- Tailwind CSS and variables (e.g., `--border`, `--card-bg`, `--dim-fg`)

## Considerations

- The `as` prop is optional (defaults to `"section"`). It can be any element. It will inherit the props of that element
- If the `as` prop is `nav`, the styles change to act as a vertical navigation bar
- Children must be `ActionRow`, `SwitchRow`, `ButtonRow` or `SelectRow` for proper styling
- The `headerButton` is optional and accepts any React node
- The `title` and `description` are optional but recommended for accessibility