Use the `Controller` to use the components in conjunction with RHF. For example:

```tsx
export function AddAccountForm() {
  const { control, handleSubmit } = useForm({ defaultValues: initialState });

  // Rest of the code...

  return (
    <form className="w-full" onSubmit={handleSubmit(onSubmit)}>
      <div className="flex w-full flex-col gap-1">
        <Controller
          name="name"
          control={control}
          render={({ field }) => (
            <Entry title={t("fields.name.label")} {...field} required />
          )}
        />

        <Controller
          name="type"
          control={control}
          render={({ field }) => (
            <Select
              title={t("fields.type.label")}
              options={accountsTypes}
              {...field}
            />
          )}
        />

        <Controller
          name="initialBalance"
          control={control}
          render={({ field: { onChange, name, value } }) => (
            <CurrencyEntry
              title={t("fields.balance.label")}
              required
              name={name}
              value={value}
              decimalsLimit={2}
              intlConfig={{ locale, currency }}
              onValueChange={(value) => onChange(Number(value))}
            />
          )}
        />
      </div>

      <Button className="mt-4 w-full bg-(--accent)!" variant="pill">
        {t("buttons.add")}
      </Button>
    </form>
  );
}
```