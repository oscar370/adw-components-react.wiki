## Usage

```jsx
// Basic usage with USD currency
<CurrencyEntry
  title="Amount"
  intlConfig={{ locale: "en-US", currency: "USD" }}
  defaultValue={2000}
  decimalsLimit={2}
/>

// With different locale and currency
<CurrencyEntry
  title="Monto"
  intlConfig={{ locale: "es-ES", currency: "EUR" }}
  defaultValue={1500}
  decimalsLimit={2}
/>

```

## Dependencies

* react-currency-input-field: Library providing currency input field functionality and formatting
* Tailwind and CSS custom properties: (`--card-bg`, `--dim-fg`, `--hover`)

## Considerations

* The component wraps `CurrencyInput` and forwards all `CurrencyInputProps`, allowing full access to underlie library features
* The `title` prop is required and provides accessible labeling for the input field